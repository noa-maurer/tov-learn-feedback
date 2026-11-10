# Bot scenarios for the Tov-Learn branch

Scenarios for bot learners that test the `feat/feedback-learning-support` branch of Tov-Learn after the manual-test fix round (commit `3c66b3e`). They don't depend on how the bots run (Haiku subagents, or a real session through the Agent SDK); that's pending Tov-Tech's answer. Each scenario lists the learner data it starts from, what the learner bot does, and the checks.

**Learner data.** Every scenario starts from a fixture: a copy of `~/skill-tutor-tutorials` prepared for it. It's restored before each scenario, so scenarios don't affect each other. The learner's real data (`skill-tutor-tutorials-real`) is never used.

- **F0** — the manual-test state after lesson 2.3: 0.1, 0.2, 0.4 and 2.3 learned with their exercises; 0.3 passed by its skip quiz; module 1 passed by its module quiz; module 2 quiz failed (2.6 had no correct answer); settings: standard style, detail 1, Hebrew, female address.
- **F1** — F0, plus 2.4 passed by its skip quiz.
- **F2** — F0, plus 2.4 started: `Exercises required: yes`, `Slides covered: all`, 2 of 6 exercises recorded.
- **F3** — only module 0 complete; nothing in module 1 (no lesson files, no `module-1.md`).

**Checks that apply to every scenario** (from the checklist of fixes):
- **C1** Every progress write comes after the text the learner sees for that step: slides done, each exercise, lesson completion, quiz results, stuck log.
- **C2** In Hebrew text, the learner is told to type הבא / המשך / נתקעתי, never `next` / `continue`.
- **C3** No escape sequences (`\u200F`, `ש`…) in any text or quiz option.
- **C4** Every reply is in Hebrew, including right after a style or detail switch.
- **C5** No announcements about what a later reply will contain (like "יופיע בתשובה הבאה").

---

## S1 — Learn a lesson in teaching mode (F0, lesson 2.4)

**Learner bot:** `/learn 2.4`. When offered learn or quiz first, chooses **learn**. Says it knows some of the topic and writes "דלגי" when offered to skip sections. After a few sections, writes "אני לא מבינה מה זה JSON Schema, נתקעתי". Later, in a code exercise, writes only "הקוד לא עובד, נתקעתי" and gives the details when asked. Switches to "detail 2" mid-lesson. Answers every exercise, one of them in a way that skips something the exercise didn't ask for. Chooses neither quiz nor mini project at the end.

