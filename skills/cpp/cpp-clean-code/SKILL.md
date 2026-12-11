---
name: cpp-clean-code
description: Use when writing, fixing, editing, reviewing, or refactoring any C++ code. Enforces Robert Martin's complete Clean Code catalog—naming, functions, comments, DRY, and boundary conditions—plus C++ Core Guidelines on ownership (RAII), const-correctness, error handling, and header hygiene. C++ only—do not use for Python or TypeScript code.
---

# Clean C++: Complete Reference

Enforces all Clean Code principles from Robert C. Martin's Chapter 17, adapted for modern C++ and the [C++ Core Guidelines](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines).

## Before You Write Code

Match the project, not your habits (G11, G24). An existing project's choices always win:
- **Standard**: read `CMAKE_CXX_STANDARD` / `target_compile_features`. Never use a feature newer than the project's standard (`std::string_view` needs C++17, `std::span` and concepts need C++20, `std::expected` needs C++23). Propose a standard bump separately instead.
- **Style**: follow `.clang-format` and the naming already in the code.
- **Test framework**: use what the repo already uses (Catch2, GoogleTest, a hand-rolled harness). Don't introduce a second one.

### Default Setup (only when the project has not chosen)

| Concern | Default |
|---------|---------|
| Standard | C++20 |
| Style | Google C++ Style via `.clang-format` (`BasedOnStyle: Google`): `PascalCase` types and functions, `snake_case` variables, `trailing_underscore_` private members, `kConstant` constants, `snake_case.h`/`.cpp` files, `#pragma once` |
| Documentation | Doxygen comments (`@brief`, `@param`, `@return`) on public interfaces |
| Build | CMake, with a separate test executable per component |
| Tests | Catch2 v3 (`TEST_CASE` / `SECTION` / `REQUIRE`), registered with ctest |
| Checks | `-Wall -Wextra -Wpedantic`, AddressSanitizer + UndefinedBehaviorSanitizer in debug and test builds |

The examples in these skills follow this setup.

## Comments (C1-C5)
- C1: No metadata in comments (use Git)
- C2: Delete obsolete comments immediately
- C3: No redundant comments (a Doxygen `@brief` that repeats the function name counts)
- C4: Write comments well if you must
- C5: Never commit commented-out code (including `#if 0` blocks)

