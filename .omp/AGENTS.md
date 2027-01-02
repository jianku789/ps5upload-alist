# PS5Upload alist fork

Fork of `phantomptr/ps5upload` at `https://github.com/jianku789/ps5upload-alist.git`.
`main` mirrors upstream; all fork work lives on `alist`.

## Branches and commits

- `main`: ff-only mirror of `phantomptr/ps5upload` main.
- `alist`: fork integration branch (`v14.0.26` upstream merged 2027-01-02 via merge commit `adae8e442`). Keep this checked out normally.
- Repo-local git identity: `jianku789 <56704339+jianku789@users.noreply.github.com>`.
- Commit style: English conventional-ish subjects (`feat(scope): ...`, `fix(scope): ...`, `test(scope): ...`, `merge: ...`).

## Auth and pushing

- `GH_TOKEN` is a fine-grained PAT for `jianku789` (Contents + Workflows write) defined in `~/.bashrc`; it is not exported into tool shells. Load per command: `eval "$(grep -E '^export GH_TOKEN=' ~/.bashrc)"`. Never print or grep its value.
- Pushing: use a temporary `GIT_ASKPASS` script (askpass prints `x-access-token` for Username and `$GH_TOKEN` for password) with `GIT_TERMINAL_PROMPT=0`; `git push` otherwise gets 403.
- GitHub API works with `Authorization: Bearer $GH_TOKEN`.

## Sync main from upstream

1. `git fetch https://github.com/phantomptr/ps5upload.git main`
2. Confirm `git merge-base --is-ancestor main FETCH_HEAD` (ff-only).
3. `git checkout main && git merge --ff-only FETCH_HEAD && git push origin main` (origin/main was behind upstream on 2026-12-30).
4. `git checkout alist`.

## Merge main into alist

1. `git checkout alist && git merge --no-edit main`.
2. Upstream v14.0.21 absorbed the fork's earlier custom features (connection `user_agent`, WebDAV redirect handling/download concurrency, install request wait, SMB WebDAV serve). On conflicts in shared files, prefer upstream's version (`git checkout MERGE_HEAD -- <path>`, then `git add`); the merged tree should equal upstream plus the fork-only extras:
   - `.github/workflows/custom-release.yml`, `scripts/release/custom-verify-artifacts.mjs`, `.omp/*`
   - `.github/workflows/publish.yml`: `tags: ['v*', '!v*-alist*']`
   - `.gitignore`: `!/.omp/AGENTS.md` exception
   - After committing, `git diff <merge>^2 --name-status` must list only those differences.
3. Verification (from `engine/` with `PATH="$HOME/.cargo/bin:$PATH"`):
   - `cargo check -p ps5upload-engine --lib`
   - `cargo test -p ps5upload-engine --lib remote::store` (33 pass)
   - `cargo test -p ps5upload-engine --lib remote::webdav_fs` (25 pass, 1 ignored needing external server)
   - Host C selftests from `custom-release.yml` (`dav_url`, `user_agent`, `smbd_copy`, `webui_settings`, `smbd_serve`, `webui_smb`) — all pass.
4. Commit merge (`Merge branch 'main' into alist`), then push `alist`.

Environment on this machine: rustup minimal toolchain auto-selected from `rust-toolchain.toml` (1.100.1), `build-essential`/`pkg-config`/`clang` installed, submodules `third_party/ava1` and `third_party/lwip` initialized (update ava1 after upstream bumps it: `git submodule update --init third_party/ava1`). No Node/npm installed globally, so client/payload suites are not runnable locally; validate JSON/YAML with Python (`pyyaml` available). `git diff --cached --check` before committing.

## Release (tag -> GitHub Actions)

- Pushing tag `v*-alist.*` on an `alist` commit triggers `.github/workflows/custom-release.yml`; a tag push sets `publish=true` and publishes a GitHub Release with exactly 3 assets: `PS5Upload-<version>-win-x64-setup.exe`, `PS5Upload-<version>-win-x64.zip`, `ps5upload-<version>.elf`.
- `publish.yml` ignores `v*-alist*`; upstream `v*` tags remain its business.
- Create and push lightweight tag: `git tag v<version> HEAD && git push origin refs/tags/v<version>`.
- Workflow jobs: `Validate release version and tag` -> `Build PS5 payload ELF` -> `Build Windows x64 client and installer` -> `Publish GitHub Release with the three assets`. The build applies the tag version at build time with `node scripts/update-version.js <version>`; the repo `VERSION` file is not committed/bumped by tagging.
- Track via `GET /repos/jianku789/ps5upload-alist/actions/workflows/custom-release.yml/runs` or `.../actions/runs/<id>` and `.../jobs`.
- History: `v14.0.14-alist.1` (`ffb275514`), `.2` (`ea08cedd3`), `.3` (`7ece8d054`, after several failed attempts that re-pointed the same tag before succeeding), `v14.0.19-alist.1` (`5837165fb`, 2026-12-30). After a successful release do not move the tag.
