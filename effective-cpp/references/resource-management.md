# Resource Management — RAII, Smart Pointers, Pimpl

Detailed guidance with code examples for resource management patterns.

---

## RAII Fundamentals

**[EC-13, MEC-9]**

Core principle: acquire resources in constructors, release in destructors. Object lifetime = resource lifetime.

```cpp
// Generic RAII wrapper
template<typename Resource, typename Deleter>
class ScopedResource {
    Resource res_;
    Deleter del_;
    bool valid_;
public:
    ScopedResource(Resource r, Deleter d)
        : res_(r), del_(d), valid_(true) {}
    ~ScopedResource() { if (valid_) del_(res_); }
    ScopedResource(const ScopedResource&) = delete;
    ScopedResource& operator=(const ScopedResource&) = delete;
    ScopedResource(ScopedResource&& other) noexcept
        : res_(other.res_), del_(other.del_), valid_(other.valid_) {
        other.valid_ = false;
    }
    Resource get() const { return res_; }
};

// Usage
auto file = ScopedResource<FILE*, decltype(&fclose)>(
    fopen("data.txt", "r"), &fclose);
```

---

## Copying Behavior for RAII Classes

**[EC-14]**

| Strategy | When to Use | Implementation |
|----------|------------|----------------|
| Delete copy | Copying makes no sense (mutex lock, file handle) | `= delete` copy ops |
| Reference-count | Shared access to expensive resource | `shared_ptr` with custom deleter |
| Deep copy | Each copy needs independent resource | Copy in copy ctor |
| Transfer ownership | Unique resource, pass to new owner | Move-only (`unique_ptr`) |

```cpp
// Strategy 1: Prohibit copying
class MutexLock {
    Mutex& mutex_;
public:
    explicit MutexLock(Mutex& m) : mutex_(m) { mutex_.lock(); }
    ~MutexLock() { mutex_.unlock(); }
    MutexLock(const MutexLock&) = delete;
    MutexLock& operator=(const MutexLock&) = delete;
};

// Strategy 2: Reference count with custom deleter
class SharedConnection {
    std::shared_ptr<Connection> conn_;
public:
    explicit SharedConnection(const std::string& addr)
        : conn_(openConnection(addr), &closeConnection) {}
    // shared_ptr handles ref counting and custom cleanup
};

// Strategy 3: Deep copy
class DataBuffer {
    std::unique_ptr<char[]> data_;
    std::size_t size_;
public:
    DataBuffer(const DataBuffer& other)
        : data_(std::make_unique<char[]>(other.size_)),
          size_(other.size_) {
        std::copy(other.data_.get(), other.data_.get() + size_, data_.get());
    }
};
```

---

## Raw Resource Access

**[EC-15]**

```cpp
class FontHandle {
    RawFont font_;
public:
    // Explicit access — preferred (safer)
    RawFont get() const { return font_; }

    // Implicit conversion — convenient but risky
    // operator RawFont() const { return font_; }
    // Risk: auto raw = fontHandle; — accidentally extracts raw resource
};

// Usage with explicit access
void setFont(RawFont f);
FontHandle fh(getDefaultFont());
setFont(fh.get());  // clear intent
```

---

## std::unique_ptr

**[EMC-18]**

```cpp
// Factory function — ideal use case
std::unique_ptr<Shape> createShape(ShapeType type) {
    switch (type) {
        case ShapeType::Circle: return std::make_unique<Circle>();
        case ShapeType::Square: return std::make_unique<Square>();
    }
    return nullptr;
}

// Custom deleter — stateless lambda adds no size
auto file = std::unique_ptr<FILE, decltype(&fclose)>(
    fopen("data.txt", "r"), &fclose);

// Custom deleter with stateless lambda (same size as raw pointer)
auto deleter = [](Widget* w) { logDestruction(w); delete w; };
auto pw = std::unique_ptr<Widget, decltype(deleter)>(new Widget, deleter);

// Convert to shared_ptr when needed
std::shared_ptr<Shape> sp = createShape(ShapeType::Circle);
```

---

## std::shared_ptr

**[EMC-19]**

```cpp
// CORRECT — make_shared: single allocation for object + control block
auto sp = std::make_shared<Widget>();

// CORRECT — custom deleter (make_shared doesn't support custom deleters)
auto sp = std::shared_ptr<Connection>(
    openConnection(), &closeConnection);

// WRONG — never create two shared_ptrs from same raw pointer
auto* raw = new Widget;
std::shared_ptr<Widget> sp1(raw);
std::shared_ptr<Widget> sp2(raw);  // double control block → double-free!

// CORRECT — copy from existing shared_ptr
auto sp2 = sp1;  // same control block

// enable_shared_from_this — safe shared_ptr from this
class Widget : public std::enable_shared_from_this<Widget> {
public:
    std::shared_ptr<Widget> getPtr() {
        return shared_from_this();  // uses existing control block
    }
};
// Note: object MUST already be managed by a shared_ptr before calling shared_from_this()
```

