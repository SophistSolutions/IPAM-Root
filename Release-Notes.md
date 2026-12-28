# IPAM Release Notes

## About

These release notes are a summary of major user-impactful changes - especially those to be aware of when upgrading.

## History


### 1.0d2 {2026-12-28} {[commits](../../commits/1.0d2), [diff](../../compare/1.0d1...1.0d2)}

#### TLDR

- On Stroika 3.0d26, and built with CMake, as Stroika now is: Visual Studio and VS Code open IPAM's folder directly, and its Visual Studio project files are gone
- Two of 1.0d1's known limits are fixed: on Windows, a digiKam database whose path is not ASCII now opens; on Linux, arguments that are not ASCII now work
- ImportMetadata keeps a date's fraction of a second
- The design no longer uses IPFS: IPAM will name its objects by their hash, and look for them at URLs (`Documentation/ReadMe.md`, "Storage"). None of that is written yet

#### Upgrade Notes

- Building IPAM (using its tools needs nothing new)
  - CMake 3.26 or later, and Conan 2, are now required: Stroika's `Documentation/Installing-Required-Tools.md` says how to install them. IPAM's docker images (`ipam-ubuntu-2604`, `ipam-windows-vs2k26`) have both
  - Start from a fresh clone, or run `make distclean` in the old tree before updating it. Then make the build root, once - `ThirdPartyComponents/Stroika/StroikaRoot/Build/Scripts/MakeBuildRoot`, in place of `make build-root` - and build with `make all` as before
  - In Visual Studio, use File > Open > Folder, in place of `IPAM.sln`; run `make apply-configurations` first, or it lists no configurations
- ImportMetadata
  - A date in its JSON can now have a fraction of a second (`1964-07-04T14:30:00.250`), so a program that reads it has to accept one
  - `--help` together with a bad argument is now an error (it printed the help, and succeeded). The same is true of TagStats

#### Change Details

