## 3.1 External interface requirements

| ID | Interface | Requirement |
| --- | --- | --- |
| EI-1 | Console | The program reads from the standard input and writes to the standard output. |
| EI-2 | Input file | A text file with four numbers separated by spaces or new lines, in the order `start end step n`. The default name is `input.txt`. |
| EI-3 | Output file | The text file `results.txt` in the current folder: a line with the data, an empty line and the table. |

## 3.2 Functional requirements

The status shows the state of the user story on the Scrum board. In the column “Verification”, a name in code font is a regression scenario run by `make test`.

### US-4: Enter data from the keyboard ([#46](https://github.com/oleksiibudkov/SE-Lab-Var3/issues/46))

**As** a user, **I want** to type the input values and get a clear message about every wrong value, **so that** I can fix a mistake at once.

Priority: Must. Estimate: 5 SP. Status: Done.

| ID | Requirement | Verification |
| --- | --- | --- |
| FR-1.1 | The program asks for start, end, step and n, one value at a time. | `keyboard_errors` |
| FR-1.2 | Text that is not a number is rejected with a message and an example, and the program asks again. | `keyboard_errors` |
| FR-1.3 | An end value smaller than the start value is rejected. | `keyboard_errors` |
| FR-1.4 | A step that is not greater than 0 is rejected. | `keyboard_errors` |
| FR-1.5 | A value of n that is not whole, is smaller than 4 or is greater than 1000 is rejected. | `keyboard_errors` |
| FR-1.6 | After the last value the program shows the accepted data. | `keyboard_errors` |

### US-5: Load data from a file ([#49](https://github.com/oleksiibudkov/SE-Lab-Var3/issues/49))

**As** a user, **I want** to load the input values from a file, **so that** I don't type them every time.

Priority: Should. Estimate: 3 SP. Status: Done.

| ID | Requirement | Verification |
| --- | --- | --- |
| FR-2.1 | The user can type a file name or press Enter to use `input.txt`. | `file_ok` |
| FR-2.2 | The values of the file pass the same checks as the values from the keyboard. | `file_bad` |
| FR-2.3 | A missing file, a file without four numbers and a file with extra values give a message that names the problem. | `file_missing`, `file_bad` |
| FR-2.4 | If the file is wrong, the current data does not change. | `file_bad` |

### US-3: See the table of y(x) ([#42](https://github.com/oleksiibudkov/SE-Lab-Var3/issues/42))

**As** a user, **I want** to see y for every x from the start to the end value with a chosen step, **so that** I can study how the function changes.

Priority: Must. Estimate: 5 SP. Status: Done, except FR-3.3.

| ID | Requirement | Verification |
| --- | --- | --- |
| FR-3.1 | The program calculates y by the formula of section 1.2. For start -2, end 4, step 1 and n = 5 the values of y are -0.25, -0.5, not defined, 24.5, 60.25, 6.54826e+07 and 6.54826e+07. | `file_ok` |
| FR-3.2 | The table shows the first value at x = start and adds the step for every next row, up to the end value. | `fractional_step` |
| FR-3.3 | The table has at most 1000 rows. A step that gives more rows is rejected with a message. | Known deviation, see below |
| FR-3.4 | For x = 0 the table shows “not defined”. | `file_ok`, `fractional_step` |
| FR-3.5 | A value that exceeds the range of the type is shown as “too large”. | `big_values` |
| FR-3.6 | Without entered data the table is not built, and the program says how to enter the data. | `no_data` |

**Known deviation.** The current program does not meet FR-3.3 in every case. The input `0 1000 1 1000` gives 1001 rows. When start = end, the check does not limit a very small step: `1 1 1e-15 5` gives 1 000 001 rows, and `1 1 1e-300 5` prints without an end. The fix is planned as task [#92](https://github.com/oleksiibudkov/SE-Lab-Var3/issues/92) in Sprint 5.

### US-6: Save the table to a file ([#52](https://github.com/oleksiibudkov/SE-Lab-Var3/issues/52))

**As** a user, **I want** to save the result table to a file, **so that** I can use it later.

Priority: Should. Estimate: 2 SP. Status: Done.

| ID | Requirement | Verification |
| --- | --- | --- |
| FR-4.1 | After the table the program asks whether to save it; only y and n are accepted. | `big_values` |
| FR-4.2 | With the answer y the program writes `results.txt` and confirms it. | `keyboard_errors`, `fractional_step` |
| FR-4.3 | If the file cannot be created, the program shows a message and continues to work. | Manual check with a read-only folder |

### US-7: Use the program without a manual ([#54](https://github.com/oleksiibudkov/SE-Lab-Var3/issues/54))

**As** a new user, **I want** a main menu and a help screen, **so that** I understand how to work with the program.

Priority: Should. Estimate: 3 SP. Status: Done.

| ID | Requirement | Verification |
| --- | --- | --- |
| FR-5.1 | The main menu shows the formula, the current data and the options 1–4 and 0. | `menu_errors` |
| FR-5.2 | A wrong or empty choice gives a message, and the menu appears again. | `menu_errors` |
| FR-5.3 | Help explains every input value, the file format and the special results. | `menu_errors` |
| FR-5.4 | The end of input ends the program with a message and the exit code 0. | `input_ended` |

### US-11: Never crash on bad input ([#77](https://github.com/oleksiibudkov/SE-Lab-Var3/issues/77))

**As** a user, **I want** the program to handle any wrong input or file problem, **so that** it never stops unexpectedly.

Priority: Must. Estimate: 5 SP. Status: Planned, Sprint 5.

| ID | Requirement | Verification |
| --- | --- | --- |
| FR-6.1 | Wrong values and file errors are reported with a message, not a crash. | Unit tests, Sprint 5 |
| FR-6.2 | Errors are handled with exceptions in one place. | Code review, Sprint 5 |

### US-13: Choose the precision of the table ([#85](https://github.com/oleksiibudkov/SE-Lab-Var3/issues/85))

**As** a user, **I want** to choose how many digits the table shows, **so that** the results are easier to read.

Priority: Could. Estimate: 2 SP. Status: Not planned yet.

| ID | Requirement | Verification |
| --- | --- | --- |
| FR-7.1 | The precision from 1 to 10 digits is set in the menu. | When it is planned |
| FR-7.2 | The precision is used both on the screen and in `results.txt`. | When it is planned |

### US-14: Export the table to CSV ([#86](https://github.com/oleksiibudkov/SE-Lab-Var3/issues/86))

**As** a user, **I want** to save the table as a CSV file, **so that** I can open it in Excel.

Priority: Could. Estimate: 3 SP. Status: Not planned yet.

| ID | Requirement | Verification |
| --- | --- | --- |
| FR-8.1 | The file has the header `x,y` and one row for every x. | When it is planned |
| FR-8.2 | “not defined” and “too large” are kept as text. | When it is planned |
