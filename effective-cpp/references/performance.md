# Performance Optimization

Detailed guidance for C++ performance patterns, compilation dependencies, and optimization techniques.

---

## Profile Before Optimizing — The 80-20 Rule

**[MEC-16]**

~80% of execution time is spent in ~20% of code. Intuition about bottlenecks is frequently wrong.

1. **Measure first** — use a profiler (perf, VTune, gprof, callgrind)
2. **Identify the hot 20%** — focus optimization there
3. **Measure again** — verify the improvement
4. **Don't optimize cold code** — it wastes effort and hurts readability

---

## Postpone Variable Definitions

**[EC-26]**

```cpp
// WRONG — constructed even if exception is thrown
std::string process(const std::string& input) {
    std::string result;              // default-constructed
    if (!isValid(input))
        throw std::invalid_argument("bad input");
    result = transform(input);       // then assigned
    return result;
}

// CORRECT — defined only when needed, with initializer
std::string process(const std::string& input) {
    if (!isValid(input))
        throw std::invalid_argument("bad input");
    std::string result = transform(input);  // one construction, no waste
    return result;
}

// Loop variable placement
// Option A: inside loop (narrower scope, ctor+dtor each iteration)
for (int i = 0; i < n; ++i) {
    Widget w(data[i]);  // construct per iteration
    process(w);
}

// Option B: outside loop (wider scope, one ctor + n assignments)
Widget w;
for (int i = 0; i < n; ++i) {
    w = data[i];  // assign per iteration
    process(w);
}
// Prefer Option A unless: (1) assignment is much cheaper than ctor+dtor AND (2) performance-sensitive
```

---

## Minimize Casting

**[EC-27]**

```cpp
// Prefer C++ casts — explicit intent, searchable
static_cast<double>(numerator) / denominator;   // numeric conversion
const_cast<char*>(constCharPtr);                 // remove const (use sparingly)
dynamic_cast<Derived*>(basePtr);                 // safe downcast (expensive!)
reinterpret_cast<uintptr_t>(ptr);                // bit reinterpretation

// AVOID dynamic_cast in hot paths — O(depth) string comparisons
// Alternative 1: store derived pointer directly
class Window {
public:
    virtual void onResize() {}
};
class SpecialWindow : public Window {
public:
    void onResize() override { /* special handling */ }
};
// Instead of: dynamic_cast<SpecialWindow*>(window)->specialMethod()
// Use: window->onResize()  (virtual dispatch)

// Alternative 2: type-safe container
std::vector<std::unique_ptr<SpecialWindow>> specialWindows;
// No cast needed — you know the type
```

---

## Avoid Returning Handles to Internals

**[EC-28]**

```cpp
// WRONG — breaks const guarantee and risks dangling
class Rectangle {
    Point upperLeft_, lowerRight_;
public:
    Point& upperLeft() const { return upperLeft_; }  // non-const ref from const func!
};

const Rectangle r;
r.upperLeft().setX(50);  // modifies a const object!

// WRONG — even const reference can dangle
class Widget {
    std::vector<int> data_;
public:
    const std::vector<int>& data() const { return data_; }
};

const auto& d = makeWidget().data();  // makeWidget() returns temporary
// d is now a dangling reference!

// CORRECT — return by value for safety (RVO applies)
class Widget {
    std::vector<int> data_;
public:
    std::vector<int> data() const { return data_; }
};
```

---

## Inlining

**[EC-30]**

```cpp
// GOOD candidates for inlining: small, frequently-called, simple logic
inline int max(int a, int b) { return a > b ? a : b; }

// BAD candidates: constructors/destructors (more code than apparent)
class Derived : public Base {
public:
    Derived() {}  // looks empty but: Base ctor + member ctors + exception handling
    // Compiler may refuse to inline
};

// Functions defined inside class definition are implicitly inline
class Widget {
public:
    int size() const { return n_; }  // implicitly inline
};
```

**Trade-offs:**
- Benefit: eliminates call overhead, enables further optimizations
- Cost: code bloat → instruction cache pressure → may be slower
- `inline` is a request, not a command. Compilers decide based on complexity
- Inline function changes require full recompilation of all users
- Virtual functions are rarely inlined (need runtime dispatch)

---

## Compilation Dependencies — Pimpl and Interface Classes

**[EC-31]**

Two approaches to "depend on declarations, not definitions":