**Deleter is NOT part of the type** (unlike unique_ptr):
```cpp
auto d1 = [](Widget* p) { log(p); delete p; };
auto d2 = [](Widget* p) { audit(p); delete p; };
std::shared_ptr<Widget> sp1(new Widget, d1);
std::shared_ptr<Widget> sp2(new Widget, d2);
// sp1 and sp2 have the SAME type: std::shared_ptr<Widget>
std::vector<std::shared_ptr<Widget>> v = {sp1, sp2};  // works
```

---

## std::weak_ptr

**[EMC-20]**

```cpp
// Breaking reference cycles
class Parent {
    std::vector<std::shared_ptr<Child>> children_;
};
class Child {
    std::weak_ptr<Parent> parent_;  // weak — does not prevent Parent destruction
};

// Cache with automatic cleanup
class WidgetCache {
    std::unordered_map<int, std::weak_ptr<Widget>> cache_;
public:
    std::shared_ptr<Widget> get(int id) {
        auto it = cache_.find(id);
        if (it != cache_.end()) {
            if (auto sp = it->second.lock()) {  // still alive?
                return sp;
            }
            cache_.erase(it);  // expired — clean up
        }
        auto sp = std::make_shared<Widget>(id);
        cache_[id] = sp;
        return sp;
    }
};
```

---

## make_unique and make_shared

**[EMC-21]**

**Advantages:**
1. Exception safety — no leak if another expression throws
2. `make_shared` single allocation (object + control block)
3. Less typing — no redundant type specification

**Limitations:**
- Cannot specify custom deleters
- Cannot use braced initializers: `make_shared<vector<int>>({1,2,3})` fails
- `make_shared` delays object memory deallocation until all `weak_ptr`s also die

```cpp
// PREFER
auto up = std::make_unique<Widget>(args);
auto sp = std::make_shared<Widget>(args);

// WHEN make_ won't work: custom deleter
auto sp = std::shared_ptr<Widget>(new Widget, customDeleter);

// WHEN make_ won't work: braced initializer
auto initList = {1, 2, 3};
auto sp = std::make_shared<std::vector<int>>(initList);
```

---

## Pimpl Idiom

**[EC-31, EMC-22]**

Reduces compilation dependencies by hiding implementation details behind a pointer.

```cpp
// ===== widget.h =====
#include <memory>

class Widget {
public:
    Widget();
    ~Widget();                                  // declare in header
    Widget(Widget&& rhs) noexcept;             // declare in header
    Widget& operator=(Widget&& rhs) noexcept;  // declare in header

    // If copyable:
    Widget(const Widget& rhs);
    Widget& operator=(const Widget& rhs);

    void doWork();

private:
    struct Impl;                    // forward declaration only
    std::unique_ptr<Impl> pImpl_;   // incomplete type is fine here
};

// ===== widget.cpp =====
#include "widget.h"
#include <string>
#include <vector>
#include <gadget.h>  // heavy headers only in .cpp

struct Widget::Impl {
    std::string name;
    std::vector<double> data;
    Gadget g1, g2, g3;
};

Widget::Widget() : pImpl_(std::make_unique<Impl>()) {}
Widget::~Widget() = default;  // Impl is complete here
Widget::Widget(Widget&& rhs) noexcept = default;
Widget& Widget::operator=(Widget&& rhs) noexcept = default;

Widget::Widget(const Widget& rhs)
    : pImpl_(std::make_unique<Impl>(*rhs.pImpl_)) {}
Widget& Widget::operator=(const Widget& rhs) {
    *pImpl_ = *rhs.pImpl_;
    return *this;
}

void Widget::doWork() {
    pImpl_->g1.process(pImpl_->data);
}
```

**Why special members must be in .cpp:** `unique_ptr`'s destructor needs to see the complete type to call `delete`. If the destructor is compiler-generated in the header, `Impl` is incomplete there → compile error. By defining it in the `.cpp` where `Impl` is complete, it works.

**Alternative: `shared_ptr` for Pimpl.** `shared_ptr` doesn't require a complete type for destruction (deleter is type-erased), so special members can be defaulted in the header. But `unique_ptr` is more appropriate: Pimpl means exclusive ownership.

---

## Controlling Heap Allocation

**[MEC-27]**

```cpp
// Require heap allocation (objects must be created with new)
class HeapOnly {
protected:
    ~HeapOnly() {}  // can't be stack-allocated (dtor inaccessible)
public:
    static std::unique_ptr<HeapOnly> create() {
        return std::unique_ptr<HeapOnly>(new HeapOnly);
    }
    void destroy() { delete this; }  // manual if not using smart pointers
};

// Prohibit heap allocation
class StackOnly {
    void* operator new(std::size_t) = delete;
    void* operator new[](std::size_t) = delete;
};
```

---

## Standalone Statements for new + Smart Pointer

**[EC-17]**

```cpp
// WRONG — evaluation order may leak
processWidget(std::shared_ptr<Widget>(new Widget), computePriority());
// Possible order: (1) new Widget, (2) computePriority() THROWS, (3) shared_ptr ctor never called → leak!

// CORRECT — separate statement
auto pw = std::make_shared<Widget>();
processWidget(pw, computePriority());
// Even if computePriority() throws, pw already owns the Widget
```
