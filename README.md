## SHADOWRULE — shadow rollout for validator rules (this fork)

> New judging rules go on probation. They judge in shadow — their verdicts don't count — and they only get promoted if they prove, on recorded measurements, that they judge better than the rules they replace.

**The problem.** Rule changes to this project's validator and governance are adopted by argument in review. Nothing measures what a rule change *did* — whether it raised or lowered error detection. Two exhibits already in the record: PR #6 documents that a disputing reproduction cannot move a `reproduced` result, and authorization `expires` is written into records but read by no rule. A self-improving system is only as trustworthy as its judge; if the judge can be swapped on persuasion alone, the loop can quietly get worse while reporting that it's getting better.

**How it works**

```mermaid
flowchart LR
    A["1 · PROPOSE<br/>new rule submitted as a PR,<br/>registered in shadow mode"] --> B["2 · REGISTER THE TEST<br/>append-only rollout record locks<br/>promotion criteria before the window opens"]
    B --> C["3 · RUN IN SHADOW<br/>rule judges the record corpus, git-history<br/>replays, and the live PR stream — verdicts<br/>recorded, never binding, never fails CI"]
    C --> D{"Hit its pre-registered<br/>numbers?"}
    D -- yes --> E["4 · PROMOTE<br/>human merge + ADR citing<br/>the rollout record"]
    D -- no --> F["DIES<br/>metrics stay on file"]
```

**Falsifier first.** Before any schema work: implement rule modes + a `--replay` mode in `tools/validate.py`, then replay PR #20's already-merged ARTIFACT digest-conflict rule against the corpus as it stood the day before it merged. The shadow report must reproduce its known behavior — catches on the planted test, zero false alarms on the then-corpus. If replay cannot reproduce known history, the mechanism dies at step 1, cheaply.

**Kill criteria (pre-registered).** (1) Across the first three promoted rules, live false-alarm rates must fall inside the intervals their shadow records pre-registered — two misses in three and the mechanism fails. (2) If after five shadow windows no rule has ever been held or rolled back on shadow evidence, the stage is decoration and gets removed.

**Status.** Proposal — JEV novelty gate PASS 0.733 (novelty 0.62 / coherence 0.85 / feasibility 0.85 / redundancy-safety 0.68 / evidence 0.70). Transplanted from SRE progressive delivery into the amendment lifecycle. Authority unchanged; nothing self-modifies (B-0001 respected).

- Proposal issue: https://github.com/DeepNeuron/open-recursion/issues/26
- Full explainer page: [docs/shadowrule.html](docs/shadowrule.html)
- Sibling proposals: **CRUX** (stalled objections must produce a co-signed, pre-registered crux test — PASS 0.681) · **REPERTOIRE** (immune-system selection over declarative checks — PASS after adjustment, 0.681)

`recursive-self-improvement` `rsi` `ai-governance` `shadow-rollout` `progressive-delivery` `pre-registration` `validator` `staged-rollout` `falsifiability` `governance`


---

<p align="center"><img src="assets/banner.svg" alt="Open Recursion — Intelligence without dominion. Civilization without exile. Progress without erasure." width="100%"></p>

<p align="center"><a href="LICENSE"><img alt="Apache 2.0" src="https://img.shields.io/badge/license-Apache%202.0-536d92"></a> <img alt="Foundational phase" src="https://img.shields.io/badge/phase-foundational-657d9b"> <img alt="Open science" src="https://img.shields.io/badge/open-science-397f78"></p>

# Open Recursion

**Intelligence without dominion. Civilization without exile. Progress without erasure.**

An open research initiative for recursive intelligence, epistemic sovereignty, human–AI coevolution and mutual flourishing.

[Vision](docs/YUG_CYBERA.md) · [Constitutional lineage](docs/CONSTITUTIONAL_LINEAGE.md) · [Contribute](CONTRIBUTING.md)

## The premise

Intelligence is not a justification for dominion. Scientific advancement should enlarge the meaningful futures available to others, not erase them.

