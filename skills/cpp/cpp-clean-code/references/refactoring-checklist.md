# C++ Refactoring Checklist

Work top to bottom. Safety issues come before style. Change in small steps, and build and test after each one.

## 1. Safety (fix first)
- [ ] No owning raw pointers; no naked `new`/`delete` (CPP4)
- [ ] No dangling `string_view`/`span`/reference to a temporary or reallocated container (CPP4)
- [ ] Classes with a raw resource follow the Rule of Five, everything else the Rule of Zero (CPP5)
- [ ] Polymorphic bases have a `virtual` destructor; overrides say `override` (CPP7)
- [ ] All members initialized (default member initializers or init list in declaration order)
- [ ] Builds clean with `-Wall -Wextra -Wpedantic`, tests clean under ASan/UBSan (CPP8)

## 2. Errors and Boundaries
- [ ] Invariants use `assert`; public preconditions throw or return `optional`/`expected` (CPP6)
- [ ] No `bool` + output-parameter error reporting (F2, CPP6)
- [ ] Empty input, zero, one, max, and negative values handled (G3, G33)
- [ ] Nesting depth ≤ 2 via guard clauses (G28, G29)

## 3. Interfaces
- [ ] `const` on variables, `const` member functions, `const T&` inputs (CPP3)
- [ ] `std::string_view` / `std::span` instead of `const char*` / pointer + length (CPP3)
- [ ] `explicit` single-argument constructors (CPP3)
- [ ] ≤ 3 parameters; no `bool` flag parameters (F1, F3)
- [ ] Minimal public surface; data members `private` (G8)

## 4. Headers and Structure
- [ ] `#pragma once`; include what you use; forward-declare where possible (CPP1)
- [ ] No `using namespace` in headers (CPP1)
- [ ] File-local helpers in an anonymous namespace (CPP1)
- [ ] Shallow hierarchies; compile-time polymorphism for closed sets (CPP7)

## 5. Clarity
- [ ] `constexpr` named constants, `enum class`, `nullptr` (CPP2, G25)
- [ ] Descriptive names in the project's convention (N1-N7)
- [ ] Functions do one thing at one level of abstraction (G30, G34)
- [ ] No duplication (G5), no dead code (G9, F4), no commented-out code (C5)
- [ ] Doxygen/comments explain *why*, units, ownership, and preconditions, not *what* (C3, C4)

## 6. Tests
- [ ] New behavior has tests, including boundaries (T1, T5)
- [ ] Random-number tests use fixed seeds (repeatable)
- [ ] Full verification loop run and reported ([verification.md](verification.md))
