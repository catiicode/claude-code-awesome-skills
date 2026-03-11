# Exception Safety, Type Deduction, C/C++ Interop, and Modern Syntax

---

## Exception Safety Levels

**[EC-29]**

| Level | Guarantee | Technique |
|-------|-----------|-----------|
| Basic | No leaks, object in valid (possibly changed) state | RAII for all resources |
| Strong | Operation succeeds completely or state is unchanged | Copy-and-swap |
| Nothrow | Never throws | `noexcept`, simple operations |

A function's guarantee is only as strong as the weakest function it calls.

```cpp
// Strong guarantee via copy-and-swap
class Widget {
    std::vector<int> data_;
    int priority_;
public:
    Widget& operator=(const Widget& rhs) {
        Widget temp(rhs);       // copy — if this throws, *this unchanged
        swap(*this, temp);      // swap — noexcept
        return *this;           // temp destroyed with old data
    }
    friend void swap(Widget& a, Widget& b) noexcept {
        using std::swap;
        swap(a.data_, b.data_);
        swap(a.priority_, b.priority_);
    }
};
```

---

## Catching Exceptions

**[MEC-12, MEC-13]**

```cpp
// WRONG — by value: slicing, extra copy
catch (std::exception e) { e.what(); }  // derived info lost

// WRONG — by pointer: ownership ambiguity
catch (std::exception* e) { /* who deletes e? */ }

// CORRECT — by reference: polymorphic, no slicing, no ownership issue
catch (const std::exception& e) { e.what(); }  // full derived info

// WRONG — wrong order: derived type unreachable
try { /* ... */ }
catch (const std::exception& e) { /* catches ALL — derived clause below is dead */ }
catch (const std::runtime_error& e) { /* never reached! */ }

// CORRECT — specific first
try { /* ... */ }
catch (const std::runtime_error& e) { /* specific */ }
catch (const std::exception& e) { /* general fallback */ }
```

**Throwing vs function parameters [MEC-12]:**
- Exceptions are always COPIED (even when caught by reference)
- `throw;` rethrows original exception object. `throw e;` makes a new copy
- Only two implicit conversions: inheritance-based and typed-pointer-to-void*
- Catch uses first-fit (source order), not best-fit (most specific)

---

## Exception Specifications and noexcept

**[MEC-14, EMC-14]**

```cpp
// DEPRECATED — dynamic exception specifications (removed in C++17)
void f() throw(std::runtime_error);  // don't use

// MODERN — noexcept: promise that function never throws
void swap(Widget& other) noexcept;
Widget(Widget&& rhs) noexcept;

// noexcept enables optimizations:
// - std::vector uses noexcept move during reallocation (strong exception safety)
// - Compiler can skip exception handling machinery

// Only declare noexcept when GENUINELY guaranteed
void process() noexcept {
    // If this throws → std::terminate()! No stack unwinding.
}
```

---

## Cost of Exception Handling

**[MEC-15]**

- **Code size:** Unwind tables and metadata increase binary size
- **Normal path:** Modern "zero-cost" model has near-zero runtime overhead when no exception thrown
- **Throwing path:** Extremely expensive (orders of magnitude slower than return) — stack unwinding, destructor calls, handler search
- **Optimization impact:** Even "zero-cost" exceptions can prevent some compiler optimizations (inlining, code motion)

**Guideline:** Use exceptions for truly exceptional conditions, never for normal control flow.

---

## Type Deduction

**[EMC-1, EMC-2, EMC-3, EMC-4]**

### Template Type Deduction [EMC-1]

Three cases for `template<typename T> void f(ParamType param)`:

**Case 1: ParamType is reference/pointer (not universal ref)**
```cpp
template<typename T>
void f(T& param);

int x = 27;
const int cx = x;
const int& rx = x;

f(x);   // T = int,       param = int&
f(cx);  // T = const int,  param = const int&
f(rx);  // T = const int,  param = const int& (ref-ness ignored)
```

**Case 2: ParamType is universal reference (T&&)**
```cpp
template<typename T>
void f(T&& param);

f(x);          // x is lvalue   → T = int&,  param = int&
f(cx);         // cx is lvalue  → T = const int&, param = const int&
f(27);         // 27 is rvalue  → T = int,   param = int&&
```

**Case 3: ParamType is by value**
```cpp
template<typename T>
void f(T param);  // by value — strips const, volatile, reference

f(x);   // T = int
f(cx);  // T = int (const stripped)
f(rx);  // T = int (ref and const stripped)
```

### auto Deduction [EMC-2]

Same as template deduction, with one exception:
```cpp
auto x = {27};     // std::initializer_list<int>! (template deduction would fail)
auto x = 27;       // int
auto x(27);        // int
auto x{27};        // int in C++14+, initializer_list<int> in C++11
```

### decltype [EMC-3]

```cpp
int x = 42;
decltype(x)   // int — plain name → declared type
decltype((x)) // int& — parenthesized name is lvalue expression → T&

// decltype(auto) uses decltype rules for deduction
decltype(auto) f() { int x = 0; return x; }    // returns int
decltype(auto) g() { int x = 0; return (x); }  // returns int& — DANGLING!
```

