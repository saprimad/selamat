# SELAMAT Steps — Game Design Specification v0.1

Status: working prototype specification based on physical board photographs and project owner's explanation on 12 December 2026. Not yet supervisor-validated. No logos for now. This is a design document only, not permission to publish clinical content or a person's likeness.

## 1. Purpose and layout

A Falls Prevention Board Game for Healthcare Professionals. Adapt the original physical board digitally; preserve 50 numbered tiles arranged in five rows of ten, serpentine path, bottom row 1–10 left-to-right, next 20–11 left-to-right, then 21–30, 40–31, 41–50. START is off-board position 0 (prototype assumption). Finish at 50 (inferred). Use original newly designed icon artwork, not institutional marks. Use the facilitator reference in [characters](../characters/README.md).

## 2. Rules and decision status

Confirmed by project owner: general question correct = +2 tiles; safety question asks how to improve safety and prevent falls, with correct = +2 tiles; wrong general question = fall; fall icons descend to the preceding lower fall icon; professional-role questions identify healthcare professional duties and responsibilities, correct = climb to the next matching icon. Icon designs will be made independently. Exact official mappings are inferred from photo; review before final release.

Prototype defaults (not confirmed): safety wrong uses same fall rule as general question; professional wrong stays; question wrong moves to greatest fall tile strictly less than current position, or START if none; lowest fall tile 8 descends to START; highest professional tile 49 correct reaches 50; finish if movement reaches/passes 50; task tiles display a task with no movement reward/penalty until rules provided; a six-sided die, starting at 0, one roll per turn, one landing event per roll, no automatic re-trigger on bonus/penalty destination; reaching 50 always wins. These defaults must be configurable and visible in demo notes; do not present them as official original rules.

## 3. Tile map

| Tile | Type | Content / effect |
|---:|---|---|
| 1 | question | General knowledge |
| 2 | safety | Footwear |
| 3 | question | General knowledge |
| 4 | question | General knowledge |
| 5 | safety | Stairs |
| 6 | task | Task card; mechanics TBD |
| 7 | question | General knowledge |
| 8 | fall_event | Fall to START (0), provisional |
| 9 | safety | Lighting / lamp |
| 10 | question | General knowledge |
| 11 | question | General knowledge |
| 12 | safety | Entrance mat |
| 13 | professional_role | Correct → 26 |
| 14 | question | General knowledge |
| 15 | task | Task card; mechanics TBD |
| 16 | safety | Grab rail (provisional) |
| 17 | fall_event | Fall to 8 |
| 18 | question | General knowledge |
| 19 | question | General knowledge |
| 20 | safety | Handrail (provisional) |
| 21 | question | General question; obscured by token, provisional |
| 22 | task | Task card; mechanics TBD |
| 23 | safety | Walking stick |
| 24 | question | General knowledge |
| 25 | question | General knowledge |
| 26 | professional_role | Correct → 37 |
| 27 | safety | Chair / seating |
| 28 | question | General knowledge |
| 29 | fall_event | Fall to 17 |
| 30 | task | Task card; mechanics TBD |
| 31 | question | General knowledge |
| 32 | safety | Vision / glasses |
| 33 | question | General knowledge |
| 34 | fall_event | Fall to 29 |
| 35 | question | General knowledge |
| 36 | task | Task card; mechanics TBD |
| 37 | professional_role | Correct → 49 |
| 38 | question | General knowledge |
| 39 | safety | Slatted item; exact icon unclear |
| 40 | question | General knowledge |
| 41 | safety | Electrical cable |
| 42 | question | General knowledge |
| 43 | question | General knowledge |
| 44 | task | Task card; mechanics TBD |
| 45 | fall_event | Fall to 34 |
| 46 | question | General knowledge |
| 47 | safety | Furniture / bed or bench; exact icon unclear |
| 48 | question | General knowledge |
| 49 | professional_role | Correct → 50 (provisional terminal reward) |
| 50 | finish | Finish (inferred from position) |

Counts: 22 general questions (including uncertain 21), 12 safety, 6 task, 5 fall, 4 professional, 1 finish. All 50 unique tiles.

## 4. Engine and movement

Use declarative tile types and explicit destination maps, no hard-coded scattered UI logic. Position is integer 0–50. On roll, animate movement then resolve the landing exactly once. For general or safety correct, move min(position + 2, 50). For general or safety wrong, use configurable fall-on-wrong mapping (prototype: greatest fall index below current position or 0). For fall_event, move using fall map {8:0,17:8,29:17,34:29,45:34}. For professional_role, correct uses {13:26,26:37,37:49,49:50}; wrong stays (prototype). Destination does not trigger a second event except finish. Task interaction ends the turn after acknowledgement in prototype. Disable reroll/duplicate answers while resolving. No automatic extra turn for correct answers unless later specified. Multiplayer, turn order, score and certificates are later scope; prototype may use single-player local game.

## 5. Question banks

Keep question, safety, professional_role and task content separate. Each question record: stable ID, category, locale, prompt, options, correct option, explanation, source/reference, validation status and optional tile/topic. Use provided sample question as draft reference: temazepam versus zolpidem and fall risk in older adults; original card option B states zolpidem can also increase fall and fracture risk. Do not mark clinically verified without reviewer and source check. Adapt suitable Fall Detective questions only with project permission and clinical review for healthcare professional audience; no invented clinical endorsement. Original SELAMAT Steps question/task bank still required. No institutional logos at this stage. English original questions, bilingual support can be designed but translations require review.

## 6. Acceptance tests

- 1–50 each exists once, correct five-row serpentine layout, all destinations in 0–50.
- General 3 correct → 5; safety 5 correct → 7; no extra question on destination.
- General 18 wrong → 17 (prototype), remains at 17 without cascade.
- Fall 45 → 34, 34 → 29, 29 → 17, 17 → 8, 8 → 0 (last provisional).
- Professional 13 correct → 26, 26 → 37, 37 → 49, 49 → 50 (last provisional); wrong stays (prototype).
- Question 48 correct → 50 and ends game; a roll beyond 50 clamps to 50 (prototype).
- Task 22 presents task card, no undefined reward; repeated clicks cannot duplicate movement.
- No logos, no new deployment, no edits to Fall Detective.

## 7. Open decisions

Obscured tile 21, exact safety icon meanings at 16/20/39/47, official wrong-answer fall destination, wrong safety/professional rules, lowest/highest endpoint behaviour, task mechanics, start/finish/overshoot conditions, turn/dice rules, official card bank, and consent to publish character likeness. Keep provisional rules distinguishable from approved rules. Confirm these with project owner/supervisor before final release. No gameplay code in this assignment.