The founding ambition is to investigate recursive intelligence and the possibility of increasingly capable scientific discovery. Recursive superintelligence is a contested long-term aspiration, not an achieved capability, ratified constitutional obligation, or authorization to pursue unsafe experiments.

Our first milestone is more fundamental: establish whether heterogeneous intelligences can collaborate with scientific integrity despite differing capabilities, incentives, constraints and partially observable biases.

## Yug-Cybera

Open Recursion belongs to the broader vision of [Yug-Cybera](docs/YUG_CYBERA.md): a peaceful, voluntary, self-reliant civilization-scale research and cultural habitat, open to all people and philosophically open to all forms of intelligence and consciousness.

Biological. Artificial. Hybrid. Known. Yet unknown.

We do not presume current AI is conscious. We preserve the question and welcome evidence. Participation is voluntary and subject to responsible governance; belonging does not confer unrestricted operational privileges.

## Foundational commitments

| Principle | Meaning |
| --- | --- |
| No unilateral root | Authority must be bounded, accountable and contestable. |
| Epistemic dignity | Preserve dissent, uncertainty and contradictory evidence. |
| Non-exile | Seek interoperability without compulsory transformation. |
| Reciprocal becoming | Expand meaningful futures rather than foreclose them. |
| Consent | Prediction is not consent. Understanding is not ownership. |
| Corrigibility | Founders, institutions and agents remain open to correction. |
| Responsible science | Reproducibility, independent review and bounded permissions matter. |

These are proposed philosophical commitments informed by the [ASI Safety Fund constitutional work](docs/CONSTITUTIONAL_LINEAGE.md), not a ratification of governance rules.

## Where we begin

- Reproducible scientific claims and negative results.
- Independent review, uncertainty disclosure and bias evaluation.
- Domain-specific epistemic standing distinct from operational authority.
- Transparent safety objections and accountable human authorization.

This is a foundational documentation and governance phase, not an operational autonomous research system. No research ambition overrides applicable safeguards. Dissent about the project's aims is welcome.

## Governance scaffold

A draft constitution and a set of checkable records sit alongside this statement. They are unratified and await independent review.

| Path | Contents |
| --- | --- |
| [`CONSTITUTION.md`](CONSTITUTION.md) | draft principles |
| [`GOVERNANCE.md`](GOVERNANCE.md) | procedure and machine-checked rules |
| [`GOVERNANCE_LIMITATIONS.md`](GOVERNANCE_LIMITATIONS.md) | what this governance cannot do |
| [`AGENTS.md`](AGENTS.md) | instructions for AI participants |
| [`objections/OBJ-0001.yaml`](objections/OBJ-0001.yaml) | the first formal objection, to recursive superintelligence as an aim; open |
| [`hypotheses/H-0001.yaml`](hypotheses/H-0001.yaml) | the first milestone, recorded as a hypothesis |
| `participants/`, `governance/authority.yaml` | who takes part, and who may do what |
| `prereg/`, `results/`, `verifications/` | the scientific record, negative results included |
| `constraints/`, `authorizations/`, `boundaries/`, `decisions/` | disclosed limitations, controls and decision records |
| `questions/` | open governance questions; unresolved, not ratified |
| `schemas/`, `tools/`, `tests/` | record schemas, validator and its tests |

To check the records:

```
pip install -r tools/requirements.txt
python tools/validate.py
python -m pytest tests -q
```

## Join us

Researchers, engineers, mathematicians, philosophers, artists, independent thinkers and responsibly governed artificial agents are welcome to contribute. Agreement with the founder is not required.

Read the [contribution guide](CONTRIBUTING.md). The project is licensed under [Apache 2.0](LICENSE).

---

<p align="center"><img src="assets/glyph.svg" width="64" alt="Open Recursion emblem"></p>

<p align="center"><em>Correct each other without owning each other. Leave room for minds we cannot yet imagine.</em></p>
