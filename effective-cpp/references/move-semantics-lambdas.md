# Move Semantics, Perfect Forwarding, and Lambdas

Detailed guidance for rvalue references, move/forward, universal references, and lambda expressions.

---

## std::move and std::forward Fundamentals

**[EMC-23]**

`std::move` = unconditional cast to rvalue. `std::forward` = conditional cast (rvalue only if argument was originally rvalue). Neither generates any runtime code — they are pure compile-time casts.

```cpp
// std::move — unconditional rvalue cast
std::string s = "hello";
std::string s2 = std::move(s);  // s is now in moved-from state

// PITFALL — move from const silently copies
const std::string title = "Hello";
auto copy = std::move(title);  // COPIES! const rvalue → const T& → copy ctor

// std::forward — conditional, preserves value category
template<typename T>
void relay(T&& arg) {
    // if arg was lvalue: forwards as lvalue
    // if arg was rvalue: forwards as rvalue
    target(std::forward<T>(arg));
}
```

**Key rule:** All function parameters are lvalues (they have names). That's why `std::forward` is needed — to restore the original value category.

---

## Universal References vs Rvalue References

**[EMC-24]**

| Declaration | Type deduction? | Kind |
|------------|-----------------|------|
| `template<typename T> void f(T&& x)` | Yes | Universal reference |
| `auto&& x = expr;` | Yes | Universal reference |
| `void f(Widget&& x)` | No (Widget is concrete) | Rvalue reference |
| `void f(const T&& x)` | const blocks it | Rvalue reference |
| `vector<T>::push_back(T&& x)` | No (T fixed at class instantiation) | Rvalue reference |
| `vector<T>::emplace_back(Args&&... args)` | Yes (Args deduced per call) | Universal references |

```cpp
// Universal reference — binds to both lvalues and rvalues
template<typename T>
void wrapper(T&& arg) {
    // T deduced as: Widget& for lvalue, Widget for rvalue
    inner(std::forward<T>(arg));
}

Widget w;
wrapper(w);            // T = Widget&, arg is Widget& (lvalue ref)
wrapper(Widget{});     // T = Widget,  arg is Widget&& (rvalue ref)
wrapper(std::move(w)); // T = Widget,  arg is Widget&& (rvalue ref)
```

---

## Correct Use of move/forward

**[EMC-25]**

```cpp
// RULE: std::move on rvalue refs, std::forward on universal refs
// RULE: Apply on the LAST use only

class Widget {
    std::string name_;
    std::vector<int> data_;
public:
    // rvalue ref parameter → use std::move
    void setName(std::string&& newName) {
        name_ = std::move(newName);  // last use
    }

    // universal ref parameter → use std::forward
    template<typename T>
    void setNameGeneric(T&& newName) {
        name_ = std::forward<T>(newName);  // last use
    }
};

// WRONG — moving too early
void process(std::string name) {
    log(std::move(name));   // name moved away!
    save(name);             // BUG: name is now empty

    // CORRECT
    log(name);
    save(std::move(name));  // last use
}

// WRONG — std::move on local return (prevents RVO)
std::string makeGreeting() {
    std::string result = "Hello";
    return std::move(result);  // PREVENTS RVO!
}

// CORRECT — return by name
std::string makeGreeting() {
    std::string result = "Hello";
    return result;  // RVO or implicit move (C++11 guarantees implicit move for locals)
}

// CORRECT — move/forward when returning a parameter
template<typename T>
auto relay(T&& param) -> decltype(target(std::forward<T>(param))) {
    return target(std::forward<T>(param));
}
```

---

## Avoid Overloading on Universal References

**[EMC-26, EMC-27]**

Universal references match nearly any argument type exactly, beating other overloads.

```cpp
// WRONG — universal ref hijacks copy ctor for non-const lvalues
class Person {
    std::string name_;
public:
    template<typename T>
    explicit Person(T&& n) : name_(std::forward<T>(n)) {}
    // Person(const Person& rhs) — compiler-generated
};

Person p1("Alice");
Person p2(p1);       // calls template! T = Person&, not copy ctor
                     // because Person& is better match than const Person&

// FIX 1: enable_if constraint
class Person {
    std::string name_;
public:
    template<typename T,
             typename = typename std::enable_if<
                 !std::is_same<typename std::decay<T>::type, Person>::value
             >::type>
    explicit Person(T&& n) : name_(std::forward<T>(n)) {}
};

// FIX 2: Tag dispatch
class Person {
    std::string name_;

    template<typename T>
    void initName(T&& n, std::false_type /* not integral */) {
        name_ = std::forward<T>(n);
    }
    void initName(int id, std::true_type /* integral */) {
        name_ = nameFromId(id);
    }
public:
    template<typename T>
    explicit Person(T&& n) {
        initName(std::forward<T>(n), std::is_integral<std::decay_t<T>>{});
    }
};
```

