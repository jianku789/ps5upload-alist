# PS5Upload alist fork

Fork of `phantomptr/ps5upload` at `https://github.com/jianku789/ps5upload-alist.git`.
`main` mirrors upstream; all fork work lives on `alist`.

## Branches and commits

- `main`: ff-only mirror of `phantomptr/ps5upload` main.
- `alist`: fork integration branch (`v14.0.19` upstream merged 2026-12-30 via merge commit `1fb7c600a`). Keep this checked out normally.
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
2. Known compatible conflict: `engine/crates/ps5upload-engine/src/remote/webdav_fs.rs` — fork adds per-connection `user_agent` plumbing; upstream added `WebdavFs::file()` and `open_listed()` size validation. Keep both: include `user_agent: self.user_agent.clone()` in `WebdavInner` and `Self` literals (`fn file`, `open_listed`), and use `self.file(path, e.size, None)` from `open()`.
3. Verification (from `engine/` with `PATH="$HOME/.cargo/bin:$PATH"`):
   - `cargo check -p ps5upload-engine --lib`
   - `cargo test -p ps5upload-engine --lib remote::store`
   - `cargo test -p ps5upload-engine --lib remote::webdav_fs` (18 pass, 1 ignored needing external server)
4. Commit merge (`Merge branch 'main' into alist`), then push `alist`.

Environment on this machine: rustup minimal toolchain auto-selected from `rust-toolchain.toml` (1.100.1), `build-essential`/`pkg-config` installed, submodules `third_party/ava1` and `third_party/lwip` initialized. No Node/npm installed globally, so client/payload suites are not runnable locally; validate JSON/YAML with Python (`pyyaml` available). `git diff --cached --check` before committing.

## Release (tag -> GitHub Actions)

- Pushing tag `v*-alist.*` on an `alist` commit triggers `.github/workflows/custom-release.yml`; a tag push sets `publish=true` and publishes a GitHub Release with exactly 3 assets: `PS5Upload-<version>-win-x64-setup.exe`, `PS5Upload-<version>-win-x64.zip`, `ps5upload-<version>.elf`.
- `publish.yml` ignores `v*-alist*`; upstream `v*` tags remain its business.
- Create and push lightweight tag: `git tag v<version> HEAD && git push origin refs/tags/v<version>`.
- Workflow jobs: `Validate release version and tag` -> `Build PS5 payload ELF` -> `Build Windows x64 client and installer` -> `Publish GitHub Release with the three assets`. The build applies the tag version at build time with `node scripts/update-version.js <version>`; the repo `VERSION` file is not committed/bumped by tagging.
- Track via `GET /repos/jianku789/ps5upload-alist/actions/workflows/custom-release.yml/runs` or `.../actions/runs/<id>` and `.../jobs`.
- History: `v14.0.14-alist.1` (`ffb275514`), `.2` (`ea08cedd3`), `.3` (`7ece8d054`, after several failed attempts that re-pointed the same tag before succeeding), `v14.0.19-alist.1` (`5837165fb`, 2026-12-30). After a successful release do not move the tag.
