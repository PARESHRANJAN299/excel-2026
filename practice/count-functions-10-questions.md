# Excel Count Functions — 10 Practice Questions

**Topic:** COUNT, COUNTA, COUNTBLANK, COUNTIF (+ COUNTIFS)
**Date practised:** 2026-12-17

## Sample data

Put this table in your sheet (headers in row 1, data rows 2–6). **Leave Jennifer's score and James's status blank** — the blanks are the point!

| Row | A: Name | B: Score | C: Status |
|---|---------|----------|-----------|
| 2 | Richard | 93 | Present |
| 3 | Jennifer| *(blank)* | Present |
| 4 | James   | 58 | *(blank)* |
| 5 | Lisa    | 79 | Absent |
| 6 | Sharon  | 41 | Present |

> Quick reminder — **COUNT** = numbers only · **COUNTA** = anything not empty · **COUNTBLANK** = empty cells · **COUNTIF** = cells meeting one condition. Conditions in quotes: `">=50"`, `"Present"`, `"<40"`.

Solve each **step by step** — write your formula, then check the answer key at the bottom (after you try!).

---

## Basic — COUNT / COUNTA / COUNTBLANK

1. How many students have a **numeric score**? (COUNT on B2:B6)
2. How many **names** are filled in? (COUNTA on A2:A6)
3. How many scores are **missing**? (COUNTBLANK on B2:B6)
4. How many **Status** cells are filled in? (COUNTA on C2:C6)
5. How many **Status** cells are blank? (COUNTBLANK on C2:C6)

## Intermediate — COUNTIF

6. How many students **passed** (Score ≥ 50)? (COUNTIF)
7. How many students were **Present**? (COUNTIF on Status)
8. How many students scored **below 50**? (COUNTIF)
9. How many students scored **≥ 60**? (COUNTIF)

## Advanced — COUNTIFS (two conditions)

10. How many students scored **≥ 50 AND were Present**? (COUNTIFS on Score and Status)

---

## Answer key — try first! 🙈

1. `=COUNT(B2:B6)` → **4**  (93, 58, 79, 41 — Jennifer's blank is ignored)
2. `=COUNTA(A2:A6)` → **5**  (all names filled)
3. `=COUNTBLANK(B2:B6)` → **1**  (Jennifer's missing score)
4. `=COUNTA(C2:C6)` → **4**  (James's status is blank)
5. `=COUNTBLANK(C2:C6)` → **1**  (James)
6. `=COUNTIF(B2:B6,">=50")` → **3**  (93, 58, 79 — 41 is below 50)
7. `=COUNTIF(C2:C6,"Present")` → **3**  (Richard, Jennifer, Sharon)
8. `=COUNTIF(B2:B6,"<50")` → **1**  (41)
9. `=COUNTIF(B2:B6,">=60")` → **2**  (93, 79)
10. `=COUNTIFS(B2:B6,">=50",C2:C6,"Present")` → **1**  — check each row (both conditions must be true):
    - Richard: 93 ≥ 50 ✓ and Present ✓ → **counts**
    - Jennifer: score blank ✗
    - James: 58 ≥ 50 ✓ but status blank ✗
    - Lisa: 79 ≥ 50 ✓ but Absent ✗
    - Sharon: 41 ≥ 50 ✗
    Only Richard passes both → **1**. (This is the whole point of COUNTIFS: *every* condition must be true.)

### Key points
- **COUNT** ignores text and blanks; **COUNTA** counts anything that's filled; **COUNTBLANK** counts the gaps.
- **COUNTIF** = one condition; **COUNTIFS** = several conditions (all must be true).
- Conditions go in quotes: `">=50"`, `"Present"`.
- Blanks matter — COUNT vs COUNTA give different answers exactly because of them.
