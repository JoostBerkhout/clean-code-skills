# Verification Loop (E1, E2, CPP8)

Run this before declaring any C++ task finished. It is cheap compared with shipping undefined behavior.

## 0. Detect the Toolchain

```bash
for tool in g++ clang++ cmake ctest ninja clang-format clang-tidy cppcheck gcovr; do
  printf '%-13s %s\n' "$tool" "$(command -v "$tool" || echo MISSING)"
done
grep -rhoE 'CMAKE_CXX_STANDARD [0-9]+|cxx_std_[0-9]+' --include=CMakeLists.txt . | sort | uniq -c
```

Use the project's standard (`-std=c++17`, `-std=c++20`, …), defaulting to `-std=c++20`. Skip any step whose tool is missing, and **say so in your report**.

## 1. Format (if `clang-format` exists)

```bash
clang-format --dry-run --Werror path/to/changed.cpp path/to/changed.h
```

This uses the nearest `.clang-format`. Apply fixes with `clang-format -i` **only to files you changed**. Reformatting untouched files buries the real diff.

## 2. Build with Warnings

**With CMake** (E1):

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug -DCMAKE_EXPORT_COMPILE_COMMANDS=ON \
      -DCMAKE_CXX_FLAGS="-Wall -Wextra -Wpedantic -fsanitize=address,undefined"
cmake --build build -j
```

Use a fresh build directory. Don't reuse an IDE's `cmake-build-*` folder: different flags force a full rebuild there.

**Without CMake** (single task or no build system installed), compile the changed translation units directly:

```bash
g++ -std=c++20 -Wall -Wextra -Wpedantic -fsyntax-only -Iinclude -Isrc path/to/changed.cpp
```

Add `-isystem <dir>` for third-party headers (e.g. a vendored `catch.hpp`) so their warnings don't drown yours.

- New warnings in code you touched are failures (CPP8): fix them, don't silence them (G4).
- Pre-existing warnings in untouched code: list them in your report and leave them alone unless asked (Boy Scout rule: proportional changes).
- Use `-Werror` only on the compile command for your own files, not globally on third-party code.

**Catch2 v2** (`catch.hpp` ≤ 2.13.x) fails to compile against glibc ≥ 2.34 (`call to non-'constexpr' function 'long int sysconf(int)'`). Add `-DCATCH_CONFIG_NO_POSIX_SIGNALS` to the flags above (in `CMAKE_CXX_FLAGS` too), or upgrade to Catch2 v3.

## 3. Run the Tests (E2)

**With CMake:**

```bash
ctest --test-dir build --output-on-failure
```

If ctest says `No tests were found!!!`, the project builds test executables without registering them (no `enable_testing()`/`add_test`). List the targets, then build and run the test executables:

```bash
cmake --build build --target help | grep -iE 'tests?:'
cmake --build build --target <test-target> && ./build/<path>/<test-target>
```

**Without CMake:** link the sources (minus the file containing `main`) with the test file, sanitizers on:

```bash
g++ -std=c++20 -g -fsanitize=address,undefined -Isrc -isystem third_party \
    $(ls src/*.cpp | grep -v '/main.cpp$') test/test.cpp -o /tmp/unit-tests && /tmp/unit-tests
```

AddressSanitizer and UndefinedBehaviorSanitizer reports are failures, even when every assertion passes.

## 4. Static Analysis (if available)

**clang-tidy** (needs `build/compile_commands.json` from step 2):

```bash
clang-tidy -p build path/to/changed.cpp \
  --header-filter="^$PWD/" --exclude-header-filter='/(_deps|third_party|vendor)/' \
  --checks='-*,bugprone-*,cppcoreguidelines-*,modernize-*,performance-*,readability-*,-modernize-use-trailing-return-type,-modernize-use-nodiscard,-cppcoreguidelines-avoid-const-or-ref-data-members,-readability-braces-around-statements,-performance-enum-size'
```

- Without `--header-filter`, clang-tidy silently drops every finding in your own headers. The exclude pattern (clang-tidy ≥ 19) keeps fetched and vendored dependencies out.
- Disabled checks and why: `modernize-use-nodiscard` (`[[nodiscard]]` only where ignoring a result is a bug, CPP3); `avoid-const-or-ref-data-members` (reference members are fine for long-lived collaborators, CPP4); `braces-around-statements` (Google style allows a one-line `if (x) return;`); `performance-enum-size` (micro-optimization noise).
- When the repo has a `.clang-tidy` file, drop `--checks` and use the repo's configuration.

**cppcheck**, run on the changed files:

```bash
cppcheck --enable=warning,style,performance --std=c++20 --inline-suppr --quiet \
  --suppress=missingIncludeSystem -Iinclude -Isrc path/to/changed.cpp
```

Prefer this to `--project=build/compile_commands.json`. In a repo holding several independent programs (e.g. one per exercise), whole-project mode reports false `ctuOneDefinitionRuleViolation` errors for classes that share a name. Under `CMAKE_UNITY_BUILD` the database also lists generated `unity_*.cxx` files instead of your sources.

**GCC fallback**: if neither tool is installed, GCC's analyzer is a useful fallback (slower, C++ support is partial). It needs real compilation: `-fsyntax-only` silently skips it.

```bash
g++ -std=c++20 -fanalyzer -c -Isrc path/to/changed.cpp -o /dev/null
```

Triage findings against the rules: fix those in code you changed, and report the rest.

## 5. Coverage (T2, optional)

```bash
g++ -std=c++20 --coverage -O0 ... -o unit-tests && ./unit-tests
gcov -r unit-tests-*.gcda         # GCC names data files <exe>-<source>.gcda; -r skips system headers
gcovr -r . --txt                  # nicer summary, if installed
```

## Report

End the task with a short table, for example:

| Step | Result |
|------|--------|
| clang-format | skipped (not installed) |
| Build (`-Wall -Wextra -Wpedantic`) | ✅ no new warnings; 2 pre-existing in `server.h` (`-Wreorder`) |
| Tests (ASan+UBSan) | ✅ 10 assertions / 1 test case |
| clang-tidy / cppcheck | skipped (not installed); `-fanalyzer` clean |
