# Iron Rules — Full Code Examples

Complete correct/incorrect code pairs for every iron rule. Read this when writing or reviewing code that touches these areas.

---

## 1. RAII — Acquire Resources in Constructors, Release in Destructors

**[EC-13, MEC-9, MEC-10]**

```cpp
// WRONG — leak on exception or early return
void process() {
    auto* conn = openConnection();
    doWork(conn);          // if this throws, conn leaks
    closeConnection(conn);
}

// CORRECT — RAII wrapper
class ConnectionGuard {
    Connection* conn_;
public:
    explicit ConnectionGuard(Connection* c) : conn_(c) {}
    ~ConnectionGuard() { if (conn_) closeConnection(conn_); }
    ConnectionGuard(const ConnectionGuard&) = delete;
    ConnectionGuard& operator=(const ConnectionGuard&) = delete;
    Connection* get() const { return conn_; }
};

void process() {
    ConnectionGuard guard(openConnection());
    doWork(guard.get());  // exception-safe
}

// BEST — use standard smart pointers with custom deleter
void process() {
    auto conn = std::unique_ptr<Connection, decltype(&closeConnection)>(
        openConnection(), &closeConnection);
    doWork(conn.get());
}
```

**Constructor resource leak prevention [MEC-10]:**

```cpp
// WRONG — second new leaks first if it throws
class Widget {
    Resource* r1_;
    Resource* r2_;
public:
    Widget()
        : r1_(new Resource), r2_(new Resource) {} // r2_ throws → r1_ leaks
    ~Widget() { delete r1_; delete r2_; }
};

// CORRECT — smart pointer members
class Widget {
    std::unique_ptr<Resource> r1_;
    std::unique_ptr<Resource> r2_;
public:
    Widget()
        : r1_(std::make_unique<Resource>()),
          r2_(std::make_unique<Resource>()) {} // r2_ throws → r1_ auto-cleaned
};
```

---

## 2. Match new/delete Forms

**[EC-16]**

```cpp
// WRONG — undefined behavior
std::string* names = new std::string[10];
delete names;       // UB! must be delete[]

// CORRECT
std::string* names = new std::string[10];
delete[] names;

// BEST — avoid raw new/delete entirely
auto names = std::vector<std::string>(10);
```

---

## 3. Virtual Destructors in Polymorphic Base Classes

**[EC-7]**

```cpp
// WRONG — UB when deleting through base pointer
class Base {
public:
    ~Base() { /* ... */ }  // non-virtual!
};
class Derived : public Base {
    std::vector<int> data_;
};

Base* p = new Derived;
delete p;  // UB: Derived::data_ never destroyed

// CORRECT
class Base {
public:
    virtual ~Base() = default;
};
```

**Rule of thumb:** Has virtual functions → virtual destructor. Not a polymorphic base → no virtual destructor (avoids unnecessary vptr overhead).

---

## 4. No Exceptions from Destructors

**[EC-8, MEC-11]**

```cpp
// WRONG — may crash the entire program
class FileWriter {
    FILE* f_;
public:
    ~FileWriter() {
        if (fflush(f_) != 0)
            throw std::runtime_error("flush failed");  // terminate() if unwinding
        fclose(f_);
    }
};

// CORRECT — separate close() for error handling, destructor as safety net
class FileWriter {
    FILE* f_;
    bool closed_ = false;
public:
    void close() {
        if (fflush(f_) != 0)
            throw std::runtime_error("flush failed");
        fclose(f_);
        closed_ = true;
    }
    ~FileWriter() {
        if (!closed_) {
            fflush(f_);  // best-effort, ignore errors in dtor
            fclose(f_);
        }
    }
};
```

---

## 5. No Virtual Calls in Constructors/Destructors

**[EC-9]**

```cpp
// WRONG — calls Base::logCreation(), not Derived::logCreation()
class Base {
public:
    Base() { logCreation(); }
    virtual void logCreation() { std::cout << "Base\n"; }
};
class Derived : public Base {
public:
    void logCreation() override { std::cout << "Derived\n"; }
};
Derived d;  // prints "Base", NOT "Derived"

// CORRECT — pass info via constructor argument
class Base {
public:
    explicit Base(const std::string& tag) { std::cout << tag << "\n"; }
};
class Derived : public Base {
public:
    Derived() : Base("Derived") {}
};
```

---

