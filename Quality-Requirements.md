## 3.3 Performance requirements

| ID | Requirement | Measured |
| --- | --- | --- |
| PR-1 | The largest valid table (`0 1000 1 1000`) is shown in at most 2 seconds. | 0.88 s, MacBook Air (Mac14,2), build with `make` |
| PR-2 | The program uses at most 10 MB of memory for this table. | 1.6 MB |

## 3.4 Logical database requirements

The program has no database. It keeps one record in memory while it runs:

| Field | Type | Meaning |
| --- | --- | --- |
| xStart | double | the start value of x |
| xEnd | double | the end value of x |
| dx | double | the step |
| n | int | the upper limit of the counters |

## 3.5 Software system attributes

| ID | Attribute | Requirement | Verification |
| --- | --- | --- | --- |
| QA-1 | Reliability | The same input gives the same output. | `make test`: 9 scenarios compare the output byte by byte |
| QA-2 | Availability | The program works offline and depends on no service. | No network code in the program |
| QA-3 | Security | The program collects no personal data and uses no network. `results.txt` is replaced without a warning. | Code review |
| QA-4 | Maintainability | The code is split into the layers `core`, `io` and `ui`, and it builds without warnings with `-Wall -Wextra -pedantic`. | `make` shows no warnings |
| QA-5 | Portability | The code uses only standard C++17. It builds with `make` and with CMake. | Checked on macOS with Apple clang; the build in Visual Studio on Windows is not checked yet |

## 3.6 Environment characteristics

**Hardware.** Any computer that runs a C++ compiler. The program needs less than 10 MB of memory.

**Peripherals.** A keyboard and a screen. A printer is not needed.
