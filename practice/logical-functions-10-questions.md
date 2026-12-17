# Excel Logical Functions — 10 Practice Questions

**Topic:** Logical functions & conditions (IF, AND, OR, comparison operators)
**Date practised:** 2026-12-17

## Sample data

Put this table in your sheet (headers in row 1, data from row 2):

| Row | A: Name | B: Score | C: Attendance % | D: Country | E: Status |
|---|---------|----------|------------------|------------|-----------|
| 2 | Richard | 93 | 95 | IN | active |
| 3 | Jennifer| 60 | 70 | US | active |
| 4 | James   | 58 | 80 | IN | fail |
| 5 | Lisa    | 79 | 45 | UK | active |
| 6 | Sharon  | 41 | 60 | IN | fail |

> Reminder — comparison operators: `=` equal, `>` greater, `<` less, `>=` greater-or-equal, `<=` less-or-equal, `<>` not equal. Text in a condition goes in quotes, e.g. `="IN"`.

Work through them **step by step** — write your formula for each, then check against the answer key at the bottom (only after you try!).

---

## Basic — IF

1. In C/F column for Richard (row 2): if **Score ≥ 50** show `PASS`, else show `FAIL`.
2. Show `Distinction` if **Score ≥ 90**, otherwise `No`.
3. Return `TRUE`/`FALSE` for: is the Score **not equal to** 100? (use `<>`)

## Intermediate — AND / OR

4. A student passes only if **Score ≥ 50 AND Attendance ≥ 75**. Write one formula that returns `TRUE`/`FALSE`.
5. Flag `Review` if **Score < 50 OR Attendance < 50**, otherwise `OK`.
6. Return `Eligible` if **Country = "IN" AND Status = "active"**, otherwise `No`.

## Advanced — combine IF with AND / OR, and nested IF

7. Put the AND test from Q4 inside an IF so it shows `Promoted` or `Held back`.
   (Hint: `=IF(AND(...), "Promoted", "Held back")`)
8. Grade bands with **nested IF**: `≥90 → "A"`, `≥75 → "B"`, `≥50 → "C"`, else `"F"`.
9. Same grades as Q8 but using the **IFS** function (cleaner than nested IF).
10. `Scholarship` if **Score ≥ 85 AND Country = "IN"**; `Waitlist` if **Score ≥ 85 (any country)**; otherwise `None`.
    (Hint: nest an IF with an AND inside another IF.)

---

## Answer key — try first! 🙈

Assuming the row you're writing for (replace `2` with the actual row):

1. `=IF(B2>=50,"PASS","FAIL")` → PASS
2. `=IF(B2>=90,"Distinction","No")` → Distinction (row 2)
3. `=B2<>100` → TRUE
4. `=AND(B2>=50,C2>=75)` → TRUE (row 2)
5. `=IF(OR(B2<50,C2<50),"Review","OK")` → OK (row 2); Lisa (row 5) → Review (attendance 45)
6. `=AND(D2="IN",E2="active")` → TRUE (row 2)
7. `=IF(AND(B2>=50,C2>=75),"Promoted","Held back")` → Promoted (row 2)
8. `=IF(B2>=90,"A",IF(B2>=75,"B",IF(B2>=50,"C","F")))` → A (row 2)
9. `=IFS(B2>=90,"A",B2>=75,"B",B2>=50,"C",TRUE,"F")` → A (row 2). The final `TRUE` is the "else".
10. `=IF(AND(B2>=85,D2="IN"),"Scholarship",IF(B2>=85,"Waitlist","None"))` → Scholarship (row 2, score 93 & IN)

### Key points
- **IF** = `=IF(condition, value_if_true, value_if_false)` — one decision.
- **AND(…)** → TRUE only if **all** conditions are true. **OR(…)** → TRUE if **any** is true.
- Put AND/OR **inside** IF to return words instead of TRUE/FALSE.
- **Nested IF** checks bands top-down; order matters (check highest first).
- **IFS** is a cleaner replacement for long nested IFs; end with `TRUE, "default"`.
- Text conditions need quotes: `D2="IN"`, not `D2=IN`.