## 6. No Redefining Non-Virtual Functions or Default Parameter Values

**[EC-36, EC-37]**

```cpp
// WRONG — non-virtual redefinition
class Base {
public:
    void draw() { std::cout << "Base\n"; }  // non-virtual
};
class Derived : public Base {
public:
    void draw() { std::cout << "Derived\n"; }  // hides, not overrides
};

Derived d;
Base& ref = d;
ref.draw();   // prints "Base" — confusing!

// WRONG — redefining default parameter
class Shape {
public:
    virtual void draw(int color = 1) { /* ... */ }
};
class Circle : public Shape {
public:
    void draw(int color = 2) override { /* ... */ }
};

Shape* s = new Circle;
s->draw();  // calls Circle::draw with color=1 (Shape's default!)

// CORRECT — NVI for defaults
class Shape {
public:
    void draw(int color = 1) { doDraw(color); }  // non-virtual wrapper
private:
    virtual void doDraw(int color) = 0;           // customization point
};
```

---

## 7. No Polymorphic Arrays

**[MEC-3]**

```cpp
// WRONG — pointer arithmetic uses sizeof(Base)
void printAll(Base items[], int count) {
    for (int i = 0; i < count; ++i)
        items[i].print();  // UB if items are actually Derived[]
}
Derived arr[5];
printAll(arr, 5);  // UB: sizeof(Derived) > sizeof(Base)

// CORRECT — container of pointers
void printAll(const std::vector<std::unique_ptr<Base>>& items) {
    for (const auto& item : items)
        item->print();
}
```

---

## 8. Smart Pointer Ownership

**[EMC-18, EMC-19, EMC-20, EMC-21, EC-17]**

**Ownership model:**

| Ownership | Smart Pointer | Key Property |
|-----------|--------------|--------------|
| Exclusive | `std::unique_ptr` | Default choice. Move-only. Same size as raw pointer. |
| Shared | `std::shared_ptr` | Only when genuinely shared. Atomic ref-count overhead. |
| Observing | `std::weak_ptr` | Non-owning. `lock()` to access. Breaks cycles. |
| None | Raw pointer/reference | Non-owning observer only. Never delete. |

```cpp
// WRONG — two shared_ptrs from same raw pointer = double control block
auto* raw = new Widget;
std::shared_ptr<Widget> sp1(raw);
std::shared_ptr<Widget> sp2(raw);  // UB: double-free!

// CORRECT
auto sp1 = std::make_shared<Widget>();
auto sp2 = sp1;  // shares ownership via same control block

// WRONG — leak if intervening expression throws
processWidget(std::shared_ptr<Widget>(new Widget), computePriority());
// computePriority() throws after new but before shared_ptr ctor → leak

// CORRECT — standalone statement
auto pw = std::make_shared<Widget>();
processWidget(pw, computePriority());
```

**unique_ptr for Pimpl [EMC-22]:**

```cpp
// widget.h
class Widget {
public:
    Widget();
    ~Widget();                          // declare here
    Widget(Widget&& rhs);              // declare here
    Widget& operator=(Widget&& rhs);   // declare here
private:
    struct Impl;
    std::unique_ptr<Impl> pImpl_;
};

// widget.cpp — Impl is complete here
struct Widget::Impl { /* full definition */ };
Widget::Widget() : pImpl_(std::make_unique<Impl>()) {}
Widget::~Widget() = default;
Widget::Widget(Widget&& rhs) = default;
Widget& Widget::operator=(Widget&& rhs) = default;
```

---

## 9. Correct Copying — Self-Assignment, All Parts, Rule of Five

**[EC-11, EC-12, EMC-17]**

**Self-assignment safety [EC-11]:**

```cpp
// WRONG — crashes on self-assignment (w = w)
Widget& Widget::operator=(const Widget& rhs) {
    delete data_;                  // deletes own data!
    data_ = new Data(*rhs.data_); // rhs.data_ already deleted!
    return *this;
}

// CORRECT — copy-and-swap idiom (self-assignment + exception safe)
Widget& Widget::operator=(Widget rhs) {  // pass by value = copy
    swap(*this, rhs);
    return *this;
}
```

**Copy all parts [EC-12]:**

