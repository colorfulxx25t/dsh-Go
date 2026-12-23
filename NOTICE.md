# NOTICE

This repository is a **modified, unsigned test build** of DSH Go.

- Original project: **DSH Go** — https://github.com/ccch1mneyyy/dsh-Go
- Original author: **ccch1mneyyy**
- Base revision: `v2.3.0` (`6887ed0`)
- Licence: **AGPL-3.0** (unchanged, see `LICENSE`)

**It is not maintained by, endorsed by, or affiliated with the DSH Go project
or its author.** Builds produced here are unsigned personal test builds for
sideloading on one device, not a release of DSH Go.

## What this branch changes

Only the iOS phone-control path plus one background-task behaviour:

1. Seven files ported from
   [`dawnnnnnnnnnnnnnnnn/dsh-go-ios-screen-fix`](https://github.com/dawnnnnnnnnnnnnnnnn/dsh-go-ios-screen-fix)
   (the fix line discussed upstream in #2040), rebased precisely onto `v2.3.0`
   so upstream PR #3505 (reusing an already-mounted developer disk image)
   stays intact.
2. One exclusive patch in `ContinuedRun.swift`: with the in-app
   "silent audio protection" setting on, the app no longer submits a
   `BGContinuedProcessingTask`, so iOS 26/27 stop showing the system
   "DSH Go is working" card and Dynamic Island spinner after minimising.

Android, HarmonyOS, the engine runtime, the Flutter UI and the plugin SDK are
untouched. See [`PATCHES.md`](PATCHES.md) for the file-by-file list.

## Names and artwork are not covered

`ASSETS.md` in the original project states that the name **DSH Go**, its marks,
and the **Deepy** / **鲸娘** characters are not part of the open-source grant.
This build therefore does not use them as its own identity.

## Same licence, same obligations

Redistribution of these builds or sources must keep:

1. `LICENSE` (AGPL-3.0) — unmodified
2. this `NOTICE`
3. the original project link and author name
4. the source of whatever binary you ship

The source for every build produced from this branch is this branch.
