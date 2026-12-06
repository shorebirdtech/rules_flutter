@AGENTS.md

Notes for this fork only (AGENTS.md is kept identical to upstream's).

## Fork

- This is a GitHub fork of aran/rules_flutter: run `gh repo set-default shorebirdtech/rules_flutter` once per clone, or `gh pr`/`gh issue` act on upstream.

## Landing a PR

No review bot runs here. Land with `--admin` (org admins only) once these hold at the head commit:

- a separate agent's adversarial review is posted as a PR comment, blockers fixed or answered;
- a maintainer has LGTM'd (`lgtm` comment, approval, or opened it). Agents never post `lgtm` or approve;
- `gh pr checks <N> --required` is green, nothing pending, no open review thread.

A PR lands with `--squash`; a sync from upstream lands with `--merge` (it must keep upstream's history):

```sh
gh pr merge <N> --admin --squash --match-head-commit <full sha>
```

## Assets

- A pub package's file is bundled under another key through `flutter_pub_member`'s `bundle_paths`, which `flutter_pub_package.bzl` writes; never symlink the file into the spoke at that path (a link moves a shader's include dir and can write through a `path:` package's links into the user's checkout).

## Mac setup

- Bazel tests that run `xcrun simctl` fail if the Mac's selected developer dir is `/Library/Developer/CommandLineTools` (a `softwareupdate` CLT install can switch it), since the test env has no `DEVELOPER_DIR`. Check with `readlink /var/db/xcode_select_link`, not `xcode-select -p`, which prints your shell's `DEVELOPER_DIR` when set. Fix: `sudo xcode-select --switch /Applications/Xcode.app/Contents/Developer`.