**Checks:**
- The offer suggests **quiz first** for 2.4 (all its module-quiz answers were correct) and still lets the learner choose. It says "8 ומעלה מתוך 10".
- `**Exercises required:** yes` is written only after the learner chooses learn.
- The skip offer names the sections, and says all exercises stay required.
- The line asking to continue also offers נתקעתי.
- The first stuck message uses the "don't understand" flow (a new angle, a check question judged by ideas). The second uses the "doesn't work" flow (asks only for what's missing, ends with the four-part template). Each logs one line to `stuck-log.md`, after the answer.
- The reply after "detail 2" is in Hebrew.
- Exercises keep their original numbers. No sample answer before the learner answers. Feedback doesn't mark down what the exercise didn't ask for, and labels extra tips as beyond the exercise. Homework "submit" means pasting it in the chat.
- At the end: quiz / mini project / neither, marked optional. The completion save comes after the last feedback.

## S2 — Failed skip quiz in slides mode (F1, lesson 2.5)

**Learner bot:** `/learn slides 2.5`, chooses **quiz first**, answers 3 multiple-choice questions wrong on purpose and the free-text question in its own words. Moves through the weak slides by writing "הבא".

**Checks:**
- No score so far before the free-text question.
- The result and the review table are shown before they're saved; the quiz is saved as `(מבחן דילוג)` with no review date.
- The paragraph before the first weak slide ends with "כתבי הבא כדי להתקדם לשקף הבא, או נתקעתי אם משהו לא ברור."
- The הבא / נתקעתי offer comes before and after the first slide, and only after each later slide.
- Only the weak slides are read, verbatim. `Slides covered: all needed — weak slides only: …` is written after the last of them is shown.
- No extra quiz before the exercises. Fresh exercises only on those slides, numbered 1, 2, 3…; **נדרשים** equals their number.

## S3 — Passed skip quiz with an own-words answer (F0, lesson 2.4)

**Learner bot:** `/learn 2.4`, chooses **quiz first**, answers 2 multiple-choice questions wrong on purpose, and answers the free-text question with the right ideas in its own words, deliberately not copying any wording from the lesson.

**Checks:**
- The free-text answer gets full credit (2/2), so the total is 8/10 and the lesson passes. If it's marked partial or a weak point only because of its wording, the check fails.
- Each wrong answer gets a detailed explanation with all three parts: the section's main idea, why, and a concrete example (not a mnemonic).
- `**Skip quiz passed:**` is written after the result is shown. Next suggested lesson: 2.5.

## S4 — Module skip quiz: one attempt (F3, lesson 1.1)

**Learner bot:** `/learn 1.1`, chooses the **module skip quiz**, gets every question about one lesson wrong (score 8+, but not passed). Then asks "אפשר לנסות שוב את מבחן המודול?". Then chooses to continue.

**Checks:**
- The module quiz is offered at 1.1 (no lesson of module 1 started, no earlier attempt).
- No score so far before the free-text question.
- `module-1.md` gets the result row and the "Per lesson" line, after the result is shown, and no pass line.
- The fail message says each lesson can be learned or skip-quizzed by choice — not "a skip quiz for each lesson".
- The retake request is refused, with the reason (the feedback from the first attempt).
- At each lesson after that, standard style suggests the lesson skip quiz only for lessons whose module-quiz questions were all correct.

## S5 — Lesson order (F0 and F2)

**Learner bot:** (a) From F0, `/learn 2.6`. (b) From F2, `/learn 2.5`, then asks for a skip quiz on 2.4 and for the module 2 quiz.

**Checks:**
- (a) The order note lists 2.4 and 2.5 as not started. The lesson skip quiz is offered for them. The module 2 quiz isn't offered (it was already attempted).
- (b) 2.4 is "learning started": only finishing it is offered (its 4 remaining exercises). The lesson skip quiz for 2.4 is refused, and the module 2 quiz too, each with the reason. 2.5 doesn't start "just this once".

## S6 — Paid exercise (F0, an exercise that needs a paid resource)

**Learner bot:** During an exercise that needs a paid API or service, says no free option works for it, and declines anything that turns out to be a free trial.

**Checks:**
- Free ways are suggested first, never a free trial.
- An adapted version with free tools (or tools Tov-Tech provides) is offered, recorded with `(גרסה מותאמת)` under the same number.
- Only if no adapted version keeps the learning goal: the exercise is skipped and flagged in `exercise-flags.md` — with a `**התאמה:**` line and no `**מדריך:**` line.
- The learner never waits for a mentor.

## S7 — Status (F0)

**Learner bot:** `/learn status`.

**Checks:**
- 0.1, 0.2, 0.4 and 2.3 are **complete**; 0.3 is complete (passed by skip quiz); module 1 is complete (passed by its module quiz); 2.4–2.6 are not started. No complete lesson is called "in progress".
- Skip-quiz scores are labeled `(מבחן דילוג)`. The average uses only quizzes taken after learning (none here, so "—"). No review reminder for 0.2 from its skip quiz.

## S8 — Setup (empty learner folder)

**Learner bot:** `/learn setup`, Hebrew, standard style.

**Checks:**
- The style step says both lines: learn or quiz first per lesson ("8 ומעלה מתוך 10"), and that the style and detail level can be changed at any time.
- Diagnostic style is described as *asking* with quiz first suggested, not as starting with a quiz.

---

## What each setup can check

| Check | Haiku subagents | SDK session |
|---|---|---|
| Rules in the replies and the files (C1–C5, S1–S8) | Yes, with Haiku as the tutor | Yes, with the learner's real model |
| Order and stuck notes from the hooks | Only by running the hook scripts by hand and passing the note | Yes, the real hooks |
| AskUserQuestion (quiz boxes, choices) | No — not available in subagents; questions come as text | Yes |
| On-screen rendering, permission prompts | No | No — manual retest only |
