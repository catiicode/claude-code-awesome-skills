# Class Design, Constructors/Destructors, and Interfaces

Detailed guidance with code examples for designing classes and interfaces.

---

## Class Design Checklist

**[EC-19] Treat class design as type design.** Answer these questions:

- How are objects created and destroyed? (ctors, dtor, new/delete)
- Initialization vs assignment? (copy ctor vs operator=)
- What does pass-by-value mean? (copy ctor defines this)
- What are legal value restrictions? (invariants enforced by member functions)
- Does it fit into an inheritance graph? (virtual/non-virtual, virtual dtor)
- What type conversions are allowed? (`explicit`, conversion operators)
- What operators make sense?
- What standard functions should be disallowed? (`= delete`)
- Who should have access? (public/protected/private, friends)
- Performance, exception safety, resource guarantees?
- Is a new type really needed? (maybe a non-member function or template suffices)

---

## Special Member Functions

**[EC-5, EC-6, EMC-17]**

C++11 has six special member functions the compiler may auto-generate:
1. Default constructor
2. Destructor
3. Copy constructor
4. Copy assignment operator
5. Move constructor
6. Move assignment operator

**Generation rules:**
- Move ops generated only if NO copy ops, NO move ops, and NO destructor declared
- Declaring a move op disables (deletes) copy ops
- Declaring one move op prevents generation of the other
- Copy ops generation with user-declared dtor is deprecated
- Member function templates never suppress generation of special members

```cpp
// Rule of Zero — prefer when class manages no resources directly
class Person {
    std::string name_;
    int age_;
public:
    Person(std::string name, int age) : name_(std::move(name)), age_(age) {}
    // All six special members auto-generated correctly
};

// Rule of Five — when managing resources
class FileHandle {
public:
    explicit FileHandle(const char* path);
    ~FileHandle();
    FileHandle(const FileHandle&) = delete;             // non-copyable
    FileHandle& operator=(const FileHandle&) = delete;  // non-copyable
    FileHandle(FileHandle&& other) noexcept;
    FileHandle& operator=(FileHandle&& other) noexcept;
};

// Explicitly defaulting when you want compiler behavior + explicit declaration
class Widget {
public:
    Widget() = default;
    ~Widget() = default;
    Widget(const Widget&) = default;
    Widget& operator=(const Widget&) = default;
    Widget(Widget&&) noexcept = default;
    Widget& operator=(Widget&&) noexcept = default;
};
```

---

## Disallowing Functions

**[EC-6, EMC-11]**

```cpp
// C++11: = delete (preferred — compile-time error, works on any function)
class NonCopyable {
public:
    NonCopyable() = default;
    NonCopyable(const NonCopyable&) = delete;
    NonCopyable& operator=(const NonCopyable&) = delete;
};

// = delete on non-member functions — prevent undesirable conversions
void processInt(int val);
void processInt(double) = delete;   // no implicit double→int
void processInt(bool) = delete;     // no implicit bool→int
void processInt(char) = delete;     // no implicit char→int
```

---

## Constructors

**[EC-4, EC-9, MEC-4, MEC-5]**

**Initialization lists [EC-4]:**
```cpp
// WRONG — default-construct then assign (double work)
class Widget {
    std::string name_;
    int count_;
public:
    Widget(const std::string& n, int c) {
        name_ = n;   // default-construct + copy-assign
        count_ = c;
    }
};

// CORRECT — direct initialization, declaration order
class Widget {
    std::string name_;  // initialized first (declared first)
    int count_;         // initialized second
public:
    Widget(const std::string& n, int c)
        : name_(n), count_(c) {}   // list order matches declaration order
};
```

**Explicit constructors [MEC-5, EC-18]:**
```cpp
// WRONG — allows implicit conversion
class Rational {
public:
    Rational(int numerator, int denominator = 1);  // implicit from int!
};
void process(Rational r);
process(42);  // compiles — silent conversion from int

// CORRECT
class Rational {
public:
    explicit Rational(int numerator, int denominator = 1);
};
process(42);              // compile error
process(Rational(42));    // OK — explicit
```

