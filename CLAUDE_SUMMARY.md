# Claude's summary: Samsung's files for the Exynos 3475 devices

All changes on `lineage-18.1` and `lineage-19.1` were made by Claude (Anthropic's AI model, in Claude Code), from October to
December 2026. taurzon5 set the goals and tested on a Samsung SM-T377W (`gteslte`). Both branches start from
[Exynos3475](https://github.com/Exynos3475/android_vendor_samsung)'s `lineage-17.1`.

## What changed

- `gteslte/`: new. The build files for the SM-T377W: which Samsung files go into the ROM and how.
- `universal3475-common/`: knows `gteslte`. The GPS, DRM, HDCP and other libraries are now build modules (`Android.bp`) instead of
  plain copies.

## Decisions

| Question | Choice | Why |
|---|---|---|
| Samsung's files for the SM-T377W | Not in this repository | They belong to Samsung. The device tree has a list with checksums and a script that takes them from your own stock firmware |
| Copies or modules | Modules for libraries | Android 11 refuses to copy programs and libraries with `PRODUCT_COPY_FILES`, and modules get their dependencies checked |

## State

- An earlier Android 11 build with these files runs on the tablet.
- Checked again on 24 December 2026: the script puts all files in place in a fresh source tree. A ROM was not built from it yet.

**Other devices are not supported here.** The files of `j1xlte`, `j2lte` and `on5ltetmo` are kept unchanged from Exynos3475, but only
`gteslte` is built and tested. The common files were changed for it, so builds for the others may fail, and fixing them is not part
of this work. An early version of these branches had removed the build files of `on5ltetmo` by mistake; they are back.

The story of the whole port, with its decisions, tests and open points, is in the
[device tree](https://github.com/taurzon5/android_device_samsung_gteslte/blob/lineage-18.1/CLAUDE_SUMMARY.md).
