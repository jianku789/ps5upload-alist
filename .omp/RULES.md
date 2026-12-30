# PS5Upload alist fork — hard rules

- All custom changes live on `alist`. Never commit fork work to `main`; `main` is an upstream mirror and only moves by fast-forward sync from `phantomptr/ps5upload`.
- Sync/release workflow (when asked): sync `main` from upstream -> merge `main` into `alist` -> verify -> push `alist` -> create next tag `v<upstream>-alist.<n>` -> push tag to trigger `Custom Windows + PS5 release` -> report the Actions run.
- Merging `main` into `alist`: resolve mechanical or compatible conflicts by keeping both upstream and fork behavior; if a conflict needs a behavior/product decision (功能冲突), stop and confirm with the user before choosing.
- Never print, echo, or commit `GH_TOKEN`. Read it from `~/.bashrc` in-process only.
- Tag naming: `v<upstream version>-alist.<n>`, lightweight tags. Counter restarts at `.1` when the upstream base changes (`v14.0.14-alist.1/.2/.3`, then `v14.0.19-alist.1`). Do not reuse an existing tag name.
