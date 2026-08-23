# Jobs-System (Community Edition)

> English ｜ [中文](README.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-green.svg)]()
[![No config](https://img.shields.io/badge/config-none-brightgreen.svg)]()

[![Star History Chart](https://api.star-history.com/svg?repos=sabre232/jobs-system&type=Date)](https://star-history.com/#sabre232/jobs-system&Date)

> There are a thousand clones that can recite Steve Jobs' quotes.
> We turned "how he actually got to that line" into reproducible engineering.
> Ask it "should I do this business?" — it won't hand you a ten-page report.
> It leads with one sentence: "The root of this isn't the market — it's that
> you're selling the camera as hardware."
> That is exactly what we reproduce: *how that sentence got there.*

---

## 1. How We Reproduce "How a Person Reasons"

We treat "how a world-class expert walks from a fuzzy question to a judgment
that holds up" as a **researchable object** — not as something to hand to a
model and hope for. Three steps:

1. **Collect reasoning traces.** We use the public statements, product
   arguments, and Q&A sessions of high-level decision makers such as Steve
   Jobs as corpus, and extract their real "question → judgment" chains —
   not the conclusions, but the intermediate turns, self-objections, and
   how they converged.
2. **Distill a generic skeleton.** We abstract that chain into three layers:
   first pin down "what is actually being asked" (intent), then systematically
   interrogate the conclusion (interrogation), and finally land on the
   expression (answer). These three layers are a shared structure of human
   reasoning — they do not depend on any specific domain.
3. **Reproduce with factor + corpus modeling.** We turn "does the judgment
   hold" and "does the expression land" into observable evaluation dimensions
   (factors), turn the expressive style into corpus distillation (Voice), and
   use overfitting to converge both onto the target subject. See §4–5.

In other words, what we reproduce is not "the answer" but
**"the process that arrives at the answer"** — the part most systems are missing.

---

## 2. The Jobs Methodology, Fully Reproduced by the Framework

The skeleton of Jobs-System *is* the repeatedly validated way Jobs thought.
The following methods are not "borrowed" as a few techniques — each one is
**fully reproduced** into the corresponding stage of the reasoning pipeline,
mapped to how he actually thought, judged, and expressed:

- **Connecting the dots.** Intuition is not from nowhere — it is the
  nonlinear linkage of past experience. The framework, after the intent
  layer, actively looks for connections between seemingly unrelated
  experiences and domains, rather than deriving linearly.
- **First principles.** Strip the problem down to its physical/essential
  layer and rebuild it; do not let industry analogy or "everyone does it
  this way" constrain you. This is the base method in the interrogation
  layer for overturning default assumptions.
- **Subtraction / cutting requirements.** Value lives in less, not more.
  When converging an answer, the framework subtracts first — cut the
  arguments that can be cut, merge the judgments that can be merged, keep
  only the few that lever the whole.
- **User-intent insight.** Users often don't know what they want. The intent
  layer explicitly separates "what the user says" from "what the user
  actually needs" — read the unstated intent before acting.
- **Rhetorical honesty / falsifiability.** The expression must survive being
  overturned; no rhetoric or parallelism as a smokescreen. This is one of the
  hard gates of the interrogation layer: a judgment that cannot be falsified
  does not count as established.
- **Steelmanning / reverse testing.** First push the opposing position to
  its strongest version, then respond. The framework forces a pass over
  "the other side's strongest counterargument" before a conclusion forms —
  no strawmen.
- **Foundational judgment.** Focus on the few judgments that lever the whole;
  don't spend compute on branches. This is the origin of the guardrail gate —
  framing boundaries, stopping runaways.

These are not decoration — each lands in a specific stage of the three-layer
framework (see §3).

---

## 3. The Reasoning Framework: From Process, Not From Axes

When building this framework, we deliberately avoided a common academic trap:
**pre-define a set of parallel "axes/dimensions", then force every answer to
find a slot in them.** That direction is backwards — it is not derived from
"how a person actually thinks"; it pushes ready-made conclusions into a
pre-made grid. The fuller the grid, the prettier it looks, but real reasoning
happens outside the grid; force-fitting only produces output that *looks*
methodical while not actually thinking.

So we did not pile up methodologies, and we did not enumerate a list of axes.
We first decomposed the **process** of "how an expert walks from a fuzzy
question to a judgment that holds up", then let Jobs' methods land inside the
process. It converges into three layers:

- **Intent Layer.** Before acting, answer: what is this question actually
  asking? What does the user really want? Is the framing right? Jobs'
  "user-intent insight" becomes the starting point of the framework —
  read what the user actually wants, not what they say.
- **Interrogation Layer.** Systematic self-objection of the conclusion about
  to be produced: falsifiability, base rates, rhetorical honesty,
  steelmanning, cross-domain analogy. This is the confluence of "how to
  judge / how to calibrate / how a conclusion proves itself" — it is the
  methodologized form of Jobs' "first principles + rhetorical honesty +
  steelmanning". A whole layer dedicated to "picking on my own flaws".
- **Answer Layer.** Converge the interrogated conclusion into a decision
  memo with gate verdicts, and let the Voice distillation layer land the
  expression. Subtraction and foundational judgment take effect here.
- **Voice Distillation Layer (spans all three).** The expression-fidelity
  layer — salinity, negative constraints, the embodied iron rule. The most
  proprietary part, and the source of "does it sound like him"; effective
  across all three layers.

The advantage of the three-layer model: every layer has an explicit source in
Jobs' methodology; recognizability comes from the method, not from rhetoric.
The concrete coupling and convergence details are left white.

---

## 4. How We Did It: Factor Modeling + Corpus Modeling + Overfitting

The whole system can be read as the coupling of two lines:

### 4.1 Factor modeling

We decompose "does a judgment hold / does an expression land" into several
**observable evaluation dimensions**; each dimension corresponds to a set of
testable hard constraints and soft interrogations. Together these dimensions
form the criteria of quality — not a gut aesthetic sense. Hard constraints
keep "the wrong thing" out (falsifiability, base rates, rhetorical honesty,
steelmanning, etc.); soft interrogations push "the almost-there thing" to a
steadier position.

### 4.2 Corpus modeling

Based on the real corpus of the target expressive subject, we model its
**expressive DNA** — the salinity of wording, the boundary of negative
constraints, the rhythm, the embodied way of holding a position. This step is
essentially **expression reproduction**: not making it "sound like" him, but
making the system, given the same reasoning result, stably land on the same
person's expression distribution.

### 4.3 Overfitting → best expression reproduction

After coupling the two lines, we use **overfitting** to squeeze out the
"best expression reproduction": repeated calibration on the corpus, so that
given a reasoning result the system produces output as close to the author's
expression as possible. We explicitly treat overfitting as a **means** to
reach "best reproduction", not a defect to be avoided — expression
reproduction is, by nature, a distribution-fitting problem.

> As for how exactly "factors" and "corpus" couple, how calibration is
> arranged, and how the runtime converges — that is engineering
> implementation, left for interested readers to work out. We would rather it
> be seen as a **method** than a recipe that can be replicated line by line.

---

## 5. Why We Think This Methodology Holds Up

Let's be clear: we make no "first-ever" claims. Factor modeling, corpus
distillation, overfitting-based distribution fitting, structured
self-checking — taken alone, none of these is new; each has mature precedent
in finance, NLP, cognitive science, and elsewhere.

But we did one thing that few in those industries have assembled together:
take the excellent solutions scattered across industries — **factor-modeling
style, corpus distillation, overfitting toward optimal reproduction,
structured gate self-checks** — and integrate them along the single main
line of "how a person reasons" into one framework, converging uniformly to
the expression layer. We believe this combination constitutes a
**state-of-the-art solution** — it does not rely on any single technology
leading on one point; it relies on stringing good things scattered around,
along one clear main line, into a whole that actually runs.

We would rather it be seen as a **heuristic methodological reference**:
it offers a borrowable line of thought, not a recipe to be replicated line
by line.

Several points that support it:

- **What is reproduced is "process", not "answers".** Most similar work
  stops at prompt engineering, style imitation, or listing methodologies in
  a pile; the former doesn't solve "process", the latter still produces
  "format-fitting". We reproduce the reasoning chain from "question to
  judgment" itself.
- **Derived from process, not piled up from axes.** Every layer has an
  explicit methodological source; recognizability comes from method, not
  rhetoric — that is exactly why we deliberately did not walk the "pre-define
  a set of dimensions and fill them in" road.
- **Factors and corpus in the same optimization objective.** "Does the
  judgment hold" is decomposed into observable evaluation dimensions
  (factors); the expressive style is turned into corpus distillation (Voice);
  overfitting converges both onto the target subject. The two lines merge at
  the expression layer, and thinking quality and expression fidelity are
  constrained by the same objective.
- **Overfitting as means, not defect.** Expression reproduction is
  distribution fitting by nature; we openly use overfitting to approach
  "best reproduction" rather than vaguely claiming "style alignment".
- **Structured gates, not a black box.** Every judgment leaves a trace, is
  self-provable, auditable; quality is explainable — not "the model thinks".

Back to the opening line: a thousand can recite the quotes. What we do is
"how that one sentence got there" — the process of the judgment itself,
reproducible, auditable, transferable.

---

## 6. Architecture (High-Level View)

- **Three-layer reasoning framework**: intent / interrogation / answer
  (+ the Voice distillation layer spanning them).
- **Cognitive pipeline**: chains resonance resolution, lattice bridging,
  and signal aggregation modules; at runtime it converges the reasoning
  state into a **decision memo with gate verdicts**.

See `references/` for concrete module names; implementation details are not
expanded here.

---

## 7. Installation & Usage

Copy the whole directory into one of the skill directories:

- User level: `~/.workbuddy/skills/Jobs-System/`
- Project level: `<your-project>/.workbuddy/skills/Jobs-System/`

Python 3.13 (managed runtime) + standard library only; zero third-party
dependencies. No network; local-first.

Self-test from the command line:

```bash
cd references
python product_shell.py render --record _selftest_record.json --tier "双向门"
```

Outputs a decision memo + the eight-structure-gate check (evidence-sufficiency
admission / decision framing / self-inventory / conclusion self-proof /
expression fidelity / dimension coverage / cross-domain analogy / landing
viability). The sample should pass all gates.

---

## 8. Boundaries & Disclaimer

- This is a **community demo edition**: the goal is to present the
  methodology and the expressive effect; it does not promise to be fully
  identical to the internal research edition.
- The coupling of factors and corpus is empirical; expression reproduction
  has distributional error — it is not a verbatim clone.
- Do not use this system to impersonate a real person, in misleading
  scenarios, or for any purpose that violates local law or platform rules.
- Research use first; evaluate compliance and reputational risk yourself
  before any commercial or external publication.

---

Find this useful? ⭐ **Star it** so more people can find it.

Author: Sabre
