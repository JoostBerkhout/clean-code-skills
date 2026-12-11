---
name: cpp-clean-comments
description: Use when writing, fixing, editing, or reviewing C++ comments and Doxygen documentation. Enforces Clean Code principles—no metadata, no redundancy, no commented-out code. C++ only—do not use for Python or TypeScript code.
when_to_use: |
  Also trigger on: commented-out code blocks or `#if 0` regions, TODO/FIXME banners, author/ticket/date metadata in comments or `@author`/`@date` tags, Doxygen that no longer matches the signature, `@brief` lines that restate the function name, redundant comments that restate the code (e.g. `++i;  // increment i`), or asks like "is this comment useful", "why is this block commented".
---

# Clean Comments

## C1: No Inappropriate Information

Comments shouldn't hold metadata. Use Git for author names, change history, 
ticket numbers, and dates. Comments are for technical notes about code only.

```cpp
// Bad
/**
 * @author J. Doe
 * @date 2024-01-15
 * Changed for ticket SIM-42
 */
```

## C2: Delete Obsolete Comments

If a comment describes code that no longer exists or works differently, 
delete it immediately. Stale comments become "floating islands of 
irrelevance and misdirection." This includes Doxygen `@param` entries for 
parameters that were renamed or removed.

## C3: No Redundant Comments

```cpp
// Bad - the code already says this
++i;  // increment i
server.Reset();  // reset the server

/**
 * @brief Gets the queue length.
 * @return The queue length
 */
std::size_t QueueLength() const;

// Good - explains WHY, not WHAT
++i;  // events are 1-indexed in the trace output
```

## C4: Write Comments Well

If a comment is worth writing, write it well:
- Choose words carefully
- Use correct grammar
- Don't ramble or state the obvious
- Be brief

When the project documents public interfaces with Doxygen, write what the 
signature *cannot* say: units, valid ranges, ownership, lifetime, complexity, 
thrown exceptions.

```cpp
// Bad - restates the types
/**
 * @param rate The rate
 * @param sim The simulator
 */

// Good - adds information the signature lacks
/**
 * @brief Schedules the next arrival of a Poisson process.
 * @param rate Arrivals per hour (λ); must be positive
 * @param sim Simulator that takes shared ownership of the event
 * @throws std::invalid_argument if rate <= 0
 */
void ScheduleNextArrival(double rate, Simulator& sim);
```

## C5: Never Commit Commented-Out Code

```cpp
// DELETE THIS - it's an abomination
// double OldCalculateTax(double income) {
//   return income * 0.15;
// }

#if 0  // same thing, different syntax - delete it too
void LegacyScheduler() { ... }
#endif
```

Who knows how old it is? Who knows if it's meaningful? Delete it. 
Git remembers everything.

## The Goal

The best comment is the code itself. If you need a comment to explain 
what code does, refactor first, comment last.
