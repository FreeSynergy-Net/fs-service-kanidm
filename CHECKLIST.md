# Open work – fs-service-kanidm

Open items for this repo. Done = tick the line in the same commit that does the work.

- [ ] 21.12. Extension crates for what Kanidm does not offer, next to the foreign server (the settings screen shows both) · Decided 01.12. (question 94).
- [ ] 21.12. Kanidm 1.12.1 release assets contain neither .deb nor .rpm; apt and dnf channels do not carry Kanidm · fetch-releases.sh line 22, trial run 45191789994
- [ ] 21.12. Kanidm adapter with render and probe for the settings server plan · Item K5; adapter behind the server contract.
- [ ] 21.12. Kanidm pre-release v1.12.1 was public since 13.11. without review, secrets scan red · Release text corrected by user 23.11.; open: cause of the secrets scan failure and the gap in the mirror workflow
- [ ] 21.12. Mirror pin to the newer Kanidm client · pinned 1.12.1; upstream client 1.12.2
- [ ] 21.12. Nine inline Python snippets in mirror.yml, verify-mirror.sh and podman-stack.sh to replace
- [ ] 21.12. Own Python in fs-kanidm, fs-zentinel and fs-tuwunel (repo_tool.py, oidc_flow.py, render.py) to move to Rust together with kanidm_client extension K2; the upstream kanidm copy stays Python (decision needed)
- [ ] 21.12. Rename foreign service repos to fs-service-* · fs-kanidm, fs-tuwunel and fs-zentinel become fs-service-kanidm, -tuwunel and -zentinel; packaging of a foreign service
- [ ] 21.12. Rights of the Kanidm service account over built-in high-privilege groups · unverified; must be checked live that the account cannot change idm groups (decision needed)
- [ ] 21.12. RPM for Kanidm unchanged from the tag; check the Fedora paths · Item K1b; no RPM for Kanidm exists on Fedora 45 today.
- [ ] 21.12. Systemd unit, sysusers file and template for the Kanidm server; mirror.toml org links · Part of the settings-server plan (item K1a).
- [ ] 21.12. Upgrade shipped Kanidm server to 1.12.2 and run the live tests · the client pin and server version move together; live run against a throwaway instance; Windows compile check of the adapter
- [ ] 28.12. Paths and names live ONLY in `service.toml` (user, group, config_path, tls_dir, state_dir, static_dir); `config/server.toml` reads them through `${service:<key>}`. Still typed a second time as documentation defaults: `config/schema.toml` (db_path, tls_chain, online_backup.path), `docs/en|de/configuration.md`, `export/config-export.json`: generate them from `service.toml` with the Rust tool (no Python) and drop the copies (also `scripts/test/render.py`, which only renders the test config and moves to Rust with the generator); the podman test overrides in `scripts/test/podman-stack.sh` name the rendered literal text.
- [ ] 29.12. The mirror build carries the derived paths through our own build profile `build/fs-kanidm.toml` (no change of upstream source). Read: a test build (`build_only`, no signing) ran green; the built `kanidmd` carries `/etc/fs-kanidm/server.toml`, `/usr/share/fs-kanidm/static` and `/run/fs-kanidm/sock`, and the package stages below `usr/share/fs-kanidm`. Open: the unit of the OS part must give the runtime folder `/run/fs-kanidm`; the static files are found only when a live run starts the server; the binary names the profile by its relative path (`../../../build/fs-kanidm`), which only shows in diagnostics; a check that the profile equals `service.toml` is still to write (no Python).
- [ ] 29.12. `server_migration_path` in `build/fs-kanidm.toml` stays `/etc/kanidm/migrations.d`, which the upstream client packages share, and migrations change the state of the identity server: move it to `/etc/fs-kanidm/migrations.d` (the derived-name rule) together with a key in `service.toml` and the OS part that creates the folder.
- [ ] 29.12. The check that compares `build/fs-kanidm.toml` with `service.toml` also fails when an upstream move breaks the relative profile name `../../../build/fs-kanidm` (it depends on the depth of the upstream profile folder).
