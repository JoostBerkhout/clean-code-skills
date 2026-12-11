# Types and Signatures (CPP2, CPP3)

A signature is the cheapest documentation you will ever write: the compiler checks it.

## Parameter Passing

| Intent | Cheap to copy (`int`, `double`, `std::string_view`, `std::span`) | Expensive (`std::string`, `std::vector`, classes) |
|--------|------|------|
| Read only | `T` | `const T&` |
| Read a string | `std::string_view` (C++17) | `std::string_view` |
| Read a contiguous range | `std::span<const T>` (C++20) | `std::span<const T>` |
| Function keeps a copy | `T` | `T` by value, then `std::move` into the member |
| Function modifies the caller's object | `T&` (rare—see F2) | `T&` |
| Produce a result | return `T` | return `T` (move/RVO makes it cheap) |
| Maybe no result | return `std::optional<T>` | return `std::optional<T>` |

```cpp
// Bad - pointer plus length, mutable reference for an input, output argument
bool ComputeMean(double* samples, int count, std::string& label, double& mean);

// Good - views in, value out
[[nodiscard]] double Mean(std::span<const double> samples);
```

`std::span<const double>` accepts a `std::vector<double>`, a `std::array<double, N>`, and a C array without copies or overloads.

On C++14/17 projects without `std::span`, use `const std::vector<T>&`. Never fall back to pointer-plus-length.

## `const` by Default

Make everything `const` unless it must change. Mutation should be visible.

```cpp
// Bad
double utilization = busy_time / sim_time;
size_t QueueLength() { return queue_.size(); }

// Good
const double utilization = busy_time / sim_time;
size_t QueueLength() const { return queue_.size(); }
```

- Member functions that don't change observable state are `const`.
- Don't `const`-qualify by-value parameters in declarations (it's noise in the interface). You may add it in the definition.
- Don't return `const T` by value (it blocks moves).

## Constructors and Conversions

```cpp
// Bad - silently converts a double into a SimulationConfig
SimulationConfig(double sim_time);

// Good
explicit SimulationConfig(double sim_time);
```

- Mark single-argument constructors, and constructors whose arguments all have defaults, `explicit`.
- Prefer brace or default member initializers so no member is ever uninitialized:

```cpp
class Server {
 private:
  bool is_busy_ = false;
  double busy_since_ = 0.0;
};
```

- Initialize members in the initializer list, in declaration order (`-Wreorder` catches mistakes).

## `enum class`, `constexpr`, `nullptr`

```cpp
// Bad
#define MAX_QUEUE_LENGTH 10
enum Priority { LOW, HIGH };         // leaks LOW/HIGH, converts to int
Customer* next = NULL;

// Good
constexpr int kMaxQueueLength = 10;
enum class Priority { kLow, kHigh }; // scoped, no implicit int conversion
Customer* next = nullptr;
```

- `constexpr` variables are typed, scoped, and visible to the debugger. Macros are none of these.
- Use macros only for what the language can't do (include guards when `#pragma once` is unavailable, conditional compilation).
- Prefer `constexpr` functions to function-like macros.

## `[[nodiscard]]`

Use it on functions whose only purpose is their result, especially when ignoring it is a silent bug:

```cpp
[[nodiscard]] std::optional<Hospital> FindNearestHospital(
    const Location& location) const;
```

Don't put it on every getter. It's for results whose loss is a bug.

## `auto`

- Use `auto` when the type is obvious from the right-hand side (`auto server = std::make_unique<Server>(...)`) or unspeakable (lambdas, iterators).
- Spell out the type when it carries meaning the reader needs: `const double mean_wait = ...`, not `const auto mean_wait = ...` (`auto` from an integer division hides a bug).

## Casts

- No C-style casts `(int)x`. Use `static_cast<int>(x)` so the intent is searchable.
- A cast added only to silence `-Wconversion`/`-Wsign-compare` is G4 (overriding a safety). Fix the types instead, e.g. use `std::size_t` for indices and `std::ssize()` (C++20) for signed sizes.
- `reinterpret_cast` and `const_cast` need a comment explaining why they're safe.
