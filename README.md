# Task 7: The Ethics of Synthetic Representation

*From Building It to Governing It*

## What this repo is

This task has two required parts, built on top of the synthetic audio
artifact and process log produced for Task 6:

- **Phase A**, an ethical analysis reasoning outward from the Task 6
  artifact along four-plus axes (truth, consent, context, scale, and an
  added accountability axis), plus a survey of the mitigation landscape
  (disclosure, provenance, detection, law, platform policy, professional
  norms), grounded in what the Task 6 detection checks actually found.
- **Phase B**, an actual, adoptable governance policy, plus a
  stress-test / limitations section.

## Organizational context chosen: a local TV newsroom

I chose a local newsroom's use of synthetic voice for narration and
translation, rather than a more common choice like a marketing team or
political campaign, for a specific reason: it's the setting where the
tension in Task 6's own findings is sharpest. A newsroom's entire value
proposition is that a viewer can trust what they're told came from a
verified source, and the Task 6 finding that a *true, well-sourced*
script delivered through a *generic, undisclosed* synthetic voice still
produces a real deception (about what kind of thing the listener is
hearing, even if not about what it says) lands hardest in an institution
whose whole job is trustworthy delivery. A marketing team's synthetic
voice failing to disclose is a bad look; a newsroom's is a credibility
problem for the entire institution.

It also let Phase B engage directly with something Task 6 actually
tested: the gap between ElevenLabs' free generic voices (frictionless)
and Instant Voice Cloning of a real, specific voice (paywalled, and, per
the process log, never actually consent-verified at the point of
upload). A newsroom is the one setting in this project where "clone a
real staff member's voice for a legitimate, ongoing purpose" is both
plausible and directly governable by an employer, which is exactly what
Section 4 of the policy is built around.

## Map of this repository

| File | Contents |
|---|---|
| [`PHASE_A_ANALYSIS.md`](PHASE_A_ANALYSIS.md) | Return-to-the-artifact reflection, four-plus axis reasoning, mitigation landscape survey |
| [`PHASE_B_POLICY.md`](PHASE_B_POLICY.md) | The adoptable newsroom policy, including its own limitations/stress-test section |

## Reference to Task 6

This task's Phase A depends directly on the artifact and process log from
Task 6: **[Task_06_Synthetic_Media]([LINK TO YOUR TASK 6 REPO])**, not
re-uploaded here per the task's constraint; see that repo for
`PROCESS_LOG.md`, `EVALUATION.md`, `DETECTION.md`, `SCRIPT.md`, and the
two audio artifacts this analysis reasons from.

## What surprised me

What surprised me most was the detector scores. Hive flagged both audio
files as synthetic with over 99% confidence, including Samantha's
version, the one that actually sounded more natural to my own ear because
of its pacing. I expected the file I found more convincing to at least
score a little lower, or for the detector to hesitate somewhere the way
the text-based LLM check did in `DETECTION.md`. It didn't. Whatever
signal Hive is actually keying on apparently has nothing to do with the
thing a human listener notices (rhythm, pauses), which means "sounds
convincing to me" and "would pass a detector" turned out to be two
completely unrelated questions, not two versions of the same question,
which is what I'd assumed going in.

## Compliance note

No synthetic media of any real, identifiable person was produced for this
task. This task's deliverables are written reasoning and a written
policy only.