**Approach 1: Pimpl (Handle class)**
```cpp
// widget.h — clients see only a pointer
class Widget {
public:
    Widget();
    ~Widget();
    void doWork();
private:
    struct Impl;
    std::unique_ptr<Impl> pImpl_;
};
// Changing Impl internals → recompile widget.cpp only, not users
```

**Approach 2: Interface class (abstract base + factory)**
```cpp
// shape.h — pure interface
class Shape {
public:
    virtual ~Shape() = default;
    virtual void draw() const = 0;
    virtual double area() const = 0;

    // Factory — returns concrete implementation
    static std::unique_ptr<Shape> createCircle(double radius);
    static std::unique_ptr<Shape> createSquare(double side);
};

// shape.cpp — concrete classes defined here
class Circle : public Shape { /* ... */ };
class Square : public Shape { /* ... */ };

std::unique_ptr<Shape> Shape::createCircle(double r) {
    return std::make_unique<Circle>(r);
}
```

**Cost:** Both add indirection (pointer dereference or virtual dispatch), but the build-time savings are significant for large projects.

---

## Lazy Evaluation

**[MEC-17]**

Defer computation until the result is actually needed.

```cpp
// 1. Copy-on-write (COW) — share until modification
class CowString {
    std::shared_ptr<std::string> data_;
public:
    CowString(const std::string& s) : data_(std::make_shared<std::string>(s)) {}
    CowString(const CowString& other) : data_(other.data_) {}  // cheap: share

    char& operator[](size_t i) {
        if (data_.use_count() > 1) {
            data_ = std::make_shared<std::string>(*data_);  // copy on write
        }
        return (*data_)[i];
    }
    const char& operator[](size_t i) const {
        return (*data_)[i];  // no copy needed for reads
    }
};

// 2. Lazy fetching — load on demand
class LargeRecord {
    mutable std::unique_ptr<Blob> blob_;
    int id_;
public:
    const Blob& getBlob() const {
        if (!blob_) {
            blob_ = fetchBlobFromDatabase(id_);  // lazy load
        }
        return *blob_;
    }
};
```

**Only beneficial when computation is frequently avoided.** If every value is always used, lazy evaluation adds overhead.

---

## Eager Evaluation — Caching and Prefetching

**[MEC-18]**

```cpp
// Caching — store recently computed values
class NameLookup {
    std::unordered_map<int, std::string> cache_;
    Database& db_;
public:
    const std::string& getName(int id) {
        auto it = cache_.find(id);
        if (it != cache_.end()) return it->second;  // cache hit
        auto result = db_.query(id);                 // cache miss
        return cache_.emplace(id, std::move(result)).first->second;
    }
};

// Prefetching — anticipate nearby access
class DataPage {
    std::vector<Record> records_;
public:
    Record getRecord(int id) {
        if (records_.empty() || !contains(id)) {
            records_ = fetchPage(id);  // fetch entire page, not just one record
        }
        return findInPage(id);
    }
};
```

---

## Temporary Objects

**[MEC-19, MEC-20, MEC-21]**

Invisible temporaries arise from implicit conversions and return-by-value:

```cpp
// Temporary from implicit conversion
void count(const std::string& s);
count("hello");  // creates temporary std::string from const char*

// Reduce with overloading [MEC-21]
void count(const char* s);       // handles common case directly
void count(const std::string& s);

// Reduce with explicit constructors [MEC-5]
class Widget {
public:
    explicit Widget(int size);  // no implicit int→Widget conversion
};
```

---

## Return Value Optimization (RVO)

**[MEC-20]**

```cpp
// GOOD — return unnamed temporary (mandatory RVO in C++17, common in C++11)
Widget createWidget() {
    return Widget(args);  // constructed directly in caller's memory
}

// GOOD — return named local (NRVO — optional but widely implemented)
Widget createWidget() {
    Widget w(args);
    // ... modify w ...
    return w;
}

// BAD — std::move on local return PREVENTS RVO
Widget createWidget() {
    Widget w(args);
    return std::move(w);  // forces move, prevents NRVO!
}

// BAD — conditional returns may prevent NRVO
Widget createWidget(bool flag) {
    Widget a, b;
    if (flag) return a;
    return b;  // compiler can't know which to construct in caller's memory
}
```

---

## Implement op in Terms of op=

**[MEC-22]**