---

## Reference Collapsing

**[EMC-28]**

| Original | Applied to T&& | Result |
|----------|---------------|--------|
| lvalue (T&) | T& && | T& (lvalue ref) |
| rvalue (T) | T && | T&& (rvalue ref) |

This is the mechanism behind universal references and `std::forward`:
- lvalue passed → T = Widget&, T&& = Widget& && = Widget& (lvalue ref)
- rvalue passed → T = Widget, T&& = Widget&& (rvalue ref)

Reference collapsing occurs in: template instantiation, auto, typedef/using, decltype.

---

## Perfect Forwarding Failure Cases

**[EMC-30]**

| Case | Problem | Workaround |
|------|---------|-----------|
| Braced initializers `{1,2,3}` | Template can't deduce type | `auto il = {1,2,3}; forward(il);` |
| `0` or `NULL` as null pointer | Deduced as int, not pointer | Use `nullptr` |
| Declaration-only static const/constexpr | Forwarding takes ref, no storage | Provide definition or copy to local |
| Overloaded function names | Can't determine which overload | Use cast: `static_cast<void(*)(int)>(f)` |
| Bitfields | Can't take ref to bitfield | Copy to local: `auto val = s.flags; forward(val);` |

---

## Move Semantics in Generic Code

**[EMC-29]**

In generic/template code, don't assume moves help:

- **Type may lack move ops:** Falls back to copy silently
- **SSO strings:** Short strings stored inline — move = copy
- **std::array:** Data stored inline — move is O(n), same as copy
- **Non-noexcept moves:** `std::vector` reallocation uses copy for strong exception safety

```cpp
// In generic code — be conservative
template<typename T>
void process(std::vector<T>& data) {
    // Don't assume T is cheap to move
    // Profile before optimizing
}

// In concrete code with known types — moves are fine
void processWidgets(std::vector<Widget>& data) {
    // Widget has noexcept move → vector uses move during reallocation
}
```

---

## Lambda Expressions

### Avoid Default Captures

**[EMC-31]**

```cpp
// WRONG — [&] risks dangling
std::function<int()> makeCounter() {
    int count = 0;
    return [&]() { return ++count; };  // count destroyed! dangling ref
}

// WRONG — [=] captures 'this', not member copies
class Processor {
    std::vector<int> data_;
public:
    std::function<int()> getCallback() {
        return [=]() { return data_.size(); };
        // [=] captures 'this' pointer, NOT a copy of data_!
        // if Processor destroyed, this dangles
    }
};

// CORRECT — explicit capture
std::function<int()> getCallback() {
    auto dataCopy = data_;
    return [dataCopy]() { return dataCopy.size(); };  // safe copy
}

// GOTCHA — static variables are NEVER captured
static int counter = 0;
auto f = [=]() { return counter; };  // counter is NOT captured — used by reference always
++counter;
f();  // returns incremented value, not captured value
```

### Init Capture (C++14) for Move-Into-Closure

**[EMC-32]**

```cpp
// C++14 — move unique_ptr into lambda
auto pw = std::make_unique<Widget>();
auto func = [pw = std::move(pw)]() {
    pw->process();
};

// C++14 — create object directly in closure
auto func = [pw = std::make_unique<Widget>()]() {
    pw->process();
};

// C++11 workaround — use std::bind
auto pw = std::make_unique<Widget>();
auto func = std::bind(
    [](const std::unique_ptr<Widget>& pw) { pw->process(); },
    std::move(pw));
```

### Perfect Forwarding in Generic Lambdas

**[EMC-33]**

```cpp
// auto&& = universal reference in lambda
auto relay = [](auto&& x) {
    return target(std::forward<decltype(x)>(x));
};

// Variadic version
auto relayAll = [](auto&&... args) {
    return target(std::forward<decltype(args)>(args)...);
};
```

### Prefer Lambdas to std::bind

**[EMC-34]**

```cpp
// WRONG — bind: opaque, evaluates at bind time
using namespace std::chrono;
auto later = std::bind(setAlarm, steady_clock::now() + 1h, _1, 30s);
// steady_clock::now() evaluated NOW, not when 'later' is called!

// CORRECT — lambda: clear, evaluates at call time
auto later = [](Sound s) {
    setAlarm(steady_clock::now() + 1h, s, 30s);
};

// WRONG — bind with overloaded function: ambiguous
void process(int);
void process(double);
auto f = std::bind(process, _1);  // which process?? Error or wrong one.

// CORRECT — lambda handles overloads naturally
auto f = [](int x) { process(x); };  // unambiguous
```