**No default ctor if it doesn't make sense [MEC-4]:**
```cpp
// WRONG — default ctor creates invalid object
class DatabaseConnection {
public:
    DatabaseConnection() : connected_(false) {}  // invalid state!
    void query(const std::string& sql) {
        if (!connected_) throw std::logic_error("not connected");  // every method checks
    }
};

// CORRECT — no default ctor, object always valid
class DatabaseConnection {
public:
    explicit DatabaseConnection(const std::string& connStr)
        : handle_(connect(connStr)) {}
    void query(const std::string& sql) { /* always valid */ }
};
```

**Static initialization order fiasco [EC-4]:**
```cpp
// WRONG — initialization order across translation units is undefined
// file1.cpp
FileSystem fileSystem;          // non-local static
// file2.cpp
Directory tempDir(fileSystem);  // may use uninitialized fileSystem!

// CORRECT — construct on first use
FileSystem& getFileSystem() {
    static FileSystem fs;       // local static — initialized on first call
    return fs;
}
```

---

## Data Members

**[EC-22]**

```cpp
// WRONG — public data member
class Widget {
public:
    int count;  // no encapsulation, no invariant protection
};

// CORRECT — private with accessors
class Widget {
    int count_ = 0;
public:
    int count() const { return count_; }
    void setCount(int n) {
        if (n < 0) throw std::invalid_argument("negative count");
        count_ = n;
    }
};
```

`protected` is no better than `public`: changing a protected member breaks all derived classes.

---

## Interface Design

**[EC-18, EC-20, EC-21, EC-23, EC-24]**

**Easy to use correctly, hard to use incorrectly [EC-18]:**
```cpp
// WRONG — easy to swap month and day
Date(int month, int day, int year);

// CORRECT — wrapper types prevent errors
class Month {
    int val_;
    explicit Month(int m) : val_(m) {}
public:
    static Month Jan() { return Month(1); }
    static Month Feb() { return Month(2); }
    static Month Mar() { return Month(3); }
    // ...
};
Date(Month::Mar(), Day(30), Year(2024));
```

**Pass-by-reference-to-const [EC-20]:**
```cpp
// WRONG — copies and slices
void display(std::string text);        // copies entire string
void process(Base item);               // slices derived parts!

// CORRECT
void display(const std::string& text); // no copy
void process(const Base& item);        // no slicing, polymorphic

// EXCEPTION — built-in types, iterators, function objects: pass by value
void setCount(int n);
void advance(Iterator it, int n);
```

**Don't return references when you must return objects [EC-21]:**
```cpp
// WRONG — dangling reference to stack object
const Rational& operator*(const Rational& a, const Rational& b) {
    Rational result(a.n * b.n, a.d * b.d);
    return result;  // dangling!
}

// CORRECT — return by value, rely on RVO
Rational operator*(const Rational& a, const Rational& b) {
    return Rational(a.n * b.n, a.d * b.d);  // RVO eliminates copy
}
```

**Non-member non-friend for encapsulation [EC-23]:**
```cpp
// Prefer non-member in same namespace — fewer functions access private parts
namespace WebBrowser {
    class Browser { /* ... */ };
    void clearCache(Browser& b);       // non-member, non-friend
    void clearHistory(Browser& b);
    void clearEverything(Browser& b);  // convenience, calls the above
}
```

**Non-member for symmetric type conversions [EC-24]:**
```cpp
// WRONG — member operator: 2 * rational fails (no conversion on this)
class Rational {
public:
    Rational operator*(const Rational& rhs) const;
};
Rational r(1, 2);
auto a = r * 2;   // OK: r.operator*(Rational(2))
auto b = 2 * r;   // ERROR: 2.operator*(r) — int has no such method

// CORRECT — non-member: conversions on all arguments
Rational operator*(const Rational& lhs, const Rational& rhs);
auto b = 2 * r;   // OK: operator*(Rational(2), r)
```

---

## Non-Throwing Swap

**[EC-25]**

```cpp
class Widget {
    struct Impl;
    std::unique_ptr<Impl> pImpl_;
public:
    void swap(Widget& other) noexcept {
        using std::swap;
        swap(pImpl_, other.pImpl_);  // pointer swap — O(1)
    }
};

// Non-member in same namespace — ADL-findable
inline void swap(Widget& a, Widget& b) noexcept {
    a.swap(b);
}

// Callers should always write:
using std::swap;
swap(a, b);  // ADL finds Widget::swap if available, else std::swap
```

