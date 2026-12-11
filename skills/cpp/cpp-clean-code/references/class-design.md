# Class and File Design (CPP1, CPP7)

## Header Hygiene (CPP1)

A header is a public interface. Every line in it costs compile time for every includer and couples them to your choices.

```cpp
// ambulance.h
#pragma once

#include <vector>

#include "location.h"   // needed: Location is stored by value

// Forward declarations: only referenced by pointer/reference here
class ControlRoom;
class Hospital;

class Ambulance {
 private:
  Location position_;
  ControlRoom& control_room_;
  const Hospital* destination_ = nullptr;

 public:
  Ambulance(Location base, ControlRoom& control_room);
  void DriveTo(const Hospital& hospital);
};
```

- Use `#pragma once` (or include guards if the project uses them consistently).
- **Include what you use.** Each file includes the headers for the names it uses, and doesn't rely on transitive includes.
- **Forward-declare** types used only by reference, pointer, or in function declarations. Include the full header in the `.cpp`.
- **Never `using namespace` in a header.** In a `.cpp`, prefer qualified names or a targeted `using std::vector;`.
- Order includes as the formatter expects. Google style is: related header, C/system headers, other libraries, project headers, with blank lines between groups.

## Hide Implementation Details

```cpp
// run_simulation.cpp
#include "run_simulation.h"

namespace {

constexpr double kWarmUpFraction = 0.1;

double WarmUpTime(const SimulationConfig& config) {
  return kWarmUpFraction * config.sim_time;
}

}  // namespace

void RunSimulation(const SimulationConfig& config) { ... }
```

- Helpers only one `.cpp` uses go in an anonymous namespace, not in the header and not `static` at global scope.
- Keep data members `private` (G8). Expose behavior (`server.IsBusy()`), not state (`server.is_busy`).
- Use plain `struct`s with public fields only for passive data with no invariants (e.g. a parameter struct).

## Choosing Polymorphism (CPP7)

| The set of variants is... | Use |
|---------------------------|-----|
| Fixed at compile time, chosen at compile time | Templates constrained by a C++20 `concept` |
| Fixed and known, chosen at runtime | `std::variant` + `std::visit` |
| Open (new types added later) or heterogeneous in one container | Virtual interface |

### Compile-Time: Concepts

```cpp
template <typename T>
concept ServiceTimeDistribution = requires(T distribution, std::mt19937& rng) {
  { distribution(rng) } -> std::convertible_to<double>;
};

template <ServiceTimeDistribution Distribution>
class Server {
 private:
  Distribution service_time_;
  ...
};
```

You get zero virtual-call overhead, and a misuse fails with an error that names the concept.

### Runtime, Open Set: Shallow Virtual Interface

A discrete-event scheduler holding many different event types in one queue is the textbook case for virtual dispatch:

```cpp
class Event {
 public:
  virtual ~Event() = default;
  virtual void Action(Simulator& sim) = 0;
};

class ArrivalEvent final : public Event {
 private:
  Server& server_;

 public:
  explicit ArrivalEvent(Server& server) : server_(server) {}
  void Action(Simulator& sim) override;
};
```

- Mark overrides `override` (never repeat `virtual`). Mark leaf classes `final`.
- Keep hierarchies **one level deep**: an interface and its implementations. If a base class holds data and behavior that children tweak, prefer composition: inject a strategy object or a `std::function`.
- Base classes never mention their children (G7). If you see `dynamic_cast<Derived*>` in a branch, the behavior belongs in a virtual function (G23).
- Don't call virtual functions from constructors or destructors.

### Composition over Inheritance

```cpp
// Bad - inheritance for reuse
class LoggingServer : public Server { ... };

// Good - has-a, swappable, testable
class Server {
 private:
  EventLog& log_;
};
```
