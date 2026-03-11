# Inheritance, Object-Oriented Design, and Templates

Detailed guidance for inheritance hierarchies, OO design patterns, and template programming.

---

## Public Inheritance = "is-a"

**[EC-32]**

Every derived class object IS a base class object. Test: can a derived object be used correctly wherever a base is expected?

```cpp
// WRONG — penguins can't fly
class Bird {
public:
    virtual void fly() { /* ... */ }
};
class Penguin : public Bird {};  // Penguin IS-A Bird, but can't fly!

// CORRECT — separate flying and non-flying
class Bird {
public:
    virtual void eat() = 0;
};
class FlyingBird : public Bird {
public:
    virtual void fly() { /* ... */ }
};
class Penguin : public Bird { /* no fly() */ };
class Eagle : public FlyingBird { /* has fly() */ };
```

---

## Interface vs Implementation Inheritance

**[EC-34]**

| Declaration | Inherits | Derived Must Override? |
|------------|----------|----------------------|
| `virtual void f() = 0;` | Interface only | Yes (required) |
| `virtual void f() { impl; }` | Interface + default impl | No (optional, gets default) |
| `void f() { impl; }` | Interface + mandatory impl | No (must NOT redefine) |

**Danger with simple virtual (interface + default):**
```cpp
class Airplane {
public:
    virtual void fly(const Airport& dest) {
        // default: fly to dest via standard route
    }
};
class ModelA : public Airplane {};  // OK, default is correct
class ModelC : public Airplane {};  // BUG: should have overridden! Gets wrong default silently.

// SAFER — pure virtual + separate default
class Airplane {
public:
    virtual void fly(const Airport& dest) = 0;
protected:
    void defaultFly(const Airport& dest) { /* default impl */ }
};
class ModelA : public Airplane {
public:
    void fly(const Airport& dest) override { defaultFly(dest); }
};
class ModelC : public Airplane {
public:
    void fly(const Airport& dest) override { /* ModelC-specific */ }
};
```

---

## Non-Virtual Interface (NVI) Idiom

**[EC-35]**

Public non-virtual wrapper controls pre/post-conditions; private virtual is the customization point.

```cpp
class Shape {
public:
    // Stable public interface — never overridden
    void draw() const {
        validateState();     // pre-condition
        doDraw();            // customization point
        logDrawn();          // post-condition
    }
private:
    virtual void doDraw() const = 0;  // derived classes override THIS
    void validateState() const { /* ... */ }
    void logDrawn() const { /* ... */ }
};

class Circle : public Shape {
private:
    void doDraw() const override { /* circle-specific drawing */ }
};
```

---

## Alternatives to Virtual Functions

**[EC-35]**

```cpp
// Strategy via std::function — most flexible
class GameCharacter {
    std::function<int(const GameCharacter&)> healthCalc_;
public:
    explicit GameCharacter(std::function<int(const GameCharacter&)> calc)
        : healthCalc_(std::move(calc)) {}
    int healthValue() const { return healthCalc_(*this); }
};

// Different strategies per instance:
int defaultCalc(const GameCharacter& gc) { return /* ... */; }
int aggressiveCalc(const GameCharacter& gc) { return /* ... */; }

GameCharacter hero(defaultCalc);
GameCharacter villain(aggressiveCalc);

// Can even use lambdas:
GameCharacter boss([](const GameCharacter& gc) { return /* ... */; });
```

---

## Composition vs Inheritance

**[EC-38, EC-39]**

```cpp
// "has-a" — composition (application domain)
class Person {
    std::string name_;    // Person HAS-A name
    Address address_;     // Person HAS-A address
};

// "is-implemented-in-terms-of" — composition (implementation domain)
// WRONG — Set IS-NOT-A list (different invariants)
class Set : public std::list<T> {};  // list allows duplicates!

// CORRECT — Set USES a list internally
template<typename T>
class Set {
    std::list<T> data_;  // implementation detail
public:
    void insert(const T& val) {
        if (std::find(data_.begin(), data_.end(), val) == data_.end())
            data_.push_back(val);
    }
};

// Private inheritance — "implemented-in-terms-of" at class level
// Use only when you need access to protected members or EBO
class Widget : private Timer {      // reuse Timer implementation
    void onTick() override { /* ... */ }  // access to protected virtual
};
// Prefer composition when possible
```

