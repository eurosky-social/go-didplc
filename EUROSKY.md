# Eurosky fork

This is Eurosky's fork of [did-method-plc/go-didplc](https://github.com/did-method-plc/go-didplc). It builds the PLC read replicas behind `plc.eurosky.network`. We keep our own changes small and send each of them upstream.

## Branches

- **`eurosky`** (default): the version we deploy, plus our changes. Branch off it and open PRs into it.
- **`main`**: a copy of upstream `main`. Never commit to it; update it with GitHub's "Sync fork" button.

`eurosky` was started on 2026-11-30 at upstream commit `82d6a617` (2026-04-15), the version our replicas ran then, not at upstream `main`. The first sync from upstream brings the later upstream commits.

Merge methods:

- **Our PRs:** squash, so each change lands as a single commit that can be reverted on its own.
- **Syncs from upstream:** merge commit. Never squash or rebase them: that drops the upstream ancestry, and the next sync conflicts.

## CI

[golang.yml](.github/workflows/golang.yml) is upstream's build, test and lint. It runs on every PR.

## Deploying

eurosky-infra builds the replicas on their hosts from a pinned commit of this branch: `plc_repo` and `plc_version` in `ansible/inventory/group_vars/identity_plc/vars.yml`. To ship a change, merge it here, set `plc_version` to the merge commit in eurosky-infra, and deploy as described in eurosky-infra's `docs/services/plc-host-update.md`.

## Our changes

| Change | Files | Upstream |
| ------ | ----- | -------- |
| DID documents keep verification methods whose key type atcrypto can't parse (such as the Ed25519 keys some apps add) instead of failing with a 500, as plc.directory does. | `didplc/operation.go`, `didplc/operation_test.go`, `replica/server_test.go` | [#53](https://github.com/did-method-plc/go-didplc/pull/53), open |
