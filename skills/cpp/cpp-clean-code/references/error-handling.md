# Error Handling (CPP6)

First decide **whose fault** a failure is. That choice picks the mechanism.

| Situation | Example | Mechanism |
|-----------|---------|-----------|
| Bug in *our* code: an invariant is broken | queue non-empty while server idle | `assert(...)` (debug builds) |
| Caller broke a documented precondition at a public boundary | negative arrival rate | throw `std::invalid_argument` / `std::out_of_range` |
| Absence is a normal outcome | no free ambulance right now | return `std::optional<T>` |
| Expected failure the caller must handle and needs a reason for | malformed CSV line | `std::expected<T, Error>` (C++23) or a domain exception |
| Environment failed | file missing, out of memory | throw (`std::runtime_error` or a domain type) |

**Match the repo.** If the codebase reports errors with exceptions, keep doing that. Don't introduce `std::expected` into a C++17 project or mix three styles in one module (G11).

## Logic Bugs: `assert`

```cpp
#include <cassert>

void Server::HandleServiceCompletion() {
  assert(is_busy_ && "completion scheduled for an idle server");
  ...
}
```

- An `assert` documents an invariant and fails loudly in debug/test builds. It must have no side effects (it vanishes under `NDEBUG`).
- Don't "handle" impossible states with `if (...) return;`. That hides bugs.

## Preconditions at Public Boundaries: Exceptions

```cpp
explicit ExponentialArrivals(double rate) : distribution_(rate) {
  if (rate <= 0.0) {
    throw std::invalid_argument("arrival rate must be positive");
  }
}
```

- Throw by value and catch by `const&`: `catch (const std::invalid_argument& error)`.
- Throw standard or domain types derived from `std::exception`, never `int` or strings.
- Don't use exceptions for ordinary control flow (e.g. "end of queue").
- Mark move constructors, destructors, and `swap` `noexcept`.

## Expected Absence: `std::optional`

```cpp
// Bad - sentinel value and output argument
bool FindIdleAmbulance(Ambulance*& result);   // or: returns -1 when none

// Good
[[nodiscard]] std::optional<std::size_t> FindIdleAmbulanceIndex() const;

if (const auto index = FindIdleAmbulanceIndex()) {
  Dispatch(ambulances_[*index], emergency);
}
```

## Expected Failure with a Reason: `std::expected` (C++23)

```cpp
enum class ParseError { kMissingField, kNotANumber };

[[nodiscard]] std::expected<Emergency, ParseError> ParseEmergency(
    std::string_view csv_line);

const auto emergency = ParseEmergency(line);
if (!emergency) {
  ReportSkippedLine(line, emergency.error());
  return;
}
Schedule(*emergency);
```

Before C++23, use an exception or a small result struct. Never use `bool` + output parameter (F2).

## Guard Clauses: Keep Nesting ≤ 2

Handle the edge cases first and return. The main path then reads straight down.

```cpp
// Bad - arrow code, nesting depth 4
double AverageWait(const std::vector<Customer>& served) {
  double result = 0.0;
  if (!served.empty()) {
    double total = 0.0;
    for (const auto& customer : served) {
      if (customer.HasStartedService()) {
        if (customer.WaitTime() > 0.0) {
          total += customer.WaitTime();
        }
      }
    }
    result = total / served.size();
  }
  return result;
}

// Good - guard clause + extracted predicate
double AverageWait(std::span<const Customer> served) {
  if (served.empty()) return 0.0;

  double total_wait = 0.0;
  for (const Customer& customer : served) {
    if (customer.HasStartedService()) total_wait += customer.WaitTime();
  }
  return total_wait / static_cast<double>(served.size());
}
```

## Exception Safety Comes from RAII

If every resource is owned by an object (CPP4), an exception can't leak anything, so you need no `try`/`catch` for cleanup. Catch only where you can actually *do* something: retry, translate, report at the top level.