---

## Multiple Inheritance

**[EC-40]**

```cpp
// Legitimate use: public interface + private implementation
class IPrintable {
public:
    virtual ~IPrintable() = default;
    virtual void print() const = 0;
};
class PrintHelper {
protected:
    void printTo(std::ostream& os, const std::string& s) const { os << s; }
};

class Document : public IPrintable, private PrintHelper {
public:
    void print() const override { printTo(std::cout, content_); }
};

// Diamond problem — use virtual inheritance
class File : public virtual IOObject {};
class InputFile : public virtual File {};
class OutputFile : public virtual File {};
class IOFile : public InputFile, public OutputFile {};
// Virtual base: one copy of File, but adds vptr overhead + complex initialization
// Rule: virtual bases should have no data when possible
```

---

## Avoiding Name Hiding

**[EC-33]**

```cpp
class Base {
public:
    virtual void process(int x);
    virtual void process(double x);
};

// WRONG — hides ALL Base::process overloads
class Derived : public Base {
public:
    void process(int x) override;
    // Base::process(double) is now hidden!
};

// CORRECT — bring all overloads into scope
class Derived : public Base {
public:
    using Base::process;           // unhides all overloads
    void process(int x) override;  // override specific one
};
```

---

## Abstract Base Classes

**[MEC-33]**

```cpp
// WRONG — concrete base class enables slicing
class Animal {
    std::string name_;
public:
    Animal& operator=(const Animal& rhs) { name_ = rhs.name_; return *this; }
};
class Dog : public Animal { int tricks_; };
class Cat : public Animal { bool indoor_; };

Animal* a = new Dog;
Animal* b = new Cat;
*a = *b;  // SLICES: only Animal part copied, Dog becomes corrupted hybrid

// CORRECT — abstract base prevents instantiation + slicing
class AbstractAnimal {
public:
    virtual ~AbstractAnimal() = default;
    virtual std::unique_ptr<AbstractAnimal> clone() const = 0;
protected:
    AbstractAnimal& operator=(const AbstractAnimal&) = default;
};
```

---

## Double/Multiple Dispatch

**[MEC-31]**

```cpp
// Approach: virtual function + dynamic_cast
class GameObject {
public:
    virtual void collideWith(GameObject& other) = 0;
};
class Spaceship : public GameObject {
public:
    void collideWith(GameObject& other) override {
        if (auto* asteroid = dynamic_cast<Asteroid*>(&other)) {
            handleCollision(*asteroid);
        } else if (auto* station = dynamic_cast<SpaceStation*>(&other)) {
            handleCollision(*station);
        }
    }
private:
    void handleCollision(Asteroid& a) { /* ... */ }
    void handleCollision(SpaceStation& s) { /* ... */ }
};
// Drawback: must update when new types are added
```

---

## Templates — typename for Dependent Types

**[EC-42]**

```cpp
// WRONG — compiler doesn't know C::iterator is a type
template<typename C>
void print(const C& container) {
    C::iterator it = container.begin();  // error!
}

// CORRECT
template<typename C>
void print(const C& container) {
    typename C::iterator it = container.begin();
}

// EXCEPTION: no typename in base class lists or member init lists
template<typename T>
class Derived : public Base<T>::Nested {  // no typename here
    Derived(int x) : Base<T>::Nested(x) {} // no typename here either
};
```

---

## Accessing Templatized Base Class Names

**[EC-43]**

