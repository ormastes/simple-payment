# Tracking — `simple-payment`

Use this repository's SDN files as the record of product work. Run the Simple tracking commands from this checkout.

- Bugs use the [SDN database](bug/bug_db.sdn).
- Todos use [the todo database](todo/todo_db.sdn).
- Feature requests use [the feature database](feature/feature_db.sdn).

Use [GitHub Issues](https://github.com/ormastes/simple-payment/issues) for external reports and link them from the local records.

## Provenance from `ormastes/simple`

- **Donor path:** `src/lib/nogc_async_mut/payment/` on branch `release/1.0.0` (`3b2f68390a7fe343dfd8b7dcce7f36a4a206ac4a`)
- **Handoff ledger:** `doc/03_plan/infra/ecosystem_presentation/repo_split_cohort1_handoff_2026-12-16.sdn` in `ormastes/simple`
- **Historical tracking audit:** At handoff time, `ormastes/simple` held **0** open or closed records in `bug/db/*.sdn`, `todo_db.sdn`, `feature_db.sdn`, `task_db.sdn`, or `plan12` owned by `simple-payment`. Two compiler/runtime audits (`credential_key_file_write_has_no_mode_argument_2026-08-08.md`, `enum_bare_name_collision_enumeration_2026-08-01.tsv`) remain in `ormastes/simple`.
- **Phase 2 items tracked for `simple-payment`:**
  1. Add cross-module `use` imports between `gateway_trait`/`local_gateway` and `card_types`/`memory_vault`, and expose `Gateway`/`Vault` traits in a follow-up owner API review.
  2. Qualify `simple pkg register` / `spm` install resolution once `simple_registry` public index/install endpoints and Stage-4 `simple spm` CLI are deployed.