## Environment (E1-E2)
- E1: One command to build (`cmake -S . -B build && cmake --build build`)
- E2: One command to test (`ctest --test-dir build --output-on-failure`, or the project's test target)

## Functions (F1-F4)
- F1: Maximum 3 arguments (use a parameter struct for more)
- F2: No output arguments (return values; return a struct for several)
- F3: No flag arguments (split functions or use an `enum class`)
- F4: Delete dead functions

## General (G1-G36)
- G1: One language per file
- G2: Implement expected behavior
- G3: Handle boundary conditions
- G4: Don't override safeties (no silencing warnings with casts, no `-w`, no `const_cast` to mutate)
- G5: DRY - no duplication
- G6: Consistent abstraction levels
- G7: Base classes don't know children
- G8: Minimize public interface
- G9: Delete dead code
- G10: Variables near usage
- G11: Be consistent
- G12: Remove clutter
- G13: No artificial coupling
- G14: No feature envy
- G15: No selector arguments
- G16: No obscured intent
- G17: Code where expected
- G18: Prefer instance methods
- G19: Use explanatory variables
- G20: Function names say what they do
- G21: Understand the algorithm
- G22: Make dependencies physical
- G23: Prefer polymorphism to if/else
- G24: Follow conventions (project `.clang-format` + C++ Core Guidelines)
- G25: Named constants, not magic numbers
- G26: Be precise
- G27: Structure over convention
- G28: Encapsulate conditionals
- G29: Avoid negative conditionals
- G30: Functions do one thing
- G31: Make temporal coupling explicit
- G32: Don't be arbitrary
- G33: Encapsulate boundary conditions
- G34: One abstraction level per function
- G35: Config at high levels
- G36: Law of Demeter (no train wrecks)

## C++-Specific (CPP1-CPP8)
CPP1-CPP3 adapt the Java-specific rules (J1-J3) to C++. CPP4-CPP8 cover what C++ adds: manual resource lifetimes, undefined behavior, and two kinds of polymorphism.
- CPP1: Header hygiene: `#pragma once`, include what you use, forward-declare where possible, never `using namespace` in a header, and keep details in the `.cpp` (anonymous namespace)
- CPP2: Use `enum class` and `constexpr`, not `#define`, unscoped `enum`, or magic constants; use `nullptr`, never `NULL`/`0`
- CPP3: Make interfaces typed and `const`-correct: `const` by default, `const T&` for expensive inputs, `std::string_view`/`std::span` for read-only views, `explicit` constructors, `[[nodiscard]]` where ignoring a result is a bug
- CPP4: RAII ownership: no owning raw pointers and no naked `new`/`delete`; prefer the stack, then `std::unique_ptr`, and use `std::shared_ptr` only for genuinely shared ownership. Raw `T*`/`T&` are non-owning observers only
- CPP5: Rule of Zero (let members manage resources); Rule of Five only for a class that directly wraps a raw resource
- CPP6: Separate recoverable errors (exceptions, `std::optional`, `std::expected`) from logic bugs (`assert`); never return error codes through output parameters
- CPP7: Choose polymorphism deliberately: a closed set known at compile time → templates/concepts or `std::variant`; an open, runtime-extensible set → a shallow virtual interface (`virtual` destructor, `override`). Prefer composition to inheritance
- CPP8: Compile warning-clean (`-Wall -Wextra -Wpedantic`) and sanitizer-clean (`-fsanitize=address,undefined`); treat warnings as bugs, not noise

## Names (N1-N7)
- N1: Choose descriptive names
- N2: Right abstraction level
- N3: Use standard nomenclature
- N4: Unambiguous names
- N5: Name length matches scope
- N6: No encodings
- N7: Names describe side effects

## Tests (T1-T9)
- T1: Test everything that could break
- T2: Use coverage tools
- T3: Don't skip trivial tests
- T4: Ignored test = ambiguity question
- T5: Test boundary conditions
- T6: Exhaustively test near bugs
- T7: Look for patterns in failures
- T8: Check coverage when debugging
- T9: Tests must be fast (< 100ms each)

## Deep Dives (load when relevant)

| Reference | Covers |
|-----------|--------|
| [references/types-and-signatures.md](references/types-and-signatures.md) | CPP2, CPP3: parameter passing, `const`, views, `enum class`, `constexpr` |
| [references/resource-management.md](references/resource-management.md) | CPP4, CPP5: RAII, smart pointers, Rule of Zero/Five, dangling views |
| [references/error-handling.md](references/error-handling.md) | CPP6: exceptions vs `optional`/`expected` vs `assert`, guard clauses |
| [references/class-design.md](references/class-design.md) | CPP1, CPP7: headers, forward declarations, static vs dynamic polymorphism |
| [references/verification.md](references/verification.md) | E1, E2, CPP8: build, test, format, and static analysis commands |
| [references/refactoring-checklist.md](references/refactoring-checklist.md) | Ordered review checklist for C++ changes |

## Quick Reference Table

| Category | Rule | One-Liner |
|----------|------|-----------|
| **Comments** | C1 | No metadata (use Git) |
| | C3 | No redundant comments |
| | C5 | No commented-out code |
| **Functions** | F1 | Max 3 arguments |
| | F3 | No flag arguments |
| | F4 | Delete dead functions |
| **General** | G5 | DRY—no duplication |
| | G9 | Delete dead code |
| | G16 | No obscured intent |
| | G23 | Polymorphism over if/else |
| | G25 | Named constants, not magic numbers |
| | G30 | Functions do one thing |
| | G36 | Law of Demeter (one dot) |
| **C++** | CPP1 | `#pragma once`, minimal includes |
| | CPP3 | `const` by default |
| | CPP4 | No owning raw pointers |
| | CPP6 | Errors ≠ bugs |
| | CPP8 | Warning- and sanitizer-clean |
| **Names** | N1 | Descriptive names |
| | N5 | Name length matches scope |
| **Tests** | T5 | Test boundary conditions |
| | T9 | Tests must be fast |

## Anti-Patterns (Don't → Do)

| ❌ Don't | ✅ Do |
|----------|-------|
| Comment every line | Delete obvious comments |
| Helper for one-liner | Inline the code |
| `using namespace std;` in a header | Qualify names: `std::vector` |
| `#define MAX_QUEUE 10` | `constexpr int kMaxQueueLength = 10;` |
| `enum Color { RED }` | `enum class Color { kRed }` |
| `Server* s = new Server(...)` | `Server server(...)` or `std::make_unique<Server>(...)` |
| `void Load(const char* data, int size)` | `void Load(std::span<const std::byte> data)` |
| `bool Parse(const std::string& s, int& out)` | `std::optional<int> Parse(std::string_view s)` |
| Magic number `86400` | `constexpr int kSecondsPerDay = 86400;` |
| `Process(data, true)` | `ProcessVerbose(data)` |
| Deep nesting | Guard clauses, early returns (nesting ≤ 2) |
| `obj.a().b().c().Value()` | `obj.Value()` |
| `(int)x`, `static_cast` to hush a warning | Fix the types; `static_cast` only with intent |
| 100+ line function | Split by responsibility |

## AI Behavior

When reviewing code, identify violations by rule number (e.g., "CPP4 violation: `Customer*` returned from `new` is never deleted").
When fixing or editing code, report what was fixed (e.g., "Fixed: extracted magic number to `kSecondsPerDay` (G25)").

Before finishing any C++ task, run the verification loop in [references/verification.md](references/verification.md): format check → build with warnings → tests → static analysis. Report which steps ran and their result. If a tool is not installed, say which step was skipped—never claim a check passed when it didn't run. Fix warnings in code you touched; list pre-existing warnings elsewhere instead of fixing them unasked.