```cpp
class Matrix {
public:
    Matrix& operator+=(const Matrix& rhs) {
        // modify *this in-place — no temporary
        for (size_t i = 0; i < size_; ++i)
            data_[i] += rhs.data_[i];
        return *this;
    }
};

// Non-member + delegates to +=
inline Matrix operator+(Matrix lhs, const Matrix& rhs) {
    return lhs += rhs;  // pass by value (copy), modify, return (RVO)
}

// Performance-critical code should use += directly
matrix1 += matrix2;  // no temporary
// Instead of:
matrix1 = matrix1 + matrix2;  // creates temporary
```

---

## noexcept for Performance

**[EMC-14]**

```cpp
class Widget {
public:
    // noexcept move — enables vector optimization
    Widget(Widget&& other) noexcept
        : data_(std::move(other.data_)) {}

    Widget& operator=(Widget&& other) noexcept {
        data_ = std::move(other.data_);
        return *this;
    }

    void swap(Widget& other) noexcept {
        using std::swap;
        swap(data_, other.data_);
    }
};
// std::vector<Widget>::push_back now uses move (not copy) during reallocation
```

**Why it matters:** Without `noexcept`, `std::vector` uses copy during reallocation for strong exception safety. With `noexcept` move, it uses move — potentially orders of magnitude faster for large vectors.

---

## emplace vs insert

**[EMC-42]**

```cpp
// INSERT — creates temporary Widget, then moves into container
v.push_back(Widget(args));

// EMPLACE — constructs Widget directly inside container, no temporary
v.emplace_back(args);

// Most beneficial when:
// 1. Value is CONSTRUCTED (not assigned) — node-based containers always construct
// 2. Argument types DIFFER from container element type
// 3. Container won't reject duplicates (sets/maps may build node then discard)

// CAVEAT — emplace bypasses explicit constructors
class Widget {
public:
    explicit Widget(int size);
};
std::vector<Widget> v;
v.push_back(42);     // compile error — explicit prevents implicit conversion (SAFE)
v.emplace_back(42);  // compiles! constructs Widget(42) directly (DANGEROUS)

// CAVEAT — emplace with raw new risks leaks
v.emplace_back(new Resource);  // if container throws → Resource leaks
v.push_back(std::make_unique<Resource>());  // SAFE
```

---

## Costs of Virtual Functions, MI, Virtual Bases, RTTI

**[MEC-24]**

| Feature | Per-Class Cost | Per-Object Cost | Per-Call Cost |
|---------|---------------|-----------------|---------------|
| Virtual function | vtbl (array of func ptrs) | vptr (1 pointer) | Indirection + no inlining |
| Multiple inheritance | Multiple vtbls | Multiple vptrs | Thunk adjustment |
| Virtual base class | — | Hidden pointer/offset | Indirection for base access |
| RTTI | type_info object | — | typeid: cheap; dynamic_cast: expensive |

- Virtual function call overhead is small (similar to function pointer), but preventing inlining can be significant for tiny functions
- `dynamic_cast` may traverse class hierarchy at runtime — O(depth) — avoid in hot paths
- Virtual base classes add complexity and size — prefer virtual bases with no data

---

## Pass by Value for Copyable, Cheap-to-Move, Always-Copied Parameters

**[EMC-41]**

```cpp
// Three conditions must ALL hold:
// 1. Parameter is copyable
// 2. Move is cheap (not std::array, not long string with SSO)
// 3. Function always copies the parameter

class Widget {
    std::string name_;
public:
    // Option 1: overload (optimal: 0 extra copies/moves)
    void setName(const std::string& n) { name_ = n; }       // lvalue: 1 copy
    void setName(std::string&& n) { name_ = std::move(n); } // rvalue: 1 move

    // Option 2: pass by value (simpler: 1 extra move)
    void setName(std::string n) { name_ = std::move(n); }
    // lvalue: 1 copy + 1 move
    // rvalue: 1 move + 1 move

    // Option 3: universal reference (optimal but complex)
    template<typename T>
    void setName(T&& n) { name_ = std::forward<T>(n); }
};

// CAVEAT: pass-by-value via assignment may not reuse existing buffer
std::string old = "very long string that has heap allocation";
w.setName("short");
// Overload: old.operator=("short") may reuse existing buffer → no allocation
// By-value: constructs new string, then moves → loses buffer reuse opportunity
```
