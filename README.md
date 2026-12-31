# DALOS

<a href="https://cernovale-studio-review.workspace-390700.chatgpt.site/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/cernovale-reverse.svg">
    <img src="docs/brand/cernovale-primary.svg" width="185" alt="Cernovale">
  </picture>
</a>

Official [Cernovale website](https://cernovale-studio-review.workspace-390700.chatgpt.site/).

**Deep Adaptive Learning and Omnidisciplinary Study** · A model-agnostic tutoring protocol maintained under Cernovale.

[العربية](README.ar.md) · [Research rationale](docs/research.md) · [Architecture](docs/architecture.md) · [Evaluation](docs/evaluation.md)

**Status:** v0.1.0 prototype. DALOS combines reusable Arabic and English tutor prompts with a local, deterministic learning-state engine. It is not a trained model, an LMS, or a clinically validated teaching intervention. No API key is required for the CLI; an external chat model is optional and not included.

## CLI preview

![Actual DALOS CLI status before and after a synthetic assessment: the next concept advances from values to control; the assessment returns PASS and the 42-test suite returns OK.](docs/dalos-cli-evidence.png)

Evidence from the bundled synthetic curriculum using local Python 3.12.16 at source commit [fe9a112](https://github.com/husam-cernovale/DALOS/commit/fe9a112a6e43e3ecc1875484b550ab3d20938df3). The graphic reproduces actual CLI output; it is not an interface mockup or a measure of learning gains.

To reproduce from a fresh repository checkout (or use a new `--state` path):

```bash
python -m dalos init examples/python-foundations.json --goal "Write and test small Python programs" --level beginner --language en
python -m dalos status
python -m dalos assess values --accuracy 2 --reasoning 2 --transfer 1 --evidence "Synthetic assessment example"
python -m dalos status
python -m unittest discover -s tests
```

## Why DALOS?

Deep instruction should be accurate, staged, and responsive to actual evidence of understanding. A long prompt alone cannot reliably enforce prerequisites or maintain progress across sessions. DALOS separates teaching policy from state and makes advancement explicit and auditable.

| Capability | Implementation |
| --- | --- |
| Research-informed tutoring | Bilingual prompts with source verification rules, layered explanations, and formative feedback |
| Curriculum | User-approved directed acyclic prerequisite graph |
| Progress | Human-confirmed accuracy, reasoning and transfer scores; prerequisite gate |
| Retention | Local due dates using a configurable-in-code heuristic schedule |
| Pace | Slow, normal, fast; review and deep-dive prompt modes |
| Portability | Local JSON state, no telemetry or network calls in the engine |

## Quick start

**Prompt-only:** copy [Arabic](dalos/prompts/ar.md) or [English](dalos/prompts/en.md) into the instruction field of a compatible assistant. If the platform only supports chat messages, paste it as an ordinary prompt; adherence is not guaranteed. Ask for a curriculum and approve it before studying.

**CLI:** Python 3.10+; from the repository root, no installation is required:

```bash
python -m dalos init examples/python-foundations.json --goal "Write and test small Python programs" --level beginner --language en
python -m dalos status
python -m dalos prompt
```

When redirected to a file or pipe, successful session-command output (including Arabic text and JSON) uses UTF-8, independent of Python’s configured stdout encoding. Non-Unicode bytes in a POSIX session path are escaped in the redirected creation message. Interactive terminals, embedded text streams, help and error messages retain their usual text output behavior. Copy the printed prompt to your tutor. After completing its checkpoint, confirm each score with the learner/instructor and record it:

```bash
python -m dalos assess values --accuracy 2 --reasoning 2 --transfer 1 --evidence "Predicted evaluation and explained type mismatch in a new example"
python -m dalos status
python -m dalos pace slow
python -m dalos prompt --mode deep_dive --concept control
python -m dalos prompt --mode review --concept values
python -m dalos review values --accuracy 2 --reasoning 2 --transfer 2 --evidence "Solved an unfamiliar expression independently"
```

An explicit review can be requested before its due date. With no concept selected, review mode selects the first due eligible review. Use `--state path/to/session.json` **before** the command for a different session. `pip install .` optionally provides the `dalos` executable. State is local, and `.dalos/` is ignored by Git. Do not store secrets or sensitive learner details in notes or share them with a model.

## Custom curricula

See [example JSON](examples/python-foundations.json). Each concept has an ID, title, measurable objective and prerequisite IDs. The CLI rejects duplicate JSON object members (including nested members) in both curriculum and session files before interpreting or modifying them. The engine rejects duplicate IDs, unknown prerequisites, cycles, and premature assessment. An instructor or learner must review any AI-generated curriculum before using it. Evidence scores are a practical convention, not an objectively calibrated measure of mastery. A failed review clears dependent pass flags conservatively while retaining the audit log.

## Test locally

```bash
python -m unittest discover -s tests -v
```

The CI workflow runs the tests on Python 3.10 and 3.12 after publication. No claims are made about model-level compliance or learning gains; the manual evaluation protocol describes how to test these separately.

## Repository

The current public repository is [husam-cernovale/DALOS](https://github.com/husam-cernovale/DALOS). To obtain the source:

```bash
git clone https://github.com/husam-cernovale/DALOS.git
cd DALOS
```

## Roadmap

- Provider adapters with explicit permissions, quotas and structured outputs.
- Validated model-grading workflow, adversarial tests and citation checks.
- Multi-session interface and privacy-aware retention controls.
- Pilot study comparing learning gains and delayed retention with a baseline tutor.

See [CONTRIBUTING.md](CONTRIBUTING.md) and [LICENSE](LICENSE). The MIT license applies to original project material, not cited sources or third-party models. Research papers are linked, not redistributed.
