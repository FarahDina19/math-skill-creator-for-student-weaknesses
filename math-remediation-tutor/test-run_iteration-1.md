# Test run 1: Grade 8 linear equations (example input from PROMPT.md)

Objective: Solve linear equations with one unknown, including negatives and brackets, and check the answer by substitution. Pass mark 70%.

## Diagnosis
The student handles equations with positive coefficients (Q1) but loses signs once a negative appears: a negative coefficient on x (Q4), a subtraction that gives a negative (Q3), and a bracket with a negative multiplier-term (Q2). The main weakness is working with negatives. Q2 also shows a separate gap in distributing a multiplier over a bracket. The working is consistent, so the errors look like rule gaps, not random slips. Provisional: no substitution check was shown, so that part of the objective is not yet evidenced.

## Question-by-question review
| Q | Student answer | Status | Error type | Evidence |
|---|---|---|---|---|
| 1 | x = 5 | Correct | none | 3x = 15, x = 5 |
| 2 | x = 3.5 | Incorrect | Procedural gap (distribution) | "4x − 2 = 12": the 4 was not multiplied by −2 (correct: 4x − 8 = 12, x = 5) |
| 3 | x = 3 | Final answer correct, working incorrect | Misconception (sign of negative results) plus a sign slip | "−2x = 1 − 7 = 6": 1 − 7 is −6. Then x = 3 follows only because a second sign was dropped. Two errors cancelled. Teacher to decide the mark. |
| 4 | x = −3 | Incorrect | Misconception (treating −x as x when isolating) | "x = 2 − 5 = −3": correct route is −x = 2 − 5 = −3, so x = 3. The student dropped the negative on x. |

Note: the previous version of the example input marked Q3 with ✘. The student's final answer is correct, so the input label was wrong. The test now records it as "final answer correct, working incorrect".

## Weakness profile
| Sub-skill | Status | Supporting questions |
|---|---|---|
| Solving with positive coefficients and constants | Secure | Q1 |
| Operations with negative numbers (subtracting a larger number, negative results) | Weak | Q3 (1 − 7), Q4 (2 − 5 result used as x) |
| Isolating a variable with a negative coefficient (−x, −2x) | Weak | Q3, Q4 |
| Distributing a multiplier across a bracket | Developing | Q2 |
| Substitution check | Not yet evidenced | none |

## Remediation plan (priority order)

### 1. Negatives and negative coefficients (fix first: Q3 and Q4 depend on it)
- **Why the method fails:** the student treats −x as if it were x, and when subtracting a larger number from a smaller one the sign of the result is lost.
- **Worked example (mirrors the error):** 3 − x = 8.
  - Wrong: −x = 8 − 3 = 5, so x = 5 (the student drops the negative sign on x, as in Q4).
  - Right: subtract 3 from both sides: −x = 5 → multiply both sides by −1: x = −5.
  - Point to show: "−x = 5" and "x = 5" are different statements.
- **Hints (student-facing):**
  1. "What number is the −x equal to? Check your subtraction sign."
  2. "If the negative sign is in front of x, what do you need to do to both sides to get x on its own?"
  3. "Start by writing −x = [your number]. Then multiply both sides by −1."
- **Practice (answers in teacher block):**
  1. 7 − x = 4 → x = 3
  2. 10 − 2x = 4 → x = 3
  3. 6 − x = −1 → x = 7
- **Self-check:** "Put your answer back into the original equation. Does the left side equal the right side?"

### 2. Distributing a multiplier over a bracket (Q2)
- **Why the method fails:** the student multiplies only the first term inside the bracket by 4.
- **Worked example (mirrors the error):** 4(x − 2) = 12.
  - Wrong: 4x − 2 = 12.
  - Right: 4(x − 2) = 4x − 8 = 12 → 4x = 20 → x = 5.
  - Point to show: the outside number multiplies every term inside the bracket.
- **Hints (student-facing):**
  1. "Does the 4 multiply only the x, or the whole bracket?"
  2. "Write the bracket out: 4 times x, and 4 times −2. What are the two results?"
  3. "Rewrite the left side as 4x + 4 × (−2) before solving."
- **Practice (answers in teacher block):**
  1. 3(x − 4) = 9 → x = 7
  2. 2(x + 5) = 14 → x = 2
  3. 4(x − 2) = 2x + 4 → x = 6
- **Self-check:** "Expand the bracket first. Does every term inside get multiplied?"

### 3. Substitution check (not yet evidenced)
- **Why it matters:** it catches sign errors without a teacher. The student does not yet use it.
- **Hints (student-facing):**
  1. "Choose any equation line from your working and put your answer in for x."
  2. "Work out both sides separately. Do they match?"
- **Practice:** check each answer from Q1 to Q4 by substitution. The student should find Q1 passes and the others fail, which shows them the check works.

## Path to the learning objective
- **Objective:** solve linear equations with one unknown, including negatives and brackets, and check by substitution.
- **Pass mark used:** 70% (assumed; not given by the teacher).
- **Current score:** 1 of 4 fully correct (Q1). Q3 has the right final answer with wrong working. Even if Q3 is counted as correct, the score is 2 of 4 (50%), below the 70% pass mark.
- **Re-assessment items (2 to 4, covering the objective):**
  1. 2(x + 3) − 4 = 10 → x = 4 (brackets, positive numbers)
  2. 6 − 3x = 0 → x = 2 (negative coefficient)
  3. 8 − x = 15 → x = −7, and check by substitution: 8 − (−7) = 15 ✓
- **What counts as achieved:** 3 of 3 correct on the re-assessment, with working that shows the sign of each step, and a substitution check on item 3. Two sessions are a reasonable starting estimate: session 1 covers sub-skills 1 and 2, session 2 covers sub-skill 3 and the re-assessment.

## Run notes
- Method: the test was run by following SKILL.md directly against the example input, not by a separate agent with a baseline. No assertions were defined, and the viewer was not run.
- Judgement call: Q3 mark. The agent reports the mark as a teacher decision rather than deciding it.
