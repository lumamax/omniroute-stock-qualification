# OmniRoute public stock qualification

A reproducible, standalone integration test for the public OmniRoute npm packages, using only an isolated synthetic loopback provider. Exact public dependency hashes are pinned. The manual workflow checks native SQLite, migration, local request/stream behavior and rollback; it does not deploy a service or connect to real providers.

This independent test project has one explicitly dispatched standard GitHub-hosted Linux workflow and no automatic triggers. All test data is synthetic.
