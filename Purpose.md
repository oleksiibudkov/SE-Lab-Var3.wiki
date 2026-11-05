This document describes what the Function Table Calculator must do. The customer uses it to accept the product, and the developer uses it to build and test the product. Every requirement has an identifier and a way to verify it.

The requirements of the product are the user stories of the Product Backlog on GitHub. Each functional requirement below belongs to one user story, so the document and the Scrum board use the same numbers.
## 1.1 Definitions

| Term | Meaning |
| --- | --- |
| x | the argument of the function |
| y(x) | the value of the function of Variant 3 for one x |
| start, end, step | the first value of x, the last value of x and the distance between two values of x |
| n | the upper limit of the counters in the formula, a whole number |
| Result table | the list of pairs x and y for every x from start to end |
| User story | a requirement written as “As a …, I want …, so that …” |
| Story points (SP) | the relative size of a user story: 1, 2, 3, 5 or 8 |
| MoSCoW | a priority: Must, Should or Could have |
| Regression scenario | a recorded input with the expected output, in the folder [`tests/regression`](https://github.com/oleksiibudkov/SE-Lab-Var3/tree/main/tests/regression) |

## 1.2 System overview

The Function Table Calculator is a console program in C++. It calculates this function for every x from the start value to the end value with the given step:

```
y = 1/(2x) + Π (i + x),                  i = 1..n-2,              if x < 3
y = Π (j = 1..n) Σ (i = 1..n+3) (i + 1/(4j²)),                    if x ≥ 3
```

The user enters the data from the keyboard or loads it from a file, sees the result table and can save it to a file. The formula sets two limits: n must be greater than 3, because the upper limit n-2 of the first product must be greater than 1, and x = 0 has no value, because 1/(2x) divides by zero. The second branch does not contain x, so for the same n it gives the same y for every x ≥ 3.

## 1.3 References

1. Melnyk K. Methodical recommendation to Software Engineering laboratory practice. NTU “KhPI”, 2026.
2. IEEE Std 830-1998. Recommended Practice for Software Requirements Specifications.
3. Budkov O. Yu. Reports of laboratory works 1–3, folder `docs` of the repository.
4. Repository of the project: https://github.com/oleksiibudkov/SE-Lab-Var3
5. Scrum board of the project: https://github.com/users/oleksiibudkov/projects/1
