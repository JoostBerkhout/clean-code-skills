# Clean Code Skills for AI Agents

[![Agent Skills](https://img.shields.io/badge/Agent%20Skills-Compatible-blue)](https://agentskills.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**Teach your AI to write code that doesn't suck.**

This repository contains [Agent Skills](https://agentskills.io) that enforce Robert C. Martin's *Clean Code* principles. They work with Google Antigravity, Anthropic's Claude Code, and any agent that supports the Agent Skills standard.

## Why?

AI generates code fast, but research shows it also generates technical debt fast:

- **GitClear**: 4x increase in code duplication with AI adoption
- **Carnegie Mellon**: +30% static analysis warnings, +41% code complexity after Cursor adoption
- **Google DORA**: Negative relationship between AI adoption and software delivery stability

These skills encode battle-tested solutions to exactly these problems—directly into your AI workflow.

## What's Included

| Track | Skill | Description | Rules |
|-------|-------|-------------|-------|
| Python | `python-boy-scout` | **Orchestrator**—always leave code cleaner than you found it | Coordinates all skills |
| Python | `python-clean-code` | **Master skill** with all 66 rules | C1-C5, E1-E2, F1-F4, G1-G36, N1-N7, P1-P3, T1-T9 |
| Python | `python-clean-comments` | Minimal, accurate commenting | C1-C5 |
| Python | `python-clean-functions` | Small, focused, obvious functions | F1-F4 |
| Python | `python-clean-general` | Core principles (DRY, single responsibility) | G5, G16, G23, G25, G30, G36 |
| Python | `python-clean-names` | Descriptive, unambiguous naming | N1-N7 |
| Python | `python-clean-tests` | Fast, thorough, boundary-aware tests | T1-T9 |
| TypeScript | `ts-boy-scout` | **Orchestrator**—always leave code cleaner than you found it | Coordinates all skills |
| TypeScript | `typescript-clean-code` | **Master skill** with all 66 rules | C1-C5, E1-E2, F1-F4, G1-G36, N1-N7, TS1-TS3, T1-T9 |
| TypeScript | `ts-clean-comments` | Minimal, accurate commenting | C1-C5 |
| TypeScript | `ts-clean-functions` | Small, focused, obvious functions | F1-F4 |
| TypeScript | `ts-clean-general` | Core principles (DRY, single responsibility) | G5, G16, G23, G25, G30, G36 |
| TypeScript | `ts-clean-names` | Descriptive, unambiguous naming | N1-N7 |
| TypeScript | `ts-clean-tests` | Fast, thorough, boundary-aware tests | T1-T9 |
| C++ | `cpp-boy-scout` | **Orchestrator**—always leave code cleaner than you found it | Coordinates all skills |
| C++ | `cpp-clean-code` | **Master skill** with all 71 rules + C++ reference guides | C1-C5, E1-E2, F1-F4, G1-G36, N1-N7, CPP1-CPP8, T1-T9 |
| C++ | `cpp-clean-comments` | Minimal, accurate commenting (incl. Doxygen) | C1-C5 |
| C++ | `cpp-clean-functions` | Small, focused, obvious functions; shallow nesting | F1-F4 |
| C++ | `cpp-clean-general` | Core principles (DRY, single responsibility) | G5, G16, G23, G25, G30, G36 |
| C++ | `cpp-clean-names` | Descriptive, unambiguous naming | N1-N7 |
| C++ | `cpp-clean-tests` | Fast, thorough, boundary-aware, repeatable tests | T1-T9 |

Use the master skill for comprehensive coverage, or individual skills for targeted enforcement.

### Choose Your Language

Every skill name carries its language prefix (`cpp-`, `python-`, `ts-` for the sub-skills; `cpp-clean-code`, `python-clean-code`, `typescript-clean-code` for the master skills), so all three tracks can be installed side by side without name collisions. Each skill's description is scoped to its own language. To install only one track, copy just that track's skills:

```bash
# Python track
cp -r skills/python/* <YOUR_SKILLS_DIR>/

# TypeScript track
cp -r skills/typescript/* <YOUR_SKILLS_DIR>/

# C++ track
cp -r skills/cpp/* <YOUR_SKILLS_DIR>/
```

### The Boy Scout Rule

The boy-scout skill (`python-boy-scout`, `ts-boy-scout`, or `cpp-boy-scout`) embodies Clean Code's core philosophy:

> "Always check a module in cleaner than when you checked it out."

You don't have to make code perfect—just **a little bit better** with every touch. The boy-scout skill orchestrates the others, ensuring every code interaction leaves a trail of small improvements.

---

## Installation

Skill names are unique across tracks, so you can install one, two, or all three tracks into the same destination directory (`.agent/skills`, `.claude/skills`, `~/.claude/skills`, etc.).

### Docker Sandboxes (`sbx`)

[Docker Sandboxes](https://docs.docker.com/ai/sandboxes/workflows/agent-skills/) keep a shared skill store that is mounted into every new sandbox running a supported agent (Claude Code, Codex, Copilot, Cursor, OpenCode, …). Install straight from GitHub with `sbx skills add`.

**All three tracks** (21 skills — names are unique, so they coexist):

```bash
sbx skills add JoostBerkhout/clean-code-skills
```

**Selected tracks only** — pass each skill name to `--skill` (repeatable or comma-separated). For example, Python and C++ only:

```bash
sbx skills add JoostBerkhout/clean-code-skills --skill python-clean-code,python-boy-scout,python-clean-comments,python-clean-functions,python-clean-general,python-clean-names,python-clean-tests,cpp-clean-code,cpp-boy-scout,cpp-clean-comments,cpp-clean-functions,cpp-clean-general,cpp-clean-names,cpp-clean-tests
```

(One line, so it works in bash, zsh, and PowerShell alike.)

Skill names per track:

| Track | Master skill | Sub-skills |
|-------|--------------|------------|
| Python | `python-clean-code` | `python-boy-scout`, `python-clean-comments`, `python-clean-functions`, `python-clean-general`, `python-clean-names`, `python-clean-tests` |
| TypeScript | `typescript-clean-code` | `ts-boy-scout`, `ts-clean-comments`, `ts-clean-functions`, `ts-clean-general`, `ts-clean-names`, `ts-clean-tests` |
| C++ | `cpp-clean-code` | `cpp-boy-scout`, `cpp-clean-comments`, `cpp-clean-functions`, `cpp-clean-general`, `cpp-clean-names`, `cpp-clean-tests` |

To add a track later, run `sbx skills add` again with that track's names.

**Verify, update, remove**

```bash
sbx skills ls                       # list installed skills
sbx skills update                   # pull the latest version of every repo-added skill
sbx skills rm cpp-clean-tests       # remove a skill (add --force to skip the prompt)
```

New skills reach a running sandbox on its next start; start a new agent session if they don't show up. Sandboxes mount the store read-only by default (`--skills=readonly|readwrite|off` on `sbx run` / `sbx create`).

> [!NOTE]
> Upgrading from a version with unprefixed names (`boy-scout`, `clean-functions`, …)? Remove the old entries first so they don't shadow the new ones:
> `sbx skills rm boy-scout clean-comments clean-functions clean-general clean-names clean-tests`

### Google Antigravity

**Project-specific** (applies to one project):

```bash
# From your project root
mkdir -p .agent/skills
# Python track
cp -r skills/python/* .agent/skills/

# TypeScript track
cp -r skills/typescript/* .agent/skills/

# C++ track
cp -r skills/cpp/* .agent/skills/
```

**Global** (applies to all projects):

```bash
mkdir -p ~/.gemini/antigravity/skills
# Python track
cp -r skills/python/* ~/.gemini/antigravity/skills/

# TypeScript track
cp -r skills/typescript/* ~/.gemini/antigravity/skills/

# C++ track
cp -r skills/cpp/* ~/.gemini/antigravity/skills/
```

**Quick install** (global, one command) — pick a track:

```bash
# Python track
git clone https://github.com/ertugrul-dmr/clean-code-skills.git /tmp/clean-code-skills && \
mkdir -p ~/.gemini/antigravity/skills && \
cp -r /tmp/clean-code-skills/skills/python/* ~/.gemini/antigravity/skills/ && \
rm -rf /tmp/clean-code-skills
```

```bash
# TypeScript track
git clone https://github.com/ertugrul-dmr/clean-code-skills.git /tmp/clean-code-skills && \
mkdir -p ~/.gemini/antigravity/skills && \
cp -r /tmp/clean-code-skills/skills/typescript/* ~/.gemini/antigravity/skills/ && \
rm -rf /tmp/clean-code-skills
```

```bash
# C++ track
git clone https://github.com/ertugrul-dmr/clean-code-skills.git /tmp/clean-code-skills && \
mkdir -p ~/.gemini/antigravity/skills && \
cp -r /tmp/clean-code-skills/skills/cpp/* ~/.gemini/antigravity/skills/ && \
rm -rf /tmp/clean-code-skills
```

### Anthropic Claude Code

**Project-specific**:

```bash
# From your project root
mkdir -p .claude/skills
# Python track
cp -r skills/python/* .claude/skills/

# TypeScript track
cp -r skills/typescript/* .claude/skills/

# C++ track
cp -r skills/cpp/* .claude/skills/
```

**Global**:

```bash
mkdir -p ~/.claude/skills
# Python track
cp -r skills/python/* ~/.claude/skills/

# TypeScript track
cp -r skills/typescript/* ~/.claude/skills/

# C++ track
cp -r skills/cpp/* ~/.claude/skills/
```

**Quick install** (global, one command) — pick a track:

```bash
# Python track
git clone https://github.com/ertugrul-dmr/clean-code-skills.git /tmp/clean-code-skills && \
mkdir -p ~/.claude/skills && \
cp -r /tmp/clean-code-skills/skills/python/* ~/.claude/skills/ && \
rm -rf /tmp/clean-code-skills
```

```bash
# TypeScript track
git clone https://github.com/ertugrul-dmr/clean-code-skills.git /tmp/clean-code-skills && \
mkdir -p ~/.claude/skills && \
cp -r /tmp/clean-code-skills/skills/typescript/* ~/.claude/skills/ && \
rm -rf /tmp/clean-code-skills
```

```bash
# C++ track
git clone https://github.com/ertugrul-dmr/clean-code-skills.git /tmp/clean-code-skills && \
mkdir -p ~/.claude/skills && \
cp -r /tmp/clean-code-skills/skills/cpp/* ~/.claude/skills/ && \
rm -rf /tmp/clean-code-skills
```

**Verify**

In a running Claude Code session, confirm the skills loaded:

- Ask `What skills are available?` — you should see the track's six prefixed sub-skills (e.g. `python-boy-scout`, `python-clean-comments`, `python-clean-functions`, `python-clean-general`, `python-clean-names`, `python-clean-tests`; `ts-…` for TypeScript, `cpp-…` for C++) and its master skill (`python-clean-code`, `typescript-clean-code`, or `cpp-clean-code`) in the list.
- Or direct-invoke one: `/python-boy-scout` (or `/ts-boy-scout`, `/cpp-boy-scout`) should load the Boy Scout skill explicitly.

Skills hot-reload inside an existing `~/.claude/skills/` directory — no restart needed. If you created the directory for the first time during this session, restart Claude Code once so it starts watching it.

**Update**

Re-run the Quick install command to pull the latest version. It overwrites the seven skill directories and leaves any other skills untouched.

If you expect to update often, symlink instead of copy:

```bash
git clone https://github.com/ertugrul-dmr/clean-code-skills.git ~/src/clean-code-skills
# Pick one track — swap `python` for `typescript` or `cpp` to use another track.
cd ~/src/clean-code-skills/skills/python
for d in */; do ln -sfn "$PWD/${d%/}" "$HOME/.claude/skills/${d%/}"; done
```

Then `git pull` in `~/src/clean-code-skills` refreshes every skill.

**Uninstall**

```bash
rm -rf ~/.claude/skills/{python,ts,cpp}-{boy-scout,clean-comments,clean-functions,clean-general,clean-names,clean-tests} \
       ~/.claude/skills/{python,typescript,cpp}-clean-code
```

### Other Agent Skills-Compatible Tools

The skills follow the [Agent Skills](https://agentskills.io) open standard. Check your tool's documentation for the skills directory location, then copy the `skills/` folder contents there.

---

## Usage

Once installed, skills activate automatically based on context. Ask your agent to:

- **Write code**: "Create a user authentication module" → Skills enforce clean patterns
- **Review code**: "Review this function for issues" → Agent identifies violations by rule number
- **Refactor**: "Refactor this to be cleaner" → Agent applies all relevant rules

### Example

**Before** (10 violations):

```python
from utils import *  # P1

# Author: John, Modified: 2024-01-15  # C1
def proc(d, t, flag=False):  # N1, F1, F3
    # Process the data  # C3
    x = []  # N1
    for i in d:
        if flag:  # F3
            if i['type'] == 'A':  # G23
                x.append(i['val'] * 1.0825)  # G25
            elif i['type'] == 'B':
                x.append(i['val'] * 1.05)  # G25
        else:
            x.append(i['val'])
    return x
```

**After** (with skills active):

```python
import json
from dataclasses import dataclass
from typing import Literal

TAX_RATE_CA = 0.0825
TAX_RATE_NY = 0.05
TransactionType = Literal['CA', 'NY']

@dataclass
class Transaction:
    value: float
    type: TransactionType

def apply_tax(transaction: Transaction) -> float:
    """Apply state-specific tax to transaction value."""
    tax_rates = {'CA': TAX_RATE_CA, 'NY': TAX_RATE_NY}
    return transaction.value * (1 + tax_rates[transaction.type])

def process_transactions_with_tax(transactions: list[Transaction]) -> list[float]:
    """Calculate taxed values for all transactions."""
    return [apply_tax(t) for t in transactions]

def process_transactions_without_tax(transactions: list[Transaction]) -> list[float]:
    """Extract raw values from all transactions."""
    return [t.value for t in transactions]
```

**After (TypeScript track)**:

```ts
type TransactionType = "CA" | "NY"

const TAX_RATE_CA = 0.0825
const TAX_RATE_NY = 0.05

type Transaction = {
  value: number
  type: TransactionType
}

function applyTax(transaction: Transaction): number {
  const taxRates: Record<TransactionType, number> = {
    CA: TAX_RATE_CA,
    NY: TAX_RATE_NY,
  }
  return transaction.value * (1 + taxRates[transaction.type])
}

function processTransactionsWithTax(transactions: Transaction[]): number[] {
  return transactions.map(applyTax)
}

function processTransactionsWithoutTax(transactions: Transaction[]): number[] {
  return transactions.map((transaction) => transaction.value)
}
```

**After (C++ track)**:

```cpp
enum class TransactionType { kCalifornia, kNewYork };

constexpr double kTaxRateCalifornia = 0.0825;
constexpr double kTaxRateNewYork = 0.05;

struct Transaction {
  double value;
  TransactionType type;
};

double TaxRate(TransactionType type) {
  switch (type) {
    case TransactionType::kCalifornia: return kTaxRateCalifornia;
    case TransactionType::kNewYork: return kTaxRateNewYork;
  }
  std::unreachable();
}

double ApplyTax(const Transaction& transaction) {
  return transaction.value * (1.0 + TaxRate(transaction.type));
}

std::vector<double> ProcessTransactionsWithTax(
    std::span<const Transaction> transactions) {
  std::vector<double> taxed;
  taxed.reserve(transactions.size());
  for (const Transaction& transaction : transactions) {
    taxed.push_back(ApplyTax(transaction));
  }
  return taxed;
}
```

---

## Rule Reference

### Comments (C1-C5)
| Rule | Principle |
|------|-----------|
| C1 | No metadata in comments (use Git) |
| C2 | Delete obsolete comments immediately |
| C3 | No redundant comments |
| C4 | Write comments well if you must |
| C5 | Never commit commented-out code |

### Functions (F1-F4)
| Rule | Principle |
|------|-----------|
| F1 | Maximum 3 arguments |
| F2 | No output arguments |
| F3 | No flag arguments |
| F4 | Delete dead functions |

### General (G1-G36)
| Rule | Principle |
|------|-----------|
| G1 | One language per file |
| G2 | Implement expected behavior |
| G3 | Handle boundary conditions |
| G4 | Don't override safeties |
| G5 | DRY—no duplication |
| G6 | Consistent abstraction levels |
| G7 | Base classes don't know children |
| G8 | Minimize public interface |
| G9 | Delete dead code |
| G10 | Variables near usage |
| G11 | Be consistent |
| G12 | Remove clutter |
| G13 | No artificial coupling |
| G14 | No feature envy |
| G15 | No selector arguments |
| G16 | No obscured intent |
| G17 | Code where expected |
| G18 | Prefer instance methods |
| G19 | Use explanatory variables |
| G20 | Function names say what they do |
| G21 | Understand the algorithm |
| G22 | Make dependencies physical |
| G23 | Polymorphism over if/else |
| G24 | Follow conventions (language style guide + linter/formatter) |
| G25 | Named constants, not magic numbers |
| G26 | Be precise |
| G27 | Structure over convention |
| G28 | Encapsulate conditionals |
| G29 | Avoid negative conditionals |
| G30 | Functions do one thing |
| G31 | Make temporal coupling explicit |
| G32 | Don't be arbitrary |
| G33 | Encapsulate boundary conditions |
| G34 | One abstraction level per function |
| G35 | Config at high levels |
| G36 | Law of Demeter (one dot) |

### Names (N1-N7)
| Rule | Principle |
|------|-----------|
| N1 | Choose descriptive names |
| N2 | Names at appropriate abstraction level |
| N3 | Use standard nomenclature |
| N4 | Unambiguous names |
| N5 | Name length matches scope |
| N6 | No encodings (no Hungarian notation) |
| N7 | Names describe side effects |

### Python-Specific (P1-P3)
| Rule | Principle |
|------|-----------|
| P1 | No wildcard imports |
| P2 | Use Enums, not magic constants |
| P3 | Type hints on public interfaces |

### TypeScript-Specific (TS1-TS3)
| Rule | Principle |
|------|-----------|
| TS1 | Keep imports explicit and stable |
| TS2 | Use enums or literal unions, not magic constants |
| TS3 | Type public interfaces and avoid `any` at boundaries |

### C++-Specific (CPP1-CPP8)
| Rule | Principle |
|------|-----------|
| CPP1 | Header hygiene: `#pragma once`, include what you use, no `using namespace` in headers |
| CPP2 | `enum class` and `constexpr`, not macros or magic constants; `nullptr` |
| CPP3 | Typed, `const`-correct interfaces (`const T&`, `string_view`, `span`, `explicit`) |
| CPP4 | RAII ownership: no owning raw pointers; `unique_ptr` by default |
| CPP5 | Rule of Zero (Rule of Five only for raw-resource wrappers) |
| CPP6 | Recoverable errors (exceptions/`optional`/`expected`) ≠ logic bugs (`assert`) |
| CPP7 | Compile-time polymorphism for closed sets; shallow virtual interfaces for open sets |
| CPP8 | Warning-clean (`-Wall -Wextra -Wpedantic`) and sanitizer-clean |

### Tests (T1-T9)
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

---

## Customization

### Using Individual Skills

Don't need all the rules? Copy only the skills you want:

```bash
# Just function rules
cp -r skills/python/python-clean-functions ~/.gemini/antigravity/skills/

# Just comment rules  
cp -r skills/typescript/ts-clean-comments ~/.claude/skills/
```

### Extending Skills

Add your own rules by editing the `SKILL.md` files or creating new skill folders:

```
skills/
├── python/
│   ├── python-clean-code/
│   │   └── SKILL.md
│   └── python-clean-comments/
│       └── SKILL.md
├── typescript/
│   ├── typescript-clean-code/
│   │   └── SKILL.md
│   └── ts-clean-comments/
│       └── SKILL.md
└── my-team-standards/      # Your custom skill
    └── SKILL.md
```

### Adding Enforcement Scripts (Optional)

This repository does not ship a `scripts/` folder or lint scripts by default.
If you want stricter enforcement, create your own scripts inside the skill folder.

```
skills/python/python-clean-code/
├── SKILL.md
└── scripts/
    └── lint.py
```

---

## How Skills Work

Skills use **Progressive Disclosure**:

1. **Discovery**: Agent sees only skill names and descriptions
2. **Activation**: When your request matches a description, full instructions load
3. **Execution**: Scripts and templates load only when needed

This keeps the agent fast—it's not thinking about database migrations when you're writing a React component.

---

## Contributing

PRs welcome! Some ideas:

- [ ] Keep Python/TypeScript/C++ parity as rules evolve
- [ ] Additional language support (Go, Rust)
- [ ] Integration tests
- [ ] Pre-commit hooks
- [ ] IDE extensions

---

## Resources

- [*Clean Code*](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882) by Robert C. Martin
- [Agent Skills Standard](https://agentskills.io)
- [Antigravity Documentation](https://developers.google.com/antigravity)
- [Claude Code Documentation](https://docs.anthropic.com/claude-code)

---

## License

MIT License. See [LICENSE](LICENSE) for details.

---

*The future of programming is human intent translated by AI. Make sure the translation preserves quality, not just speed.*
