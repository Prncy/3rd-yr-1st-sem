# CS351 Practice Test 01 — Errors

**Topic:** Numerical errors and error propagation  
**Total:** 25 marks  
**Suggested time:** 30–35 minutes  
**Purpose:** Short warm-up before moving to the next CS351 topics.

## Instructions

- Show your derivation steps; do not write only the final formula.
- Use absolute values when forming maximum error bounds.
- For multiplication and division, use the first-order error-propagation approximation.
- Show substitutions and calculations in the application questions.
- Attempt independently, then submit your working for marking.

---

## Question 1 — Addition and subtraction (5 marks)

Let the true values be \(x\) and \(y\), and let their approximate values be \(\bar{x}\) and \(\bar{y}\). Define the absolute errors as \(e_{Ax}=|x-\bar{x}|\) and \(e_{Ay}=|y-\bar{y}|\).

Starting from the definitions of addition and subtraction:

a. Show that the maximum absolute error bound for \(z=x+y\) is
\[
e_{Az}\leq e_{Ax}+e_{Ay}.
\]
(3)

b. Show that the same maximum absolute error bound applies to \(z=x-y\). (2)

## Question 2 — Multiplication and division (10 marks)

Let
\[
z=xy,\qquad \bar{z}=\bar{x}\bar{y}
\]
for multiplication, and
\[
z=\frac{x}{y},\qquad \bar{z}=\frac{\bar{x}}{\bar{y}}
\]
for division.

a. Derive the first-order relative-error propagation formula for multiplication. (4)

b. Derive the first-order relative-error propagation formula for division. Show the steps clearly and obtain
\[
e_{Az}\approx
\left|\frac{x}{y}\right|
\left(
\left|\frac{e_{Ax}}{x}\right|
+
\left|\frac{e_{Ay}}{y}\right|
\right).
\]
(6)

*Assume the input errors are small enough for products of error terms to be neglected. For division, assume \(y\neq 0\).*

## Question 3 — Applying addition and subtraction rules (4 marks)

Two quantities are measured as
\[
x=24.0\pm0.2,\qquad y=8.0\pm0.1.
\]

Calculate:

a. The approximate value and maximum absolute-error bound for \(x+y\). (2)

b. The approximate value and maximum absolute-error bound for \(x-y\). (2)

## Question 4 — Applying multiplication and division rules (6 marks)

Two quantities are measured as
\[
x=12.0\pm0.1,\qquad y=4.00\pm0.02.
\]

Using the first-order relative-error propagation rule, calculate:

a. The approximate product \(z=xy\), its maximum relative-error bound, and its maximum absolute-error bound. (3)

b. The approximate quotient \(z=x/y\), its maximum relative-error bound, and its maximum absolute-error bound. (3)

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
