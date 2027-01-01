# Quillgrain Voice Common

**Every voice has a grain.**

An independent public voice data pack for [Quillgrain](https://github.com/drevendev/Quillgrain).
Version **0.7.0** uses **Quillgrain 0.1.0**. In Russian and English, the
editor can connect a slogan's fragments into one thought while preserving
independent facts, exact quotes and separate UI labels. Russian guidance is
shorter across all four registers. An optional essay example supports an
explicit comparison with Common + Vivid.

**CANDIDATE / human review pending.** The pack provides editorial preferences.
The [release review](docs/review-0.7.md) separates reproducibility checks,
controlled writing tasks and the outstanding owner assessment.

```text
qg pack validate --pack .
qg pack build --pack . --register essay --language ru --public --out PRIVATE_OUTPUT/common-essay
qg pack build --pack . --register essay --language ru --target codex --host codex --public --skill-name common-essay --out PRIVATE_OUTPUT/common-codex
qg pack build --pack . --register fiction_narration --language ru --examples none --public --out PRIVATE_OUTPUT/common-rules
qg pack build --pack . --register maker_announcement --language en --target patchpitch-legacy --public --out PRIVATE_OUTPUT/common-legacy
```

Registers: conversational, essay, fiction_narration and maker_announcement, RU/EN.
Default builds select one example for the register, including the existing `.v6`
RU scenarios. The new `examples.common` tag adds a fictional Russian essay
demonstration. Use `--example-pool examples.common` with that tag to select it
alone. Earlier retired examples stay retired. The labelled negative Russian
announcement requires `include_negative`. Example facts belong to the sample only.

All distributed demonstrations are **original synthetic / AI-prepared fixtures**
under MIT. The public pack includes no personal prose, private source metadata,
corpus dependency or real inference output. Private reference material informs
editorial decisions; it is not required to build this pack. Public CI uses only
public pack data and the pinned public engine **0.1.0**.

`voice.json` is canonical. See [editorial intent](VOICE.md), [contrast cases](docs/contrasts-0.7.ru.md),
[comparison settings](docs/comparison.md) and [upgrade notes](docs/delivery.md).
Conflicting `social.*` destinations are rejected where their scopes overlap.
Historical [snapshots](releases) through 0.6.0 retain exact voice and lock bytes.
Consumers choose when to update their parent pins and re-export.

Public CI also runs `python -m unittest discover -s tests -v` against the pinned
external engine. Tests use original synthetic data to check composition, scopes,
selection, permissions, budgets, historical identities and reproducible exports.
No model calls or private dependencies run in CI.
