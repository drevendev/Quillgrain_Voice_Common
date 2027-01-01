# Delivery and upgrade notes for Common 0.7

The Russian default is concrete, connected and conditional on the task. Optional
`delivery.vivid` permits a more expressive observation; it does not require jokes,
slang or ornamental metaphors. Choose `social.telegram`, `social.x` or
`social.longform` for destination-specific guidance. Zero emoji remains valid.
Preserve useful terms, abstraction, functional repetition and scene interaction;
structure and depth follow the reader's task.

One synthetic before/after example is eligible by default for each RU
register, without `examples.common`. The current IDs end in `.v6`. Earlier positive
RU examples, including `.v5`, are RETIRED and never
selected. English examples and the optional labelled RU negative demonstration
are retained. `--examples none` reliably disables all examples.

All supplied scenario facts are fictional. The source boundary applies differently
to a factual announcement and a creative-fiction brief: inventing a scene does not
authorize inventing product capabilities, biography or historical evidence.

Use the root pack and lock together with Quillgrain 0.1.0. Child packs that
choose this version must update their Common reference and lock, then rebuild
their exports. The root pack digest is
`d12ce67d40f61f93cb411025d7e3a9910262807e82e238a01b1133fbfbd6a47b`.

The directories under `releases/` preserve voice and lock bytes for 0.3.0,
0.4.2, 0.5.0 and 0.6.0. Their original locks require engine 0.1.0rc4.
An attempt to use those locks with engine 0.1.0 fails with `STALE_LOCK`.
For a compatibility check, copy a snapshot lock to a new file, set its
`engine_version` to `0.1.0` while keeping the exact `packs` array, and pass the
copy via `--lock`. Leave historical files in place. The tests cover all 32
combinations of version, language and register with explicit compatibility locks.

The 1,200-codepoint legacy target cannot carry every optional rule and example.
Inspect whole-rule/example omission reports. A normal compiled context has a
larger budget; exports do not install or mutate consumers.
If mandatory context cannot fit, the build fails with `BUDGET_EXCEEDED`; it never
truncates the source/task boundary to produce an export. Check the applied
rules before relying on rhythm guidance in a small context.

The public pack remains standalone and data only, with original synthetic examples.
No private source IDs, author passages, source plots or named-author generation
targets are distributed. Evaluation receipts and reference corpora remain separate.

## Composition contracts

Existing rule IDs, scopes, kinds, priorities and enforcement methods are retained.
Same-scope author/project overrides can replace soft preferences. An explicitly
retained stricter language policy still applies; mandatory source/task rules and
narrowing permissions remain protected.

Select at most one of `social.telegram`, `social.x`, `social.longform` where their
rules apply. Combining destinations fails with `RULE_CONFLICT` in overlapping
scopes: RU/EN conversational, essay and maker announcement. Those rules do not
apply to fiction narration, so their tags do not create a fiction conflict.
Vivid and a single destination remain independent and may be combined.

An alternative pool uses both `--tag POOL` and `--example-pool POOL`. It
filters examples without replacing applicable rules. For RU essay,
`--tag examples.common` alone makes both the existing default and the new
demonstration eligible. Add `--example-pool examples.common` to keep just the
new demonstration. The previous retired examples with that tag stay retired.
Outside RU essay this specific pool selects no examples. A child pack can
supply its own tagged alternative. Development contrasts remain separate.

See the [comparison settings](comparison.md) for reproducible examples and
the [release review](review-0.7.md) for the limits of the writing checks.