---

## Const Correctness

**[EC-3, EMC-16]**

```cpp
// const with pointers
const char* p1;        // pointer to const char (data is const)
char* const p2;        // const pointer to char (pointer is const)
const char* const p3;  // const pointer to const char (both const)

// const member function — avoids duplication
class TextBlock {
    std::string text_;
public:
    const char& operator[](std::size_t pos) const {
        return text_[pos];
    }
    char& operator[](std::size_t pos) {
        return const_cast<char&>(
            static_cast<const TextBlock&>(*this)[pos]);  // call const version
    }
};

// Thread safety for const functions with mutable members [EMC-16]
class Cache {
    mutable std::mutex m_;
    mutable int cachedValue_;
    mutable bool valid_ = false;
public:
    int compute() const {
        std::lock_guard<std::mutex> lock(m_);
        if (!valid_) {
            cachedValue_ = expensiveComputation();
            valid_ = true;
        }
        return cachedValue_;
    }
};
```

---

## constexpr

**[EC-2, EMC-15]**

```cpp
// constexpr objects — compile-time constants
constexpr int kMaxSize = 100;         // usable as array size, template arg
constexpr double kPi = 3.14159265;

// constexpr functions — compile-time when called with compile-time args
constexpr int factorial(int n) {
    return n <= 1 ? 1 : n * factorial(n - 1);  // C++11: single return only
}
constexpr int val = factorial(5);   // computed at compile time
int runtime_n = getUserInput();
int val2 = factorial(runtime_n);    // computed at runtime — also valid

// Class-scope constants
class GameBoard {
    static constexpr int kSize = 8;
    // C++11: if ODR-used, define in .cpp: constexpr int GameBoard::kSize;
    enum { kLegacySize = 8 };  // enum hack: never ODR-used, no memory
};
```

**Note:** `constexpr` is part of the interface. Removing it later may break client code.

---

## User-Defined Conversion Functions

**[MEC-5]**

```cpp
// WRONG — implicit conversion operator causes surprises
class Rational {
public:
    operator double() const { return double(num_) / den_; }
};
Rational r(1, 2);
std::cout << r;  // prints 0.5 — is this intended?

// CORRECT — named conversion function
class Rational {
public:
    double toDouble() const { return double(num_) / den_; }
};
std::cout << r.toDouble();  // explicit intent
```

---

## Prefix vs Postfix Increment

**[MEC-6]**

```cpp
class Counter {
    int val_;
public:
    // Prefix: increment, return reference (efficient)
    Counter& operator++() {
        ++val_;
        return *this;
    }
    // Postfix: save copy, call prefix, return copy (extra temporary)
    const Counter operator++(int) {
        Counter old = *this;
        ++(*this);      // delegate to prefix
        return old;
    }
};

// Prefer prefix when return value is unused
for (auto it = v.begin(); it != v.end(); ++it)  // prefix: no temporary
```

---

## Operator Overloading Patterns

**[EC-10, MEC-22]**

```cpp
// Assignment returns *this by reference for chaining [EC-10]
Widget& Widget::operator=(const Widget& rhs) {
    // ... implementation ...
    return *this;
}

// Implement + in terms of += for consistency [MEC-22]
class Rational {
public:
    Rational& operator+=(const Rational& rhs) {
        num_ = num_ * rhs.den_ + rhs.num_ * den_;
        den_ *= rhs.den_;
        return *this;
    }
};
inline Rational operator+(Rational lhs, const Rational& rhs) {
    return lhs += rhs;  // copy + modify + RVO
}
```

---

## Object Count Limiting

**[MEC-26]**

```cpp
// Singleton pattern
class Printer {
    Printer() { /* ... */ }
public:
    Printer(const Printer&) = delete;
    Printer& operator=(const Printer&) = delete;
    static Printer& instance() {
        static Printer p;  // thread-safe in C++11
        return p;
    }
};

// N-object limit via CRTP
template<typename T>
class Counted {
    static int count_;
    static const int maxCount_;
protected:
    Counted() {
        if (count_ >= maxCount_)
            throw std::runtime_error("too many objects");
        ++count_;
    }
    ~Counted() { --count_; }
};
class SpecialWidget : private Counted<SpecialWidget> {
    // automatically limited
};
```