```cpp
template<typename T>
class Base {
public:
    void doSomething() { /* ... */ }
};

// WRONG — compiler won't look in Base<T>
template<typename T>
class Derived : public Base<T> {
public:
    void work() {
        doSomething();  // error: name not found!
    }
};

// CORRECT — three options:
template<typename T>
class Derived : public Base<T> {
public:
    void work() {
        this->doSomething();             // option 1: this-> (recommended)
    }
    using Base<T>::doSomething;          // option 2: using declaration
    // Base<T>::doSomething();           // option 3: explicit (disables virtual dispatch!)
};
```

---

## Preventing Template Code Bloat

**[EC-44]**

```cpp
// WRONG — separate binary code for Matrix<double,5> and Matrix<double,10>
template<typename T, int N>
class Matrix {
public:
    void invert() { /* N lines of identical logic */ }
};

// CORRECT — factor N-independent code into base
template<typename T>
class MatrixBase {
protected:
    void invert(T* data, int n) { /* single implementation */ }
};

template<typename T, int N>
class Matrix : private MatrixBase<T> {
    T data_[N * N];
public:
    void invert() { MatrixBase<T>::invert(data_, N); }
};
```

---

## Member Function Templates for Compatible Types

**[EC-45]**

```cpp
template<typename T>
class SmartPtr {
    T* ptr_;
public:
    // Generalized copy ctor — accepts compatible types
    template<typename U>
    SmartPtr(const SmartPtr<U>& other)
        : ptr_(other.get()) {}  // compiles only if U* converts to T*

    T* get() const { return ptr_; }
};

// SmartPtr<Derived> → SmartPtr<Base> works (Derived* → Base*)
// SmartPtr<Base> → SmartPtr<Derived> fails (Base* ↛ Derived*)

// IMPORTANT: generalized copy ctor does NOT suppress default copy ctor!
// Declare the default one explicitly if you want to control it.
```

---

## Friend Functions in Templates for Conversions

**[EC-46]**

```cpp
template<typename T>
class Rational {
    T num_, den_;
public:
    Rational(T n = 0, T d = 1) : num_(n), den_(d) {}

    // friend inside template → concrete function when instantiated
    friend Rational operator*(const Rational& lhs, const Rational& rhs) {
        return Rational(lhs.num_ * rhs.num_, lhs.den_ * rhs.den_);
    }
};

Rational<int> r(1, 2);
auto result = 2 * r;  // works! 2 implicitly converts to Rational<int>
// Without friend: template argument deduction blocks implicit conversion
```

---

## Traits and Tag Dispatch

**[EC-47]**

```cpp
// Compile-time algorithm selection via iterator category
template<typename Iter>
void advance_impl(Iter& it, int n, std::random_access_iterator_tag) {
    it += n;  // O(1)
}
template<typename Iter>
void advance_impl(Iter& it, int n, std::input_iterator_tag) {
    for (int i = 0; i < n; ++i) ++it;  // O(n)
}

template<typename Iter>
void advance(Iter& it, int n) {
    advance_impl(it, n,
        typename std::iterator_traits<Iter>::iterator_category{});
}
```

---

## Template Metaprogramming (TMP)

**[EC-48]**

```cpp
// Compile-time factorial
template<int N>
struct Factorial {
    static constexpr int value = N * Factorial<N-1>::value;
};
template<>
struct Factorial<0> {
    static constexpr int value = 1;
};

constexpr int f5 = Factorial<5>::value;  // 120, computed at compile time

// Type traits for compile-time decisions
template<typename T>
void processImpl(T& val, std::true_type /* is_integral */) {
    // optimized path for integers
}
template<typename T>
void processImpl(T& val, std::false_type /* is_integral */) {
    // general path
}
template<typename T>
void process(T& val) {
    processImpl(val, std::is_integral<T>{});
}
```

**Trade-offs:** TMP enables zero-runtime-cost abstractions but increases compile times and produces difficult error messages. Use when the performance benefit is measurable.
