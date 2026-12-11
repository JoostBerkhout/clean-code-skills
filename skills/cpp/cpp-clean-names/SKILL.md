---
name: cpp-clean-names
description: Use when naming, renaming, or fixing names of variables, functions, classes, namespaces, or files in C++. Enforces Clean Code principles—descriptive names, appropriate length, no encodings, consistent with the project's naming convention. C++ only—do not use for Python or TypeScript code.
when_to_use: |
  Also trigger on: single-letter or cryptic identifiers (`d`, `x`, `proc`), Hungarian notation (`strName`, `pCustomer`, `iCount`, `m_dRate`), `I`-prefixed or `C`-prefixed classes (`IRepository`, `CServer`), function names that hide side effects (e.g. `GetConfig` that also writes a file), names that break the project's casing convention, or asks like "rename this", "what does this variable mean", "clearer name".
---

# Clean Names

**First, match the project's casing convention** (G11). The examples below 
use the Google C++ Style Guide:

| Kind | Convention | Example |
|------|-----------|---------|
| Types (class, struct, enum, alias, concept) | `PascalCase` | `ArrivalEvent`, `SimulationConfig` |
| Functions and methods | `PascalCase` | `HandleArrival()`, `QueueLength()` |
| Variables and parameters | `snake_case` | `next_arrival`, `service_rate` |
| Private data members | `snake_case_` | `queue_`, `is_busy_` |
| Public struct fields | `snake_case` | `config.arrival_rate` |
| Constants, enumerators | `kPascalCase` | `kSecondsPerDay`, `Priority::kHigh` |
| Namespaces | `lower_case` | `queueing`, `queueing::detail` |
| Files | `snake_case.h` / `.cpp` | `run_simulation.h` |

If the project uses a different convention consistently, follow that one instead.

## N1: Choose Descriptive Names

Names should reveal intent. If a name requires a comment, it doesn't reveal its intent.

```cpp
// Bad - what is d?
const int d = 86400;

// Good - obvious meaning
constexpr int kSecondsPerDay = 86400;

// Bad - what does this function do?
std::vector<double> Proc(const std::vector<double>& v);

// Good - intent is clear
std::vector<double> FilterPositive(std::span<const double> numbers);
```

## N2: Choose Names at the Appropriate Level of Abstraction

Don't pick names that communicate implementation; choose names that reflect the level of abstraction of the class or function.

```cpp
// Bad - too implementation-specific
std::map<int, std::string> GetMapOfUserIdsToNames();

// Good - abstracts the data structure
UserDirectory GetUserDirectory();
```

## N3: Use Standard Nomenclature Where Possible

Use terms from the domain, design patterns, or well-known conventions.

```cpp
// Good - uses pattern name
class EventFactory {
 public:
  std::unique_ptr<Event> Create(const EventSpec& spec);
};

// Good - uses domain terms (queueing theory)
double TrafficIntensity(double arrival_rate, double service_rate);
```

Follow standard-library vocabulary where it fits: `size()`, `empty()`, 
`begin()`/`end()` on container-like types let them work with range-for 
and algorithms.

## N4: Unambiguous Names

Choose names that make the workings of a function or variable unambiguous.

```cpp
// Bad - ambiguous
void Rename(const std::string& a, const std::string& b);
double Duration(const Job& job);   // seconds? hours? simulated or wall time?

// Good - clear what's being renamed, and in which unit
void RenameFile(const std::filesystem::path& old_path,
                const std::filesystem::path& new_path);
double ServiceTimeHours(const Job& job);
```

Better still, let the type carry the unit: `std::chrono::seconds`.

## N5: Use Longer Names for Longer Scopes

Short names are fine for tiny scopes. Longer scopes need longer, more descriptive names.

```cpp
// Good - short name for tiny scope
for (const auto& c : customers) total += c.WaitTime();

// Good - longer name for namespace-scope constant
constexpr int kMaxRetryAttemptsBeforeFailure = 5;

// Bad - short name at namespace scope
constexpr int kMax = 5;
```

## N6: Avoid Encodings

Don't encode type or scope information into names. Modern editors make this unnecessary.

```cpp
// Bad - Hungarian notation
std::string str_name = "Alice";
std::vector<User> vec_users;
Customer* p_customer;
double m_dRate;

// Good - clean names
std::string name = "Alice";
std::vector<User> users;
Customer* customer;
double rate_;   // trailing _ is the project's member convention, not a type code

// Bad - interface/class prefix
class IUserRepository { ... };

// Good - just name it
class UserRepository { ... };
```

## N7: Names Should Describe Side Effects

If a function does something beyond what its name suggests, the name is misleading.

```cpp
// Bad - name doesn't mention file creation
Config GetConfig() {
  if (!std::filesystem::exists(kConfigPath)) {
    WriteDefaultConfig(kConfigPath);  // Hidden side effect!
  }
  return ReadConfig(kConfigPath);
}

// Good - name reveals behavior
Config GetOrCreateConfig() { ... }
```

A `const` member function promises no observable side effects. A name like 
`GetX()` on a non-`const` function is a hint that something is hidden.

## Quick Reference

| Rule | Principle | Example |
|------|-----------|---------|
| N1 | Descriptive names | `kSecondsPerDay` not `d` |
| N2 | Right abstraction level | `GetUserDirectory()` not `GetMapOf...` |
| N3 | Standard nomenclature | `EventFactory`, `TrafficIntensity()` |
| N4 | Unambiguous | `RenameFile(old_path, new_path)` |
| N5 | Length matches scope | Short for loops, long for globals |
| N6 | No encodings | `users` not `vec_users` |
| N7 | Describe side effects | `GetOrCreateConfig()` |
