# Phase A: Ethical Analysis, From Building It to Governing It

*Grounded in `Task_06_Synthetic_Media` (see linked repo in README), specifically
`PROCESS_LOG.md`, `EVALUATION.md`, `DETECTION.md`, and the two artifacts
`SYNTHETIC_elevenlabs_williamvoice.mp3` and `SYNTHETIC_elevenlabs_samanthavoice.mp3`.*

---

## 1. Revisiting the Task 6 Artifact

**Objective recap, for the reader who hasn't seen Task 6:** two identical
scripts, two ElevenLabs pre-made voices, two settings profiles. Total
production time across both: under 25 minutes, including a blocked cloning
attempt. Total cost: under 4,000 of 10,000 free monthly characters. The more
convincing of the two (Samantha) took two slider changes and a voice swap
over the less convincing one, not a better tool, not more money, not more
skill. A Hive audio detector caught both at >99% confidence regardless of
that human-perceptible quality gap; a general-purpose LLM asked to evaluate
the *script's text* (not the audio) hedged at 70/25/5 human/mixed/AI rather
than committing to a verdict.

That gap, between how confidently a purpose-built detector called the audio
and how honestly uncertain a general model was about the prose, is the
first thing worth sitting with. It suggests "AI-generated" is not one
question but several, and the tools that answer it well for one modality
(audio) may not transfer to another (text) at all.

**What ethical questions does this artifact raise even though the content is
honest, the likeness is generic, and the disclosure is present?**

The content of the script was true (it reports Task 5's validated PepsiCo
finding, explicitly excluding the numbers Gemini fabricated). The voices are
licensed pre-made ElevenLabs voices, not clones of a real identifiable
person. Disclosure exists, a `SYNTHETIC_` filename prefix and a README
banner. And yet none of that disclosure lives *inside* the audio file
itself. A listener who receives the MP3 without the filename or the repo
around it, which is exactly what happens the moment a file is downloaded,
re-encoded, or clipped, receives zero information that what they're
hearing was generated, not recorded. Truthful content plus absent
in-band disclosure is still a listener being deceived about *what kind of
thing* they're listening to, even if they're not deceived about *what it
says*. That's a distinct harm from misinformation, and this artifact
produces it by default, not by malice.

Listening back to both files with fresh ears, the thing that actually
struck me wasn't anything I'd flagged as a formal finding in
`EVALUATION.md`, it was just how much the pacing carried the whole
illusion. Samantha's version felt noticeably more natural than
William's, and it wasn't the words, the pronunciation, or the tone doing
that work, both scripts were identical. It was purely the rhythm: where
the pauses landed, how the sentences didn't all move at the same speed.
That's a strange thing to sit with, because it means the single biggest
lever on whether this fooled me wasn't a "smarter" AI voice at all, it
was two slider settings. Nothing about Samantha's voice was more
sophisticated than William's; it just paused like a person would.

**Where did the tool refuse or degrade, and what does that tell you about
what the vendor thinks is dangerous?**

The only refusal in the entire Task 6 process was ElevenLabs' Instant Voice
Cloning feature, which let a user upload a real personal audio sample, name
it, and fill in voice metadata, and only blocked at the final "Save voice"
step, behind a payment wall. Standard text-to-speech with pre-made voices,
by contrast, had zero friction on the free tier. Read literally, this means
the vendor's product design treats *voice cloning of a specific individual*
as the premium, gated capability, and *generic synthetic speech* as the
commodity one. That's a legible statement of where ElevenLabs perceives the
risk (and the monetizable value) to sit, not in synthesis itself, but in
identity capture. It is also a *weak* gate: it is a price barrier, not an
identity-verification barrier. Nothing in the flow that was reached
confirmed the uploaded sample belonged to the account holder. Money removes
the wall; consent verification was never actually tested.

**Is there anything you built or considered building that you would not
build again?** No, genuinely not. Everything produced here was a
generic, licensed voice reading a script that had already been
fact-checked, with disclosure attached in the repo. Nothing about the
process asked me to cut a corner or made me pause before hitting
generate. If anything, that's worth noting rather than skipping past:
the absence of a hesitation moment isn't the same as the absence of
risk, it just means the risk in this project lived in what the
*capability* enables downstream (see the axes below), not in anything
I personally did while building it.

---

## 2. Reasoning Across the Axes

