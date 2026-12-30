# RootShell fork

`main` mirrors [kitknox/rootshell](https://github.com/kitknox/rootshell) by fast-forward only. The previous downstream main is preserved at `archive/main-pre-mirror-4bca675e` (PR #28). `macports/local` continues the former `local` history, including `v1.0.14-165-local10`. Historic `hive` builds are snapshots, not patch queues.

## Updating the MacPorts build

1. Fetch upstream `main` and the selected annotated release tag. Fast-forward the mirror without merging downstream changes into it.
2. Cut each independent change from the upstream release tag. Use `topic/<name>` for upstream candidates and `feature/<name>` for downstream work. Submit upstream only from a clean topic branch. Record its source, attribution and PR status here.
3. Branch from `macports/local`, merge the release tag with `--no-ff`, then merge compatible change branches with `--no-ff`. Never rewrite published integration history. Regenerate the project with `scripts/add-native-flavor.py`, then run `scripts/macports-prune-package-graph.py` with `remove-ios-only` and `localize-providers` in order. Preserve the test target's downstream source membership.
4. Open a draft PR to `macports/local`. After review, approval and a successful MacPorts build, tag the integrated commit `v<upstream-tag>-localNN` (start at `01` on a new base). Never move a published tag. Pin the port to that tag, not a branch, and refresh vendored dependencies and checksums together.

## Downstream changes

| Area | Source | Upstream status |
| --- | --- | --- |
| [NATIVE](docs/NATIVE.md), local packages, signing, keychain, package-managed updates | #23, #28, `5ae957de`, `d11298dc` | MacPorts only |
| Direct login shell, PTY geometry and appearance | #30 | Downstream; no upstream PR from integration |
| Application Support storage and explicit Documents import | #24, #26, #32, `4bca675e` | Downstream Mac storage policy |
| Agent file access restrictions | `628266ba`, `e473f224`, `4bca675e` | Downstream policy |

For upstream `1.0.22-203`, check GhosttyKit `0.2.46` and TrzszSSH `0.2.39` compatibility against the local providers. Merry, Neovim and TsshKit are not dependencies of the Catalyst standalone target; keep them out of the MacPorts graph. The integration branch alone does not update the installed port.
