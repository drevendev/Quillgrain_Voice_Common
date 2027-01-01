# Common and Common + Vivid

Both settings use one public, author-independent pack. Reveal them as
**Common** and **Common + Vivid (same pack, optional delivery)** after a
blind comparison. This pair does not represent two people. A game can omit
the second setting if the difference is unhelpful.

For a reproducible Russian essay comparison, use engine 0.1.0 with the
0.7.0 root lock and fresh output directories.

```text
qg pack build --pack . --language ru --register essay --target codex --host codex --public --skill-name common-essay --out out/plain
qg pack build --pack . --language ru --register essay --target codex --host codex --public --skill-name common-vivid --tag delivery.vivid --tag examples.common --example-pool examples.common --out out/vivid
```

| Setting | Delivery | Only eligible demonstration | Context build ID |
| --- | --- | --- | --- |
| Common | 12 ordinary rules | [Local save and synchronization](../examples/ru/essay-v6.md) | `614430606df03ee2c7ce168f6935e1e08349ecc39f99003343c6273ab95c95b5` |
| Common + Vivid | Same rules plus `common.ru.vivid` | [Luggage display](../examples/ru/essay-dial-v7.md) | `d3aef01eca7884b68a2ea933efc7a954bc20472f2f9c51d2f0546d50314a8b28` |

Both use the same lock digest
`4f1554c9726479c213cb9eda6b0af4abf74af3bc9b257b65e93a0acba0d3e823`.
The original MIT scenarios illustrate two approaches. The first explains a
necessary condition. The second follows an awkward practical detail to its
consequence. Neither supplies facts for the writer's task.

The comparison varies a rule and a demonstration together. For a rule-only
comparison, omit the two pool arguments from the second command and use
`--examples none` for both builds. That produces different build IDs.
The `delivery.vivid` tag alone changes guidance across Russian registers.
The new example pool is specific to Russian essays. English has its own
scoped vivid rules and no new demonstration.

## Review protocol

Use the identical fact packet, model, effort, length allowance and task in
each pair. Collect a single independent answer per condition. Randomize
their order before review. Record any changes in fact, speaker or certainty
first. Then record which text, if either, draws attention to a concrete
discrepancy or detail. Allow ties. Reveal only after recording the judgment.
The [release review](review-0.7.md) covers two original tasks. Keep feedback
on distinctness separate from literary preference and author identity.
