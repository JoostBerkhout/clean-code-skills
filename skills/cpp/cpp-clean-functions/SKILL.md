---
name: cpp-clean-functions
description: Use when writing, fixing, editing, or refactoring C++ functions and member functions. Enforces Clean Code principles—maximum 3 arguments, single responsibility, no flag parameters, shallow nesting. C++ only—do not use for Python or TypeScript code.
when_to_use: |
  Also trigger on: functions or constructors with 4+ parameters, boolean flag parameters like `bool verbose`, non-const reference parameters used to return results (`bool Parse(..., int& out)`), pointer-plus-length parameter pairs, nesting deeper than two levels, unused functions or `static` helpers, or asks like "too many arguments", "split this function", "is this still used".
---

# Clean Functions

## F1: Too Many Arguments (Maximum 3)

```cpp
// Bad - too many parameters, easy to swap two doubles by accident
SimulationResult RunSimulation(double sim_time, double arrival_rate,
                               double service_rate, int num_servers,
                               unsigned int seed, bool log_events);

// Good - a parameter struct; C++20 designated initializers name each field
struct QueueParameters {
  double arrival_rate = 0.8;
  double service_rate = 1.0;
  int num_servers = 1;
};

SimulationResult RunSimulation(const QueueParameters& queue,
                               double sim_time, unsigned int seed);

const auto result = RunSimulation({.arrival_rate = 0.9, .num_servers = 2},
                                  10000.0, 42);
```

More than 3 arguments means your function is doing too much or needs 
a data structure.

## F2: No Output Arguments

Don't return results through non-`const` reference or pointer parameters. 
Return values instead. Move semantics and copy elision make it cheap.

```cpp
// Bad - result smuggled out through a reference
void ComputeStatistics(const std::vector<double>& waits, double& mean,
                       double& variance);

// Good - return a value (a struct for several results)
struct SampleStatistics {
  double mean;
  double variance;
};

SampleStatistics ComputeStatistics(std::span<const double> waits);

const auto [mean, variance] = ComputeStatistics(waits);
```

Exception: a member function that changes its own object (`server.HandleArrival(customer)`) is not an output argument. That's what objects are for.

## F3: No Flag Arguments

Boolean flags mean your function does at least two things.

```cpp
// Bad - what does `true` mean at the call site?
void Render(bool is_test);
Render(true);

// Good - split into two functions
void RenderTestPage();
void RenderProductionPage();

// Good - when the variants are genuinely one operation, name the choice
enum class Logging { kSilent, kVerbose };
SimulationResult RunSimulation(const SimulationConfig& config, Logging logging);
RunSimulation(config, Logging::kVerbose);
```

## F4: Delete Dead Functions

If it's not called, delete it. No "just in case" code. Git preserves history.

Compiler help: `-Wunused-function` flags unused `static` and anonymous-namespace 
functions. Unused public functions need a search across the codebase.

## Keep Nesting Shallow (≤ 2 Levels)

Use guard clauses to handle edge cases first. The main path then reads 
straight down (see G28, G29, G34).

```cpp
// Bad - arrow code
void Dispatcher::HandleRequest(const Request& request) {
  if (request.IsValid()) {
    if (auto vehicle = FindIdleVehicle()) {
      if (vehicle->CanReach(request.location)) {
        vehicle->Dispatch(request);
      }
    } else {
      waiting_.push(request);
    }
  }
}

// Good - guard clauses
void Dispatcher::HandleRequest(const Request& request) {
  if (!request.IsValid()) return;

  Vehicle* vehicle = FindIdleVehicle();
  if (vehicle == nullptr) {
    waiting_.push(request);
    return;
  }
  if (vehicle->CanReach(request.location)) vehicle->Dispatch(request);
}
```
