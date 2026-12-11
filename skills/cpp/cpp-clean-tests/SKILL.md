---
name: cpp-clean-tests
description: Use when writing, fixing, editing, or refactoring C++ tests (Catch2, GoogleTest, or a hand-rolled harness). Enforces Clean Code principles—fast tests, boundary coverage, one concept per test, repeatable random seeds. C++ only—do not use for Python or TypeScript code.
when_to_use: |
  Also trigger on: slow or flaky tests, hidden/skipped tests (`[.]`, `[!mayfail]`, `DISABLED_`, `GTEST_SKIP`) without a clear reason, tests that only cover the happy path, tests with multiple assertions about different concepts, unseeded random number generators in tests, exact `==` comparisons of floating-point results, missing boundary cases (empty input, off-by-one, zero rate), or asks about "coverage gap", "edge case", "did we test".
---

# Clean Tests

Use the framework the project already has. Examples use Catch2 
(`TEST_CASE` / `SECTION` / `REQUIRE`). The GoogleTest equivalents are 
`TEST` / fixtures / `EXPECT_*`.

## T1: Insufficient Tests

Test everything that could possibly break. Use coverage tools as a guide, not a goal.

```cpp
// Bad - only tests happy path
TEST_CASE("Divide", "[Divide]") {
  REQUIRE(Divide(10, 2) == 5);
}

// Good - tests edge cases too
TEST_CASE("Divide", "[Divide]") {
  SECTION("Divides evenly") { REQUIRE(Divide(10, 2) == 5); }
  SECTION("Rejects zero divisor") {
    REQUIRE_THROWS_AS(Divide(10, 0), std::invalid_argument);
  }
  SECTION("Handles negative numerator") { REQUIRE(Divide(-10, 2) == -5); }
}
```

## T2: Use a Coverage Tool

Coverage tools report gaps in your testing strategy. Don't ignore them.

```bash
# GCC: instrument, run, report
g++ -std=c++20 --coverage -O0 src/*.cpp test/test.cpp -o unit-tests && ./unit-tests
gcov -r unit-tests-*.gcda   # or, if installed: gcovr -r . --txt

# Aim for meaningful coverage, not 100%
```

## T3: Don't Skip Trivial Tests

Trivial tests document behavior and catch regressions. They're worth more than their cost.

```cpp
// Worth having - documents expected behavior
TEST_CASE("New server is idle", "[Server]") {
  Simulator sim;
  SimulationConfig config;
  const Server server(sim, config);
  REQUIRE_FALSE(server.IsBusy());
}
```

## T4: An Ignored Test Is a Question About an Ambiguity

Don't hide problems behind `[.]`, `[!mayfail]`, `DISABLED_` or `GTEST_SKIP()`. Either fix the test or delete it.

```cpp
// Bad - hiding a problem
TEST_CASE("Batch means converge", "[.][!mayfail]") {  // flaky, fix later
  ...
}

// Good - fix it (here: the flakiness was an unseeded RNG, see Repeatable below),
// or document why it's hidden and how to run it
TEST_CASE("Long-run utilization matches theory", "[.slow]") {
  // Hidden: 10^7 events (~20 s). Run with: ./unit-tests "[.slow]"
  ...
}
```

## T5: Test Boundary Conditions

Bugs congregate at boundaries. Test them explicitly.

```cpp
TEST_CASE("Paginate boundaries", "[Paginate]") {
  std::vector<int> items(100);
  std::iota(items.begin(), items.end(), 0);

  SECTION("First page") {
    const std::vector<int> first_ten(items.begin(), items.begin() + 10);
    REQUIRE(Paginate(items, 1, 10) == first_ten);
  }
  SECTION("Last page") {
    const std::vector<int> last_ten(items.end() - 10, items.end());
    REQUIRE(Paginate(items, 10, 10) == last_ten);
  }
  SECTION("Beyond last page") { REQUIRE(Paginate(items, 11, 10).empty()); }
  SECTION("Page zero is invalid") {
    REQUIRE_THROWS_AS(Paginate(items, 0, 10), std::out_of_range);
  }
  SECTION("Empty input") { REQUIRE(Paginate({}, 1, 10).empty()); }
}
```

