---
name: cpp-clean-general
description: Use when writing, fixing, editing, or reviewing C++ code quality. Enforces Clean Code's core principles—DRY, single responsibility, clear intent, no magic numbers, proper abstractions. C++ only—do not use for Python or TypeScript code.
when_to_use: |
  Also trigger on: duplicated logic across files or branches (G5), magic numbers or `#define` constants (G25), long if/else or switch chains on a type tag that should be polymorphism (G23), chained calls like `a.GetB().GetC().Value()` (G36), functions juggling multiple responsibilities (G30), clever bit tricks or one-liners whose intent is not obvious (G16).
---

# General Clean Code Principles

## Critical Rules

**G5: DRY (Don't Repeat Yourself)**

Every piece of knowledge has one authoritative representation.

```cpp
// Bad - duplication
const double ca_total = subtotal * 1.0825;
const double ny_total = subtotal * 1.07;

// Good - single source of truth
enum class State { kCalifornia, kNewYork };

double TaxRate(State state) {
  switch (state) {
    case State::kCalifornia: return 0.0825;
    case State::kNewYork: return 0.07;
  }
  std::unreachable();  // C++23; before that: assert(false) and a fallback return
}

double CalculateTotal(double subtotal, State state) {
  return subtotal * (1.0 + TaxRate(state));
}
```

A `switch` over an `enum class` without a `default:` lets `-Wswitch` 
warn when a new enumerator is added and not handled.

**G16: No Obscured Intent**

Don't be clever. Be clear.

```cpp
// Bad - what does this do?
return (x & 0x0F) << 4 | (y & 0x0F);

// Good - obvious intent
return PackCoordinates(x, y);
```

**G23: Prefer Polymorphism to If/Else**

```cpp
// Bad - will grow forever
double CalculatePay(const Employee& employee) {
  if (employee.type == EmployeeType::kSalaried) {
    return employee.salary;
  } else if (employee.type == EmployeeType::kHourly) {
    return employee.hours * employee.rate;
  } else if (employee.type == EmployeeType::kCommissioned) {
    return employee.base + employee.commission;
  }
  return 0.0;
}

// Good - open/closed principle (open set: virtual interface)
class Employee {
 public:
  virtual ~Employee() = default;
  virtual double CalculatePay() const = 0;
};

class SalariedEmployee final : public Employee {
 private:
  double salary_;

 public:
  explicit SalariedEmployee(double salary) : salary_(salary) {}
  double CalculatePay() const override { return salary_; }
};

// Good - closed set known up front: std::variant + std::visit
struct Salaried { double salary; };
struct Hourly { double hours; double rate; };
using Contract = std::variant<Salaried, Hourly>;

double CalculatePay(const Contract& contract) {
  return std::visit(Overloaded{
      [](const Salaried& salaried) { return salaried.salary; },
      [](const Hourly& hourly) { return hourly.hours * hourly.rate; },
  }, contract);
}
// where: template <class... Fs> struct Overloaded : Fs... { using Fs::operator()...; };
```

The variant version fails to compile when a new alternative is added but not 
handled. See `cpp-clean-code` (CPP7) for choosing between the two.

**G25: Replace Magic Numbers with Named Constants**

```cpp
// Bad
if (elapsed_time > 86400) { ... }
#define SECONDS_PER_DAY 86400

// Good
constexpr int kSecondsPerDay = 86400;
if (elapsed_time > kSecondsPerDay) { ... }
```

**G30: Functions Should Do One Thing**

If you can extract another function, your function does more than one thing.

**G36: Law of Demeter (Avoid Train Wrecks)**

```cpp
// Bad - reaching through multiple objects
const auto output_dir = context.GetOptions().GetScratchDir().AbsolutePath();

// Good - one dot
const auto output_dir = context.ScratchDirectory();
```

Fluent builders and value chains on one object (`config.WithSeed(1).WithRate(2)`) 
are not train wrecks. They don't expose other objects' internals.

## Enforcement Checklist

When reviewing AI-generated code, verify:
- [ ] No duplication (G5)
- [ ] Clear intent, no magic numbers or `#define` constants (G16, G25)
- [ ] Polymorphism over conditionals (G23)
- [ ] Functions do one thing (G30)
- [ ] No Law of Demeter violations (G36)
- [ ] Boundary conditions handled (G3)
- [ ] Dead code removed (G9)
- [ ] No warnings silenced by casts or pragmas (G4)
