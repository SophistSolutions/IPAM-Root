# TODO

**Note:** This file is for **short-term** TODOs only - a scratch list to hand context between work sessions and machines,
and to brief agents (human or AI) picking up a task. It is not a roadmap, issue tracker, or design doc: longer-range work
goes in https://github.com/SophistSolutions/IPAM-Root/issues, and the design in `Documentation/ReadMe.md`. Prune entries
as they are done.

## Open

- **Exiv2's Windows file-name patch - waits on Exiv2 [#9558](https://github.com/Exiv2/exiv2/pull/9558)** (or main's
  #3117, in a release). `ThirdPartyComponents/Exiv2` patches 0.28.9 so that `FileIo` opens a UTF-8 name by its wide
  name; #9558 proposes the same for 0.28.x. Once a release has a fix, move to it - the patch is applied to 0.28.9
  only, and `Tests/ImportMetadataTool` fails on a version without a fix.

- **A JSON Schema for `DocumentMetaData.json` - waits on Stroika
  [#1140](https://github.com/SophistSolutions/Stroika/issues/1140)** (JSON Schema validation, in its 3.0d26 milestone).
  Once a Stroika upgrade brings it, write the schema (`Documentation/Schemas/DocumentMetaData.schema.json`, say), and have
  `Tests/Metadata` check its saved-format text, and a file it has just written, against it.

- **CI's Windows "Save space" step sets PATH - waits on Stroika
  [#1385](https://github.com/SophistSolutions/Stroika/issues/1385)** (in its 3.0d27 milestone): `make clean` runs `find`,
  which is Windows' own `find.exe` where Windows' directories come first in PATH, as in the build images. Once a Stroika
  upgrade brings the fix, call `make --silent clean` directly again (`.github/workflows/build-N-test.yml`).

## Watching

Not work items: checks an agent runs (how often), raising with LGP only what one finds.

- **WATCH: Exiv2 [#9558](https://github.com/Exiv2/exiv2/pull/9558), our Windows file-name PR - check once a day** (LGP
  2026-11-01): `gh pr view 9558 --repo Exiv2/exiv2 --json state,reviews,comments,statusCheckRollup`. Raise a review, a
  question, a failed check, or its merge. Last checked 2026-12-22: open, no reviews or comments since it was opened.
  Once a release has it, the "Exiv2's Windows file-name patch" entry above says what to do; then drop this.
