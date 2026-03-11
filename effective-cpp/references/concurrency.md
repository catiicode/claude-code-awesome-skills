# Concurrency — Threads, Async, Atomic, Volatile

Detailed guidance for C++11 concurrent programming.

---

## Task-Based vs Thread-Based

**[EMC-35]**

```cpp
// THREAD-BASED — manual management, no return value, exceptions terminate
std::thread t([] { return computeResult(); });  // can't get result!
// If thread function throws → std::terminate()
t.join();

// TASK-BASED — automatic management, return value, exception propagation
auto fut = std::async(std::launch::async, [] { return computeResult(); });
auto result = fut.get();  // gets return value OR rethrows exception
```

**When to use `std::thread` directly:**
- Need `native_handle()` for platform-specific thread APIs (priority, affinity)
- Need explicit control over thread count and scheduling
- Need capabilities beyond the C++ concurrency API

**When to use `std::async`:**
- Everything else (the default choice)

---

## Launch Policies

**[EMC-36]**

```cpp
// DEFAULT policy — may be deferred (synchronous)!
auto fut = std::async(someTask);
// Task may never run if get()/wait() is never called
// thread_local variables become ambiguous
// wait_for/wait_until may return std::future_status::deferred

// EXPLICIT async — guaranteed to run on a different thread
auto fut = std::async(std::launch::async, someTask);

// Check if deferred (when using default policy)
auto fut = std::async(someTask);
if (fut.wait_for(std::chrono::seconds(0)) == std::future_status::deferred) {
    // task hasn't started — call get() to run synchronously
    auto result = fut.get();
} else {
    // task is running or finished
    while (fut.wait_for(std::chrono::milliseconds(100)) != std::future_status::ready) {
        // do other work while waiting
    }
    auto result = fut.get();
}
```

---

## Thread Safety — RAII for std::thread

**[EMC-37]**

A joinable `std::thread` whose destructor runs calls `std::terminate()` — crashes the program.

```cpp
// WRONG — terminate() on exception or early return
void work() {
    std::thread t(doTask);
    if (error) return;  // t is joinable → std::terminate()!
    t.join();
}

// CORRECT — RAII thread guard
class ThreadGuard {
    std::thread t_;
    enum class Action { join, detach };
    Action action_;
public:
    ThreadGuard(std::thread t, Action a = Action::join)
        : t_(std::move(t)), action_(a) {}
    ~ThreadGuard() {
        if (t_.joinable()) {
            if (action_ == Action::join) t_.join();
            else t_.detach();
        }
    }
    ThreadGuard(const ThreadGuard&) = delete;
    ThreadGuard& operator=(const ThreadGuard&) = delete;
    ThreadGuard(ThreadGuard&&) = default;
    ThreadGuard& operator=(ThreadGuard&&) = default;
};

void work() {
    ThreadGuard tg(std::thread(doTask));
    if (error) return;  // tg destructor calls join — safe
}
```

**Unjoinable threads** (no danger at destruction): default-constructed, moved-from, already-joined, detached.

---

## Future Destructor Behavior

**[EMC-38]**

```cpp
// BLOCKING: last future from std::async with launch::async blocks in destructor
{
    auto fut = std::async(std::launch::async, longRunningTask);
}  // blocks here until longRunningTask completes!

// PITFALL: temporary future blocks immediately
std::async(std::launch::async, longRunningTask);
// ^ temporary future destroyed at semicolon — BLOCKS until task completes
// This makes seemingly async code synchronous!

// NON-BLOCKING: futures from packaged_task and promise do NOT block
{
    std::packaged_task<int()> pt(computeResult);
    auto fut = pt.get_future();
    std::thread t(std::move(pt));
    t.detach();
}  // fut destroyed — does NOT block
```

---

## One-Shot Event Signaling

**[EMC-39]**

```cpp
// PROBLEMATIC — condition variable pitfalls
std::condition_variable cv;
std::mutex m;
bool ready = false;

// Detecting thread
{
    std::lock_guard<std::mutex> lk(m);
    ready = true;
}
cv.notify_one();  // if reacting thread isn't waiting yet → missed!

// Reacting thread
{
    std::unique_lock<std::mutex> lk(m);
    cv.wait(lk, [&] { return ready; });  // spurious wakeups need predicate
}

// BETTER — promise/future for one-shot signaling
std::promise<void> p;
auto fut = p.get_future();

// Detecting thread
p.set_value();  // signal

// Reacting thread
fut.wait();     // blocks until signaled
// No missed signals, no spurious wakeups
// Limitation: one-shot only (promise can be set once)
```

---

## atomic vs volatile

**[EMC-40]**

| Feature | `std::atomic` | `volatile` |
|---------|--------------|-----------|
| Purpose | Thread safety | No optimization of reads/writes |
| Atomicity | Yes | No |
| Memory ordering | Yes | No |
| Prevents reordering | Yes (by compiler AND CPU) | Only by compiler |
| Use case | Concurrent access | Memory-mapped I/O, hardware registers |

```cpp
// WRONG — volatile provides NO thread safety
volatile int counter = 0;
// Thread 1: ++counter;  // read-modify-write is NOT atomic — data race (UB)
// Thread 2: ++counter;

// CORRECT — atomic for thread safety
std::atomic<int> counter{0};
// Thread 1: ++counter;  // atomic increment
// Thread 2: ++counter;  // safe

// volatile for hardware — every read/write MUST happen
volatile uint32_t* statusReg = getHardwareRegister();
while (*statusReg & BUSY_FLAG) {}  // compiler must not optimize away repeated reads

// Both needed? (rare: memory-mapped I/O accessed from multiple threads)
volatile std::atomic<int> sharedHwReg;
```

**std::atomic prevents optimization AND reordering:**
```cpp
std::atomic<bool> ready{false};
int value = 0;

// Thread 1
value = 42;
ready.store(true);  // guarantees value=42 is visible to Thread 2

// Thread 2
while (!ready.load()) {}
assert(value == 42);  // guaranteed by memory ordering

// volatile does NOT provide this guarantee — compiler/CPU may reorder
```

---

## Thread Safety of const Member Functions

**[EMC-16]**

`const` member functions should be safe to call concurrently. But `mutable` members break this assumption.

```cpp
// WRONG — data race on mutable members
class Widget {
    mutable int cachedValue_;
    mutable bool valid_ = false;
public:
    int getValue() const {  // const but modifies mutable members
        if (!valid_) {
            cachedValue_ = compute();  // data race if called concurrently!
            valid_ = true;
        }
        return cachedValue_;
    }
};

// CORRECT — mutex for complex state
class Widget {
    mutable std::mutex m_;
    mutable int cachedValue_;
    mutable bool valid_ = false;
public:
    int getValue() const {
        std::lock_guard<std::mutex> lock(m_);
        if (!valid_) {
            cachedValue_ = compute();
            valid_ = true;
        }
        return cachedValue_;
    }
};

// CORRECT — atomic for single variable
class Widget {
    mutable std::atomic<unsigned> callCount_{0};
public:
    void process() const {
        ++callCount_;  // atomic, safe for concurrent const calls
        // ...
    }
};
```

**Rule:** Use `std::mutex` when protecting multiple related variables. Use `std::atomic` when protecting a single independent variable.