Simulation boundaries worth testing: zero customers, a single event, 
utilization ρ → 1, an event exactly at the end of the run horizon, and ties 
in event time.

## T6: Exhaustively Test Near Bugs

When you find a bug, write tests for all similar cases. Bugs cluster.

```cpp
// Found bug: off-by-one in date calculation
// Now test ALL month boundaries
TEST_CASE("Last day of month", "[Calendar]") {
  REQUIRE(LastDayOfMonth(2024, 1) == 31);   // January
  REQUIRE(LastDayOfMonth(2024, 2) == 29);   // Leap year February
  REQUIRE(LastDayOfMonth(2023, 2) == 28);   // Non-leap February
  REQUIRE(LastDayOfMonth(1900, 2) == 28);   // Century, not leap
  REQUIRE(LastDayOfMonth(2024, 4) == 30);   // 30-day month
  REQUIRE(LastDayOfMonth(2024, 12) == 31);  // December
}
```

## T7: Patterns of Failure Are Revealing

When tests fail, look for patterns. They often point to deeper issues.

```cpp
// If every test that schedules two events at the same time fails,
// the problem isn't the tests—it's the event-queue tie-breaking.
```

## T8: Test Coverage Patterns Can Be Revealing

Look at which code paths are untested. Often they reveal design problems.

```cpp
// If you can't test a function without running a whole simulation,
// it probably does too much. Refactor for testability.
```

## T9: Tests Should Be Fast

Slow tests don't get run. Keep unit tests under 100ms each.

```cpp
// Bad - full-length run to check one property
TEST_CASE("Server becomes busy on arrival", "[Server]") {
  SimulationConfig config(1'000'000.0);
  RunSimulation(config);  // Slow!
  ...
}

// Good - exercise the unit directly
TEST_CASE("Server becomes busy on arrival", "[Server]") {
  Simulator sim;
  SimulationConfig config;
  Server server(sim, config);
  server.HandleArrival(Customer{0.0});
  REQUIRE(server.IsBusy());
}
```

## Test Organization

### F.I.R.S.T. Principles

- **Fast**: Tests should run quickly
- **Independent**: Tests shouldn't depend on each other (or on global state such as a shared RNG)
- **Repeatable**: Same result every time, any environment. **Always seed random number generators** (`std::mt19937 rng(42);`). Compare floating point with a tolerance (`Catch::Matchers::WithinAbs`, `Approx`, `EXPECT_NEAR`), never with `==`
- **Self-Validating**: Pass or fail, no manual inspection
- **Timely**: Written before or with the code, not after

### One Concept Per Test

```cpp
// Bad - testing multiple things
TEST_CASE("Server", "[Server]") {
  Simulator sim;
  SimulationConfig config;
  Server server(sim, config);
  REQUIRE_FALSE(server.IsBusy());
  server.HandleArrival(Customer{0.0});
  REQUIRE(server.IsBusy());
  server.HandleArrival(Customer{0.5});
  REQUIRE(server.QueueLength() == 1);
}

// Good - one concept per SECTION (Catch2 reruns the setup for each)
TEST_CASE("Server handles arrivals", "[Server]") {
  Simulator sim;
  SimulationConfig config;
  Server server(sim, config);

  SECTION("Starts idle") { REQUIRE_FALSE(server.IsBusy()); }

  SECTION("First arrival starts service") {
    server.HandleArrival(Customer{0.0});
    REQUIRE(server.IsBusy());
  }

  SECTION("Second arrival waits in queue") {
    server.HandleArrival(Customer{0.0});
    server.HandleArrival(Customer{0.5});
    REQUIRE(server.QueueLength() == 1);
  }
}
```

## Quick Reference

| Rule | Principle |
|------|-----------|
| T1 | Test everything that could break |
| T2 | Use coverage tools |
| T3 | Don't skip trivial tests |
| T4 | Ignored test = ambiguity question |
| T5 | Test boundary conditions |
| T6 | Exhaustively test near bugs |
| T7 | Look for patterns in failures |
| T8 | Check coverage when debugging |
| T9 | Tests must be fast (<100ms) |