```cpp
// WRONG — forgets base class and new member
class Derived : public Base {
    std::string name_;
    int priority_;  // added later, forgot to update copy ops!
public:
    Derived(const Derived& rhs)
        : name_(rhs.name_)  // forgot Base copy! forgot priority_!
    {}
};

// CORRECT
class Derived : public Base {
    std::string name_;
    int priority_;
public:
    Derived(const Derived& rhs)
        : Base(rhs),                  // copy base parts
          name_(rhs.name_),
          priority_(rhs.priority_)    // copy ALL members
    {}
};
```

**Rule of Five [EMC-17]:**

```cpp
// Rule of Zero — BEST when class manages no resources
class Person {
    std::string name_;
    int age_;
public:
    Person(std::string name, int age) : name_(std::move(name)), age_(age) {}
    // compiler generates correct dtor, copy, move
};

// Rule of Five — when managing resources
class Buffer {
    std::unique_ptr<char[]> data_;
    std::size_t size_;
public:
    Buffer(std::size_t sz) : data_(std::make_unique<char[]>(sz)), size_(sz) {}
    ~Buffer() = default;
    Buffer(const Buffer& other)
        : data_(std::make_unique<char[]>(other.size_)), size_(other.size_) {
        std::copy(other.data_.get(), other.data_.get() + size_, data_.get());
    }
    Buffer& operator=(Buffer other) { swap(*this, other); return *this; }
    Buffer(Buffer&&) noexcept = default;
    Buffer& operator=(Buffer&&) noexcept = default;
    friend void swap(Buffer& a, Buffer& b) noexcept {
        using std::swap;
        swap(a.data_, b.data_);
        swap(a.size_, b.size_);
    }
};
```

---

## 10. std::move and std::forward Correctness

**[EMC-23, EMC-25]**

```cpp
// WRONG — move from const silently copies
const std::string title = "Hello";
auto copy = std::move(title);  // copies! const rvalue → copy ctor

// WRONG — moving too early
void process(std::string name) {
    log(std::move(name));   // name is now in moved-from state
    save(name);             // BUG: name is valid but unspecified (likely empty)
}

// CORRECT — move on LAST use only
void process(std::string name) {
    log(name);
    save(std::move(name));  // last use
}

// WRONG — std::move on local return value (prevents RVO)
std::string makeGreeting() {
    std::string result = "Hello";
    return std::move(result);  // PREVENTS RVO!
}

// CORRECT — return by name
std::string makeGreeting() {
    std::string result = "Hello";
    return result;  // RVO or implicit move
}
```

**Universal references and std::forward:**

```cpp
// T&& with deduction = universal reference
template<typename T>
void relay(T&& arg) {
    target(std::forward<T>(arg));  // preserves lvalue/rvalue
}

// NOT a universal reference (T already fixed at class instantiation)
template<typename T>
class Wrapper {
public:
    void set(T&& val);  // rvalue reference, not universal
};
```

---

## 11. atomic vs volatile

**[EMC-40]**

```cpp
// WRONG — volatile does NOT provide thread safety
volatile int counter = 0;
// Thread 1: ++counter;  // read-modify-write is NOT atomic
// Thread 2: ++counter;  // data race → UB

// CORRECT
std::atomic<int> counter{0};
// Thread 1: ++counter;  // atomic
// Thread 2: ++counter;  // safe

// volatile is for hardware I/O only
volatile uint32_t* hwRegister = reinterpret_cast<volatile uint32_t*>(0x4000);
*hwRegister = 0x01;  // compiler must not optimize this away
```

---

## 12. Exception Safety Fundamentals

**[EC-29, MEC-12, MEC-13]**

```cpp
// WRONG — catch by value (slicing)
try { throw std::runtime_error("error"); }
catch (std::exception e) { /* derived info lost */ }

// CORRECT — catch by reference
try { throw std::runtime_error("error"); }
catch (const std::exception& e) { /* polymorphic, what() works */ }

// WRONG — wrong catch order (derived type unreachable)
catch (const std::exception& e) { /* catches everything */ }
catch (const std::runtime_error& e) { /* dead code! */ }

// CORRECT — specific first
catch (const std::runtime_error& e) { /* specific */ }
catch (const std::exception& e) { /* general fallback */ }
```

**Three guarantee levels:**

| Level | Guarantee | Technique |
|-------|-----------|-----------|
| Basic | No leaks, valid state | RAII for all resources |
| Strong | State unchanged on exception | Copy-and-swap |
| Nothrow | Never throws | `noexcept`, simple operations |

A function's guarantee is only as strong as the weakest function it calls.
