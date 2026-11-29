# Fixed vs Variable Mortgage Calculator for Spain

> Variable vs fixed mortgage in Spain: compare total interest at a Euríbor level you choose and find the Euríbor break-even for your loan.

- Web: https://apps.schimpf.es/morgage-calc/fixed-or-variable-mortgage-calculator/
- App: Spain Mortgage Calculator, https://apps.schimpf.es/morgage-calc/index.md
## How the answer is worked out

The calculator builds two payment schedules for the same loan, month by month. The fixed loan charges the TIN you enter. The variable loan charges Euríbor plus your spread, and Euríbor is held at the level you type for the whole term. Each month the interest is the balance times the annual rate divided by 12, rounded to cents. The payment follows the French (annuity) formula. The difference between the two total interest figures is the headline.

The break-even is the constant Euríbor level at which both loans cost the same total interest. The calculator finds it by searching between -1 % and 15 %. If Euríbor stays below that level, the variable loan is cheaper. If it stays above, the fixed loan is cheaper. Euríbor rarely stays flat for 30 years, so compare the break-even with the level you expect on average.

## Worked example

Loan of 200,000 € over 30 years. Fixed rate 2.60 %. Variable at Euríbor + 0.60 points.

| Euríbor | Variable rate | Total interest, fixed | Total interest, variable |
|---|---|---|---|
| 2.00 % | 2.60 % | about 88,300 € | about 88,300 € |
| 3.00 % | 3.60 % | about 88,300 € | about 127,300 € |

At 2.00 % both loans charge 2.60 %, so 2.00 % is the break-even. At a constant 3.00 %, the monthly payment is about 800.72 € fixed and about 909.28 € variable, and fixed is cheaper by about 39,000 € over 30 years.

## What the calculator leaves out

- Euríbor that moves. Hipoteca runs Euríbor best, base and worst scenarios (reached over 24 months) and 1,000 random futures with a Vasicek model, and shows payment percentiles and the share of futures above today's payment.
- Mixed loans, such as 5 years at 2.20 % and then Euríbor + 0.70.
- Yearly revisions on the revision date. Here the index is constant, so the rate never changes.
- Linked products (payroll, home and life insurance) that lower the rate, and whether they pay for themselves.
- The TAE, which includes fees and linked products.

Check the spread, the revision period and the early repayment terms in your bank's offer sheet (FEIN). The result is an estimate.

An interactive calculator is on the web page: https://apps.schimpf.es/morgage-calc/fixed-or-variable-mortgage-calculator/
