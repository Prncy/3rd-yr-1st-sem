# CS351 Practice Test 01 — Errors

**Topic:** Numerical errors and error propagation  
**Total:** 25 marks  
**Suggested time:** 30–35 minutes  
**Purpose:** A short warm-up before moving to the next CS351 topics.

## Before you begin: notation guide

The formulas in this test are written in a simpler text format.

| Symbol or notation | Meaning |
|---|---|
| `x`, `y` | True values |
| `x_approx`, `y_approx` | Approximate (measured or calculated) values |
| `eAx`, `eAy` | Absolute errors in x and y |
| `eAz` | Absolute error in the result z |
| `abs(value)` | Absolute value: the size of a value without its positive or negative sign |
| `/` | Division |
| `*` | Multiplication |
| `<=` | Less than or equal to |
| `approx` | Approximately equal to |

For example, `x / y` means x divided by y. The notation `abs(x)` means the absolute value of x.

## Instructions

- Show your derivation steps; do not write only the final formula.
- Use absolute values when forming maximum error bounds.
- For multiplication and division, use the first-order error-propagation approximation.
- Show substitutions and calculations in the application questions.
- Attempt independently, then submit your working for marking.

---

## Question 1 — Addition and subtraction (5 marks)

Let `x` and `y` be the true values, and let `x_approx` and `y_approx` be their approximate values.

The absolute errors are:

```
eAx = abs(x - x_approx)
eAy = abs(y - y_approx)
```

Starting from the definitions of addition and subtraction:

**a.** Show that the maximum absolute-error bound for adding the two values is:

```
eAz <= eAx + eAy
```

(3 marks)

**b.** Show that the same maximum absolute-error bound applies when subtracting the two values.

(2 marks)

## Question 2 — Multiplication and division (10 marks)

For multiplication:

```
True result:        z = x * y
Approximate result: z_approx = x_approx * y_approx
```

For division:

```
True result:        z = x / y
Approximate result: z_approx = x_approx / y_approx
```

**a.** Derive the first-order relative-error propagation formula for multiplication.

(4 marks)

**b.** Derive the first-order relative-error propagation formula for division. Show your steps clearly and obtain:

```
eAz approx abs(x / y) * (
    abs(eAx / x) + abs(eAy / y)
)
```

(6 marks)

*Assume the input errors are small enough that products of error terms can be ignored. For division, y must not be zero.*

## Question 3 — Applying addition and subtraction rules (4 marks)

Two quantities are measured as:

```
x = 24.0 +/- 0.2
y =  8.0 +/- 0.1
```

Calculate:

**a.** The approximate value and maximum absolute-error bound for `x + y`.

(2 marks)

**b.** The approximate value and maximum absolute-error bound for `x - y`.

(2 marks)

## Question 4 — Applying multiplication and division rules (6 marks)

Two quantities are measured as:

```
x = 12.0 +/- 0.1
y =  4.00 +/- 0.02
```

Using the first-order relative-error propagation rule, calculate:

**a.** The approximate product `z = x * y`, its maximum relative-error bound, and its maximum absolute-error bound.

(3 marks)

**b.** The approximate quotient `z = x / y`, its maximum relative-error bound, and its maximum absolute-error bound.

(3 marks)

---

## Submission checklist

- [ ] I showed the derivation steps in Questions 1 and 2.
- [ ] I used absolute values when calculating error bounds.
- [ ] I distinguished relative error from absolute error.
- [ ] I showed substitutions and working in Questions 3 and 4.

## Marking record

Leave this section unchanged until the test has been marked.

- **Score:** /25
- **Percentage:**
- **Strengths:**
- **Corrections required:**
- **Mastery decision:** Not yet assessed
