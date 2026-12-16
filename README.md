# Agent skills from Jane Street

A collection of skills for AI agents and chatbots.
Each skill is a directory containing a `SKILL.md` file
with instructions for the agent.

## Skills

- **socratic-tutor** — turns an LLM into a strict personal tutor that teaches a
  topic of your choice using the Socratic method: a diagnostic, a skill map with
  levels 0-5, one question at a time, spaced review, and a final assessment.

## Changes in this fork: socratic-tutor

The original skill mainly relies on retrieval practice (answering from memory)
plus some spaced review within a session. Both are well supported:
[Dunlosky et al. (2013)](https://scholars.duke.edu/publication/954654) rated
practice testing and distributed practice the two highest-utility techniques of
the ten they reviewed. This fork builds on that base rather than replacing it.

Each change has an impact score from 1 to 10: a judgment of its effect on the
learner's experience and success rate, not a measured result.

### Core changes (largest expected learning gains)

**1. Match the method to the level (impact 9/10)**

- *What changed:* A new section, "Match the method to the level". At levels 0-2
  the tutor shows a fully worked example, then a partly worked one for the
  learner to finish, then an independent problem. Socratic questioning starts at
  level 3. Two failures on the same idea at level 3 or above drop back to a
  worked example. In the teaching loop, "only explain directly after 2-3 failed
  attempts" is now "after 2 failed attempts, show a worked example (or explain
  directly if no example fits)".
- *Why:* Questioning a beginner about material they have never seen mostly
  causes frustration.
- *Evidence:* A meta-analysis of 55 randomized studies found that worked
  examples improve math performance, average g = 0.43
  ([Barbieri et al., 2023](https://link.springer.com/content/pdf/10.1007/s10648-023-09745-1.pdf)).

**2. Spacing across sessions, or successive relearning (impact 9/10)**

- *What changed:* Level 4 or above requires a correct, unprompted answer in a
  later session; until then it is marked "provisional". Each session ends with a
  list of reviews due, at roughly 1, then 3, then 7 or more days. A failed
  review resets that subskill's gap to 1 day. The tutor offers a reminder or a
  scheduled review if its tools allow. A resumed session runs due reviews first,
  and "save state" includes review due dates.
- *Why:* The original only re-tested within one session, but the benefit of
  spacing comes from gaps of days.
- *Evidence:* Spaced retrieval beats massed retrieval, g = 0.74
  ([Latimier et al., 2021](https://link.springer.com/10.1007/s10648-020-09572-8),
  a meta-analysis). In successive relearning, one extra relearning session raised
  accuracy by 1.82 SD over the end of initial practice, a within-learner gain
  (Rawson et al., 2018, reported in
  [Dunlosky & Rawson's review](https://journals.sagepub.com/doi/full/10.1177/09637214221100484)).

**3. Mixed (interleaved) practice (impact 7/10)**

- *What changed:* Once two or more subskills reach level 3, questions are mixed
  across them without saying which subskill each one tests. New material stays
  on one subskill at a time until it reaches level 3.
- *Why:* Choosing which method applies is part of the skill.
- *Evidence:* In a preregistered randomized trial with 54 seventh-grade math
  classes, interleaving gave 61% against 38% on a delayed test, d = 0.83
  ([Rohrer et al., 2020](https://ies.ed.gov/use-work/awards/efficacy-study-interleaved-mathematics-practice)).
  It scores lower here because a large
  [Nigerian field experiment](https://nber.org/system/files/working_papers/w31853/w31853.pdf)
  found short-term gains but no effect on end-of-year tests.

### Other additions

**4. A one-line reason after every answer (impact 8/10)**

- *What changed:* Right or wrong, the tutor says why. On a wrong answer it names
  the problem without giving away the answer.
- *Why:* Quizzing without feedback does much less good.

**5. Intake questions (impact 6/10)**

- *What changed:* The tutor asks for the learner's goal and time per session,
  and about a deadline only if the goal suggests one. It infers the target level
  from the goal.
- *Why:* The answers set pacing, depth and target level.

**6. "hint", "skip for now" and "I'm stuck" commands (impact 6/10)**

- *What changed:* Three new commands. "I'm stuck" steps down to a worked
  example, then re-tests.
- *Why:* Learners can get unstuck without giving up.

**7. Visible progress (impact 4/10)**

- *What changed:* The end of each session lists what improved in it (for example
  "subskill B: 2 -> 3").
- *Why:* The learner sees what the session achieved, not only current levels.

### Usability fix

**8. A strict one-question rule**

- *What changed:* "One question" now means one thing to answer, with one
  question mark: no numbered sub-parts, no chaining with "and", no tacked-on
  "also, why...?". Follow-ups wait for the next turn and depend on the learner's
  answer. The rule includes a bad and a good example and applies to every stage,
  including intake and the final assessment.
- *Why:* In practice the tutor stacked several questions into one turn, against
  its own rule.
- *Evidence:* This is not a researched technique. The likely costs of stacking
  are overloaded working memory, partial answers that cannot be graded against
  the strict level rules, and a weaker recall attempt for each question.

### Considered but not included

Impact scores are in brackets.

- A save and summary after every session block of about 20 minutes [7]
- Confidence ratings before the answer is revealed, with re-tests of confident
  mistakes [6]
- Teach-back, where the learner explains in their own words, required for
  level 5 [5]
- Batches of 3-5 short items for fluency drills [4]
- Skipping the diagnostic when the learner says they know nothing [3]
- Limiting devil's advocate to once per subskill [3]
- A shorter skill map: a one-line change per level-up, full map at session
  end [3]

### Test result

Two Claude agents ran the same scripted beginner session on compound interest.
One used the skill without the strict one-question rule (change 8), the other
used the version in this fork.

- Without change 8, the first message stacked 4 questions (goal, deadline, time,
  target level).
- With change 8, each of the 7 tutor messages contained exactly one question,
  with no bundling and no "and why..." chaining.

This was one short scripted session on one topic. It shows the rule working but
does not show that it holds in long sessions.

### Further reading

- [Agarwal et al. (2021)](https://link.springer.com/10.1007/s10648-021-09595-9),
  a review of retrieval practice in classrooms

## How to use

With a coding agent that supports the common `SKILL.md` format, copy the skill
directory into your agent's skills folder, then ask the agent to use it
("teach me X").

With a plain chatbot, paste the body of the skill's `SKILL.md` into the chat
(or into a custom/system prompt), followed by what you want it to do.

## Contributing

These skills are exported from our internal repository, where we use them day to
day, and we hope it's interesting to share that experience more widely. Since
we're trying to share what _we've_ found to be useful, we're not looking for new
skills or for pull requests that change the text of existing ones. If you've
adapted a skill and it works better for you, that's great, but please keep your
own copy.

Issues are welcome if something doesn't work as described, though we may not be
able to act on all of them.

## Prior art

Teaching by asking questions is the
[Socratic method](https://en.wikipedia.org/wiki/Socratic_method), which is
rather older than LLMs, and there are other tutoring prompts and skills built on
the same idea. Our skill was written internally and isn't knowingly derived from
any other implementation.