### Viewing Deduced Types [EMC-4]

```cpp
// Technique 1: deliberate compiler error
template<typename T> class TypeDisplay;
TypeDisplay<decltype(x)> td;  // error message shows the type

// Technique 2: runtime (unreliable — strips refs and cv-qualifiers)
std::cout << typeid(x).name();

// Technique 3: Boost (reliable)
#include <boost/type_index.hpp>
std::cout << boost::typeindex::type_id_with_cvr<decltype(x)>().pretty_name();
```

---

## Modern C++ Syntax Preferences

**[EMC-9, EMC-10, EMC-11, EMC-12, EMC-13]**

| Prefer | Over | Reason |
|--------|------|--------|
| `using X = T;` | `typedef T X;` | More readable, supports templatization |
| `enum class Color { Red };` | `enum Color { Red };` | No namespace pollution, no implicit conversion |
| `= delete` | Private undefined | Compile-time error, works on any function |
| `void f() override` | `virtual void f()` | Catches signature mismatches at compile time |
| `cbegin()`/`cend()` | `begin()`/`end()` | Enforces read-only when not modifying |

```cpp
// using with templates — typedef can't do this
template<typename T>
using MyAllocList = std::list<T, MyAlloc<T>>;
MyAllocList<Widget> wl;  // clean

// enum class
enum class Color { Red, Green, Blue };
Color c = Color::Red;
// int n = c;  // error! no implicit conversion
int n = static_cast<int>(c);  // explicit required

// = delete on non-member to prevent conversions
void processPointer(void*) = delete;
template<>
void processPointer<char>(char*) = delete;
```

---

## C/C++ Interoperability

**[MEC-1, MEC-2, MEC-34]**

### extern "C"

```cpp
// Header shared between C and C++
#ifdef __cplusplus
extern "C" {
#endif

void c_api_init(void);
int c_api_process(const char* data, int len);
void c_api_cleanup(void);

#ifdef __cplusplus
}
#endif
```

### Rules for Mixed Code

1. **Name mangling:** `extern "C"` suppresses C++ name mangling
2. **Memory:** Never mix `new`/`delete` with `malloc`/`free`
3. **Data structures:** Shared structs must be POD (no virtual functions, no non-trivial ctors/dtors)
4. **Exceptions:** Must NOT propagate into C code — wrap boundary functions:

```cpp
extern "C" int cpp_function(int arg) {
    try {
        return doCppWork(arg);
    } catch (const std::exception& e) {
        setErrorMessage(e.what());
        return -1;  // error code for C caller
    } catch (...) {
        setErrorMessage("unknown error");
        return -1;
    }
}
```

### Pointers vs References [MEC-1]

| Property | Pointer | Reference |
|----------|---------|-----------|
| Can be null | Yes | No |
| Can be reseated | Yes | No |
| Must be initialized | No | Yes |
| Syntax | `*p`, `p->` | Direct use |

Use references when: you always have an object and never need to change what it refers to.
Use pointers when: null is a valid state or you need to change the target.

### C++-Style Casts [MEC-2]

| Cast | Purpose | Example |
|------|---------|---------|
| `static_cast` | Well-defined conversions | `static_cast<double>(intVal)` |
| `const_cast` | Add/remove const | `const_cast<char*>(constPtr)` |
| `dynamic_cast` | Safe downcast (RTTI) | `dynamic_cast<Derived*>(basePtr)` |
| `reinterpret_cast` | Bit reinterpretation | `reinterpret_cast<uintptr_t>(ptr)` |

```cpp
// WRONG — C-style cast (hides intent, may do anything)
int* p = (int*)voidPtr;

// CORRECT — C++ cast (explicit intent, searchable, compiler-checked)
int* p = static_cast<int*>(voidPtr);
```

---

## Standard Library Awareness

**[EC-54, EC-55, MEC-35]**

Use standard components instead of reinventing:

| Need | Standard Solution |
|------|------------------|
| Dynamic array | `std::vector` |
| Associative lookup | `std::map`, `std::unordered_map` |
| String | `std::string` |
| Smart pointer | `std::unique_ptr`, `std::shared_ptr` |
| Function wrapper | `std::function` |
| Type manipulation | `<type_traits>` |
| Algorithms | `<algorithm>` (sort, find, transform, etc.) |
| Regex | `<regex>` |
| Concurrency | `<thread>`, `<mutex>`, `<atomic>`, `<future>` |
| Time | `<chrono>` |

**Boost** serves as a proving ground for future standards. Many C++11/14 features originated in Boost.

---

## Compiler Warnings

**[EC-53]**

- Compile warning-free at maximum warning level (`-Wall -Wextra -Wpedantic`)
- Different compilers warn about different things — don't rely on warnings as your only safety net
- Understand and fix root causes, don't just silence with pragmas
- Example: a warning about "hiding a virtual function" catches the bug from [EC-33] at compile time
