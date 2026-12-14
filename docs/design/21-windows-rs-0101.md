# Lot 21 — Moving to windows-rs 0.101

**Status: built and verified in the field 2026-12-14 on `windows` and
`windows-registry` 0.101.** Proposed 2026-10-17 for 0.100: windows-rs moved its
smaller crates to 0.100.0 on 2026-09-03 (its release 74) and held back
`windows` and `windows-sys` while it tested their new metadata
([microsoft/windows-rs#4867](https://github.com/microsoft/windows-rs/issues/4867)).
`windows` came back in 0.101.0 on 2026-11-30, the release where every crate
of the family shares one version
([release 101](https://github.com/microsoft/windows-rs/releases/tag/101)).

## Why a lot of its own

The 0.100 bindings come from the Windows SDK headers instead of the
Win32Metadata project, and the publisher lists what that breaks:

- features and modules renamed after SDK headers (`Win32_*` become lowercase
  header names): every feature in `Cargo.toml` and every import;
- signatures as the headers declare them: raw pointer and count parameters,
  `BOOL` and `HRESULT` returned as such;
- generated enum and ownership types removed where the SDK has primitives —
  `HLOCAL`, for one, no longer frees itself;
- record layouts as the headers lay them out.

Nearly every `unsafe` call and its `// SAFETY:` comment is touched, so this is
the riskiest dependency change the program has had.

*Corrected 2026-12-14:* none of this came. Release 101 says `windows` and
`windows-sys` "retain the previous metadata baseline"; the header-generated
metadata ships in `windows-default`, which this program does not use. No
feature, import or signature changed here.

## Until then

`windows-registry` stays at 0.6. Tried on 2026-10-17: 0.100 builds with no
change to the code and adds about 1.5 KB, but brings a second generation of
`windows-result`, `windows-strings` and `windows-link` beside the ones
`windows` 0.62 uses, and needs Rust 1.95 where `rust-version` says 1.88 —
for nothing the program uses. Decided with the maintainer the same day: wait.

## What 0.101 changed here

Both crates moved in one commit, `windows` 0.62.2 and `windows-registry`
0.6.1 to 0.101.0, with the family under them. Two lines broke:

- `BSTR` and `HSTRING` no longer implement `Display`. Both now go through
  `display()`, the adapter the crate gives: the old `Display` and the new
  adapter decode the same way, a bad UTF-16 unit becoming U+FFFD (read in
  both crates' source). One line in `task.rs`, which reads an earlier
  version's logon task, and one in `presence-probe`.
- Nothing else. The notes say `VARIANT` no longer clears itself on drop; the
  published 0.101 source still calls `VariantClear` in its `Drop`, compiled
  with the `Win32_System_Variant`, `Com` and `Ole` features this program
  enables, so the `VARIANT`s `add-to-startup` builds are freed as before.

The family needs Rust 1.85, where 0.100 needed 1.95, so `rust-version`
stays 1.88. `windows-sys` 0.61 and `windows-link` 0.2 stay
in the tree, through clap, ctrlc and tracing-subscriber: theirs to move.
Each executable grows by 9 KB, 1,649 to 1,658 KB.

## Measured

The probe's `footprint`, built on `main` and on the branch and run twice
each, alternated, the same minute:

| after | 0.62 | 0.101 |
| --- | --- | --- |
| start | 1.41–1.45 MB, 122–128 handles | 1.40–1.42 MB, 122 handles |
| a hundred idle looks | 1.54–1.74 MB, 124–130 | 1.62–1.68 MB, 124 |
| the GPU counters read once | 2.08–2.10 MB, 144–150 | 2.00–2.09 MB, 144 |
| a program opened through the shell | 3.77–3.82 MB, 302–305 | 3.61–3.68 MB, 302 |

`cost`, the idle look's steps, medians over 200 rounds: process ids alone
30–66 µs against 42–60, the game list's last-write time 9–16 µs against
12–16. The same calls through the same thin bindings; the spread is the
machine's, the snapshot's median rising from 3.5 to 6.2 ms over the four
runs in order, whatever the build.

The installed watcher, started by Explorer through `add-to-startup` at
12:07:29: 2.65 MB, 223 handles. 0.5.0 just started was not recorded; the
probe says the crates leave nothing more. 13 minutes later 2.69 MB, 222
handles; 3 h 21 min later, in a game, 2.89 MB, 227 handles, 3.3 s of
processor time in all.

## In the field

Seen 2026-12-14 with the installed build `c257d5a4`:

- `add-to-startup` started the watcher through Explorer's automation
  object, the `VARIANT`s above; the icon, the theme and the five games
  marked by hand read at start.
- `update --check`: WinHTTP answered, the copy knew itself installed by
  Windows Installer.
- `purge`, declined at its question: the watcher, the startup entry and the
  installed product found.
- inZOI, in Microsoft's list by its path, from 15:17, restarted by the
  maintainer at 15:22: two sessions, as
  [Lot 9](09-robustness.md) records for a relaunch. Each time the presence
  writer's wait, the commands at both edges, exit code 0, the icon's state
  and tooltip. One candidate, so the refinement read no counters.
- The GPU counters, read by the probe during that session: inZOI at 63–87%.
- Veyra, marked by hand, at 15:57: a session from its launch to its exit,
  29 s, the commands at both edges.
- During it, *Check for updates* from the menu: WinHTTP answered and the
  notification *Up to date* showed. 35 s later the watcher held 4.45 MB,
  364 handles, 12 threads: the menu and WinHTTP keep what they load, as
  [Lot 16](16-footprint.md) measured.

The `task.rs` line runs only where a 0.4 logon task remains; none does
here.

**Done when** the program builds on `windows` and `windows-registry` 0.101
with no crate of the 0.62 generation left among its own dependencies, every
check passes, a field session has exercised each path above, and the
footprint is recorded. *Corrected 2026-12-14:* "its own dependencies" —
`windows-sys` 0.61 comes through three crates the program does not
control.
