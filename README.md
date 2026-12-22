# wiraq

Semantic version bump tool: wiraq reads your commit messages since the last tag and tells you what the next release number should be.

## Convention it expects

Subjects start with a type, as in `feat:`, `fix:` or `docs:`. An exclamation mark after the type, or a `BREAKING CHANGE:` footer, marks an incompatible change. Anything else is listed as unclassified so you can decide.

## Everyday use

```sh
wiraq next
```

```
last tag   v2.7.3
commits    19
breaking   0
features   2   -> minor
fixes      9
other      8
next       v2.8.0
```

`wiraq next --why` names the commit that forced the level, which settles most arguments quickly.

## Writing the release

```sh
wiraq apply --changelog NOTES.md
```

This updates the version string in the files you configure, prepends a section to the notes and creates an annotated tag. Nothing is pushed. Read the diff, then push when satisfied.

## Configuration

`wiraq.ini` lives at the repository root:

```
[files]
package.json = "version": "{v}"
src/about.py = VERSION = "{v}"
[levels]
perf = patch
deps = patch
```

Each entry under files is a template. If the text around `{v}` is not found exactly once, wiraq stops before touching anything, because replacing the wrong string is worse than doing nothing.

## Before version one

While the major number is zero, a breaking change raises the minor number and a feature raises the patch number. Pass `--stable` on the release where you want to declare 1.0.0.

## Release candidates

`wiraq next --pre rc` yields `v2.8.0-rc.1`, then `rc.2` on the following run. Dropping the flag promotes the same base number to a final release. Ordering follows the specification, so `rc.10` sorts after `rc.9`.

## Install

A single Go binary; `go build` is enough. It shells out to `git` for history and reads nothing else.

## Monorepos

`--path services/billing --prefix billing/v` limits the commits to one folder and uses its own tag series. Run it once per component. A commit that touches two folders counts for both.

## When it gets it wrong

The tool trusts what authors wrote. A breaking change labelled `fix:` produces a patch release and an unhappy downstream. Override with `--level major`, and consider a commit message hook so the label is checked while the author still remembers what they did. Squash merges keep only the pull request title, so make sure that title carries the right type.

## Exit status

0 when a next version exists, 4 when there is nothing to release, 1 for configuration mistakes.

## Previewing the notes

`wiraq notes` prints the pending section without writing it. Entries are grouped under breaking changes, features and fixes, each with its short hash and author. Breaking entries carry the full footer text, since the one line subject seldom tells users what to change. Reading this before a release is also the quickest way to spot a vague subject while you can still ask its author what it meant.

If two people tag at once, the second push is rejected by git itself. Delete the local tag, pull and run the command again; the calculation is repeatable from history alone.