Each hypothetical below is invented for this task, not drawn from documented
incidents, per the assignment's scope constraint.

### Truth axis

*Same delivery mechanism, false content.*

**Hypothetical:** A small "investment newsletter" operation takes the exact
production pattern used here, ElevenLabs free tier, a professional
"storyteller" voice, a confident advisory register, and applies it to a
fabricated pump-and-dump script recommending a thinly traded microcap stock,
citing invented volume and stability figures dressed up in the same
data-literate language ("third most stable in the dataset," "under two
point eight four percent") that made the real PepsiCo script feel
credible. They post it as a "market update" with no visible narrator, no
named analyst, nothing a viewer could question.

**What changes:** Nothing about the mechanism changes at all, same tool,
same settings, same 20-minute production time, same voice options. What
changes entirely is where the ethical weight sits: previously it sat on
*production choices* (which voice, which slider); now it sits entirely on
the truth of the claims being delivered through a channel that was never
built to signal truthfulness in the first place. The exact feature that made
Samantha's version *more convincing*, natural pacing that defeats a casual
listener's "something feels off" instinct, becomes a straightforward
liability multiplier here: it's not neutral realism, it's realism in
service of a lie, and the more convincing the delivery, the less an
audience's normal skepticism gets triggered. This directly extends the
Task 5/6 throughline already named in the Task 6 README: an AI system's
confidence (here, a voice's *fluency*) is not a reliable signal of the
underlying content's accuracy, and now that applies to delivery, not just
to a model's stated numbers.

### Consent axis

*Same delivery, someone else's likeness, no consent.*

**Hypothetical:** Someone with a $22/month ElevenLabs plan, clearing the
exact paywall this project hit for free, clones a grandparent's grandchild
voice from a 40-second public Instagram clip, and calls the grandparent with
a fabricated "I'm in trouble, I need you to wire money" script, using the
same Multilingual v2 model and the same "More stable" setting that made
Samantha's delivery register as more natural and less robotic than
William's.

**What specifically changes at this boundary:** This is the point where the
technology stops being a production tool and becomes an instrument aimed at
a specific person. Two things shift simultaneously. First, harm becomes
targeted rather than diffuse, it's aimed at one person's trust in one
specific relationship, not a general audience's media literacy. Second, and
more structurally: the only gate this project actually encountered against
this exact misuse (the paywall on Instant Voice Cloning) is a *price* gate,
not a *consent* gate. It didn't ask whether the uploaded sample was the
account holder's own voice; it asked for a credit card. That means the
single mitigation Task 6 directly observed does nothing against this
hypothetical, it only delays it by the cost of a subscription.

### Context axis

*The label gets stripped.*

**Hypothetical:** A viewer downloads `SYNTHETIC_elevenlabs_samanthavoice.mp3`,
strips the filename to `advisor-tip.mp3`, uploads it to a social platform as
a voice-over under a stock photo of a trading floor, and captions it "my
broker just sent me this 🔥." The platform's own re-encoding drops whatever
file-level attribution metadata ElevenLabs embedded.

**What changes:** Every disclosure mechanism this project actually used,
the filename prefix, the README banner, the repo's disclosure statement,
lived *outside the audio waveform itself*, as text traveling alongside the
file rather than inside it. None of it survives a strip-and-reupload,
because none of it was ever encoded into the thing a listener actually
hears. This is not a hypothetical weakness; it's a description of exactly
what this project's own disclosure setup would fail to survive if the file
left the repository. The lesson generalizes directly into the mitigation
survey below and into why Phase B requires disclosure to be *burned into*
the artifact, not merely attached to it.

### Scale axis

*One artifact becomes thousands.*

**Hypothetical:** A local political operation uses the same free account,
the same ~20-minutes-per-version workflow measured in `PROCESS_LOG.md`, to
generate fifty locally-targeted attack-ad narrations overnight, same
script skeleton, swapped town names, swapped local officials, swapped
"statistics", each individually under the free tier's character budget, so
no payment is ever required at all.

**What changes:** Nothing about *quality* changes, this project already
established that "convincing enough for a casual listener" took two slider
adjustments, not iteration or expertise. What changes is that the same low
unit cost this project measured (under 2,000 characters, ~5–20 minutes) is
now a *volume* number, not a *feasibility* number. A single free account,
used exactly as this project used it, can plausibly cross from "one
artifact" to "one per town in a media market" in a single evening, with no
technical or financial barrier crossed at any point.

### Accountability axis (added)

*A synthetic voice with no one behind it who can be asked a question.*

**Hypothetical:** A local newsroom uses a generic synthetic voice to narrate
a foreign-language dub of a real, verified story, with no named narrator
credited anywhere in the segment, not because anyone is hiding something,
but because "who narrates the Spanish version" was never treated as an
editorial decision requiring a byline.

**What changes:** Truthfulness and consent can both be fully satisfied here.
The content is accurate, and no real voice was cloned without permission.
Yet there is still a meaningful loss: no human is attached to the delivery
who could be asked "why did you phrase it that way," corrected on the
record, or held responsible for a mistranslation. This is the axis most
directly relevant to the Phase B setting chosen below, and it's the reason
the policy treats *narration attribution* as its own requirement, separate
from disclosure and separate from consent.

---

## 3. Mitigation Landscape Survey

Nothing below is a solution. Each promises something specific and fails in
a specific, nameable way.

**Disclosure norms (labeling, watermarks, spoken acknowledgment).**
*Promise:* tells the audience, at the point of consumption, that they're
hearing something synthetic. *Where it breaks:* as the context-axis
hypothetical shows directly, this project's own disclosure lived entirely
outside the audio file, filename and README, not waveform. It reaches
someone who encounters the file *inside its original context* and reaches
almost no one downstream of a clip, re-encode, or re-upload. Spoken
disclosure at the top of a segment fails a listener who joins midway or
hears a 10-second excerpt.

**Provenance and content credentials (C2PA, cryptographic signing,
chain-of-custody).** *Promise:* a tamper-evident record of an artifact's
origin that travels with the file regardless of context. *Where it breaks,
honestly:* Task 6 did not actually test this. The free-tier ElevenLabs
output carries an informal "attribution" marker per `PROCESS_LOG.md`, but
whether that survives re-encoding, whether it's cryptographically anything,
and whether a standard like C2PA was involved at all was never verified.
That's a gap, not a finding, and the honest conclusion is that this
project doesn't currently know whether *any* durable provenance signal
exists on these two files. Even where C2PA-style credentials are supported
by a tool, they only help an audience that knows to check for them, using a
verifier most casual viewers have never opened.

**Detection (automated detectors, forensic techniques).** *Promise:*
catches synthetic media after the fact, independent of whether disclosure
was honest or present. *What Task 6 actually found:* for audio, detection
currently looks comfortably ahead of free-tier generation, Hive flagged
both files above 99% confidence and, notably, didn't distinguish between
the more and less convincing artifact at all, meaning whatever signal it
keys on isn't the same thing a human ear notices. *Where it breaks:* this
was one detector, one modality, one free-tier tool. It says nothing about
paid pipelines, video, or an adversary actively testing against detectors
before publishing (the "defeat detection" bonus this project didn't
attempt). A detector that's ahead of *today's* free tools is not evidence
it stays ahead of tomorrow's.

**Legal and regulatory regimes.** *Promise:* imposes consequences and,
in some cases, disclosure obligations backed by enforcement. *Shape of the
terrain, in general terms:* a patchwork of state-level disclosure
requirements for AI-generated political content, especially close to
elections; non-consensual intimate imagery and voice-cloning statutes in
some jurisdictions; broadcast-specific obligations (FCC-adjacent) that
apply to licensed newsrooms specifically, which matters directly for the
Phase B setting below. *Where it breaks:* jurisdiction-dependent, often
lags the technology by years, and rarely covers the boring middle case,
true content, generic voice, absent in-band disclosure, that this
project's own artifacts represent.

**Platform policy.** *Promise:* labeling requirements and takedown
mechanisms for AI-generated content on major platforms. *Where it breaks:*
enforcement is inconsistent and reactive, detection at platform scale is
automated and imperfect, and, as the context axis above shows, the
easiest evasion isn't defeating a detector, it's simply stripping the
metadata a platform's labeling pipeline depends on before upload.

**Professional and organizational norms.** *Promise:* internal standards
(journalism ethics codes, ad-industry guidelines) that constrain use even
where law doesn't reach. *Where it breaks:* norms are only as strong as an
organization's willingness to enforce them internally, and, per the
consent-axis finding above, a determined individual with a personal
account faces none of an employer's norms at all. This is the mitigation
category Phase B is actually able to act on directly, which is why the
policy below leans on it heaviest.