- ImportMetadata
  - Windows: `-d` opens a digiKam database at any path ([Stroika issue 1265](https://github.com/SophistSolutions/Stroika/issues/1265))
  - Linux: arguments that are not ASCII work, in TagStats too ([Stroika issue 1266](https://github.com/SophistSolutions/Stroika/issues/1266))
  - A date's fraction of a second, in XMP or digiKam, is kept; whether two dates are the same is still decided to the second
- LibIPAM
  - `Metadata::Document::FormatDate` takes an `OptionallyZonedDateTime`, or a `Date` alone, in place of a `DateTime` - which in Stroika 3.0d26 always has a time zone
- Build System
  - Stroika 3.0d26 (was 3.0d25)
  - One CMake project, in place of a Makefile in each directory. `make all`, `run-tests` and `clean` work as before; `cmake --build --preset Debug` works too
  - A header edit now rebuilds what includes it
  - expat (2.8.2) and Exiv2 (0.28.9, still patched on Windows) are the same versions, but their downloads are now checked by SHA-256, and each is built again when its version, a patch or an argument changes
  - `VERSION` is now `APP_VERSION`
  - The docker images are rebuilt on Stroika 3.0d26's
- Tests: `ImportMetadataTool`'s test of arguments that are not ASCII now runs on Linux as well as Windows, and covers the digiKam database's path; new cases for a date with no time of day, and for a digiKam date that differs from its photo's only by a fraction of a second
- Documentation: the design's storage without IPFS, why, and the questions still open (`Documentation/ReadMe.md`)
- Known limits
  - A video is listed with none of its own metadata ([issue 11](https://github.com/SophistSolutions/IPAM-Root/issues/11))

#### Release-Validation

- Compilers Tested/Supported
  - g++ 15.2 (Ubuntu 26.04's default)
  - MSVC 19.52 (Visual Studio 2026)
- OS/Platforms Tested/Supported
  - Windows 11 version 25H2 (build 26200) - Protagoras (laptop): Debug and Release
  - Windows, in IPAM's build image (docker, GitHub Actions): Debug and Release
  - Ubuntu 26.04, in IPAM's build image (docker, GitHub Actions): Debug and Release
- Built with Stroika 3.0d26
- Build Systems
  - [GitHub Actions](https://github.com/SophistSolutions/IPAM-Root/actions)
- Not yet validated
  - ImportMetadata and TagStats on a real photo collection and digiKam database
  - Opening IPAM's folder in Visual Studio or VS Code

----------------------------


### 1.0d1 {2026-11-02} {[commits](../../commits/1.0d1)}

#### TLDR

- **First release.** IPAM's tools scrape photo metadata; the rest of its design (`Documentation/ReadMe.md` - documents, versions, sharing over IPFS) is not written yet
- **ImportMetadata** reads every photo under a directory (IPTC, XMP and EXIF, with Exiv2) and a digiKam database, merges them - digiKam's value wins where the user set one - and writes JSON. What it cannot read is left out of its photo's document, listed in `Problems.json` and counted on stderr - never dropped silently
- **TagStats** reads ImportMetadata's output and writes, for each tag, its photos and the tags seen with it
- Text and file names that are not ASCII work on Windows - in photos, in file names, and on the command line
- Builds on Windows (Visual Studio 2026) and Linux, on Stroika 3.0d25; CI builds and tests both on every push

#### Upgrade Notes

- None: this is the first release

#### Change Details

- ImportMetadata
  - Arguments: `-s DIR` (the photos), `-d FILE` (a digiKam database), `--include-digikam-only`, `-o DIR`; `--help`
  - Reads IPTC, XMP (its standard fields; ACDSee's, MicrosoftPhoto's; face-region names) and EXIF (date taken, with its zone if known; GPS; rating; description) - which key feeds which field is tabled above `ImageMetadataExtractor::Extract`
  - Text: XMP's read as UTF-8; IPTC's and EXIF's as UTF-8 if it is, else Windows-1252 - never in the machine's code page
  - Merging with digiKam: digiKam's date, location, rating and comment win over the file's; tags are both sets; digiKam's guess for a photo with no date (its file's time) is not taken as a date. Album roots in each form digiKam names one that says where it is (a path, a mount path, a network share), URL-decoded; one on a volume digiKam knows only by its UUID or label is reported
  - `Problems.json`: each value, photo or directory left out, and why. A directory Windows keeps for itself (hidden and system, as `$RECYCLE.BIN`) is skipped, and listed as a warning; stderr counts the rest by kind
  - A source directory or digiKam database it cannot read is an error, not an empty result
  - Windows: photos named outside the code page are read (Exiv2 patched - see Build System); arguments come whole (`wmain`)
  - Videos Exiv2 reads are listed, but with none of their own metadata ([issue 11](https://github.com/SophistSolutions/IPAM-Root/issues/11))
- TagStats
  - Arguments: `-i FILE` (ImportMetadata's `DocumentMetaData.json`), `-o FILE`; `--help`
  - Each tag's siblings are ordered by how often they appear with it
- LibIPAM
  - `Common::Geolocation`: ISO 6709 latitude, longitude and altitude, parsed and printed (a decimal fraction on the unit it follows)
  - `Metadata::Document`: one document's metadata - the data model is specified in `Document.h` - and its JSON
- Build System
  - One build root with Stroika (`make build-root`); `make default-configurations`; `make run-tests`; libIPAM linked through a generated `libIPAM.pc`, ahead of Stroika's libraries
  - Third-party components, built from source: expat 2.8.2; Exiv2 0.28.9, patched on Windows to open a file by its UTF-8 name - proposed to Exiv2 as [Exiv2 #9558](https://github.com/Exiv2/exiv2/pull/9558)
  - IPAM's own build images (`DockerBuildContainers/`): `sophistsolutionsinc/ipam-ubuntu-2604` and `ipam-windows-vs2k26`
  - CI (GitHub Actions): Linux and Windows - Debug, built and tested on every push; Release too, on `v1-Release`
- Tests (googletest): `Geolocation`; `Metadata` (Document's JSON round trip, and today's saved format); `ImportMetadataTool` (runs ImportMetadata on a small collection and digiKam database it makes, and checks what it writes)
- Documentation: `AGENTS.md` (for agents and people working in IPAM, on top of Stroika's), `TODO.md`
- Known limits, each in `TODO.md`
  - Windows: `-d` cannot name a database at a path that is not ASCII ([Stroika issue 1265](https://github.com/SophistSolutions/Stroika/issues/1265))
  - Linux: an argument that is not ASCII probably terminates ImportMetadata and TagStats ([Stroika issue 1266](https://github.com/SophistSolutions/Stroika/issues/1266))

#### Release-Validation

- Compilers Tested/Supported
  - g++ (Ubuntu 26.04's default)
  - MSVC 19.51 (Visual Studio 2026)
- OS/Platforms Tested/Supported
  - Windows 11 version 25H2 (build 26200) - Protagoras (laptop): Debug and Release
  - Windows, in IPAM's build image (docker, GitHub Actions): Debug and Release
  - Ubuntu 26.04, in IPAM's build image (docker, GitHub Actions): Debug and Release
- Built with Stroika 3.0d25
- Build Systems
  - [GitHub Actions](https://github.com/SophistSolutions/IPAM-Root/actions)
- Not yet validated
  - ImportMetadata and TagStats on a real photo collection and digiKam database (Sterling's, after this release)

----------------------------
