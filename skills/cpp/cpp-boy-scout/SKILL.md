---
name: cpp-boy-scout
description: Use when fixing, editing, changing, debugging, or working with any C++ code. Applies the Boy Scout Rule—always leave code cleaner than you found it. Orchestrates other clean code skills as needed. C++ only—do not use for Python or TypeScript code.
when_to_use: |
  Also trigger on: "while you're at it", "any quick wins", "improve this a bit", "anything else obviously wrong", or when editing existing C++ and an adjacent small cleanup is possible alongside the asked-for change.
---

# The Boy Scout Rule

> "Always leave the campground cleaner than you found it."
> — Robert Baden-Powell

> "Always check a module in cleaner than when you checked it out."
> — Robert C. Martin, *Clean Code*

## The Philosophy

You don't have to make every module perfect. You simply have to make it **a little bit better** than when you found it.

If we all followed this simple rule:
- Our systems would gradually get better as they evolved
- Teams would care for the system as a whole
- The relentless deterioration of software would end

## When Working on Code

Every time you touch code, look for **at least one small improvement**:

### Quick Wins (Do These Immediately)
- Rename a poorly named variable → triggers `cpp-clean-names`
- Delete a redundant comment → triggers `cpp-clean-comments`
- Remove dead code or unused `#include`s
- Replace a magic number or `#define` with a `constexpr` constant
- Add a missing `const` or `explicit`
- Extract a deeply nested block into a well-named function

### Deeper Improvements (When Time Allows)
- Split a function that does multiple things → triggers `cpp-clean-functions`
- Remove duplication (DRY) → triggers `cpp-clean-general`
- Replace an owning raw pointer with a value or `std::unique_ptr` → triggers `cpp-clean-code`
- Add missing boundary checks
- Improve test coverage → triggers `cpp-clean-tests`

## The Rule in Practice

```cpp
// You're asked to fix a bug in this function:
void proc(double* d, int n, std::vector<double>& x, bool flag = false) {
  // process data
  for (int i = 0; i < n; i++) {
    if (d[i] > 0) {
      if (flag) {
        x.push_back(d[i] * 1.0825);  // tax
      } else {
        x.push_back(d[i]);
      }
    }
  }
}

// Don't just fix the bug and leave.
// Leave it cleaner:
constexpr double kTaxRate = 0.0825;

/// Keeps the positive values, multiplied by `factor`.
std::vector<double> ScalePositiveValues(std::span<const double> values,
                                        double factor) {
  std::vector<double> scaled;
  for (const double value : values) {
    if (value > 0.0) scaled.push_back(value * factor);
  }
  return scaled;
}

// Callers say what they mean:
const auto with_tax = ScalePositiveValues(prices, 1.0 + kTaxRate);
const auto without_tax = ScalePositiveValues(prices, 1.0);
```

**What changed:**
- ✅ Descriptive function name (N1)
- ✅ Clear parameter names (N1)
- ✅ `std::span` instead of pointer plus length (CPP3)
- ✅ Named `constexpr` constant for magic number (G25, CPP2)
- ✅ Returns a value instead of filling an output argument (F2)
- ✅ No flag argument (F3)
- ✅ Useful comment (C4)

## Skill Orchestration

This skill coordinates with specialized skills based on what you're doing:

| Task | Trigger Skill |
|------|---------------|
| Writing/reviewing any C++ | `cpp-clean-code` (master) |
| Naming variables, functions, classes | `cpp-clean-names` |
| Writing or editing comments | `cpp-clean-comments` |
| Creating or refactoring functions | `cpp-clean-functions` |
| Reviewing code quality | `cpp-clean-general` |
| Writing or reviewing tests | `cpp-clean-tests` |

## The Mindset

**Don't:**
- Leave code worse than you found it
- Say "that's not my code"
- Wait for a dedicated refactoring sprint
- Make massive changes unrelated to your task
- Reformat whole files you didn't otherwise touch

**Do:**
- Make one small improvement with every commit
- Fix what you see, even if you didn't break it
- Keep changes proportional to your task
- Leave a trail of quality improvements

## AI Behavior

When working on code:
1. Complete the requested task first
2. Identify at least one small cleanup opportunity
3. Apply the appropriate specialized skill
4. Run the verification loop from `cpp-clean-code` (build with warnings, tests)
5. Note the improvement made (e.g., "Also cleaned up: replaced `#define MAX_QUEUE` with `constexpr int kMaxQueueLength`")

When reviewing code:
1. Load `cpp-clean-code` for comprehensive rule checking
2. Flag violations by rule number
3. Suggest incremental improvements, not complete rewrites

## The Boy Scout Promise

Every piece of code you touch gets a little better. Not perfect—just better.

Over time, better compounds into excellent.
