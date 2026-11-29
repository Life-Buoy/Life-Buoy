# Life-Buoy

Low-level systems work: x86-64 assembly, operating-system internals, and
performance-sensitive code. I like problems where the whole machine fits in
your head.

## Merged contributions

### [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — [PR #40](https://github.com/alesha-pro/llm.asm/pull/40)

**VGA console: right-margin guard + word-aware wrapping** · merged 2026-11-29 ·
merge commit [`63837bc`](https://github.com/alesha-pro/llm.asm/commit/63837bc823743ccaf77823aa4ebf55d2f7e3c800) ·
`02-baremetal-os/drivers.asm` (+114 / −1)

The project is a bootable bare-metal OS written in 100% x86-64 NASM (no C, no
libc). Its 80×25 text console had two related defects at the right edge:

- **Right-margin guard.** The console wrapped at `VGA_COLS` (80), so the last
  glyph of a full line landed in column 79 — the final 9-pixel cell, ending
  exactly on the 720 px active-display edge and the first thing clipped by
  noVNC, QEMU zoom, or screen recordings. Wrapping at `VGA_COLS - 1` keeps
  column 79 blank, leaving a real right margin. Kernel size stayed at
  24,252 bytes.
- **Word-aware wrapping.** `vga_emit_ascii` split words at the boundary
  (`crops` → `c` + `rops`). Before drawing a non-space glyph in the last
  usable column, it now checks whether a word is already in progress on that
  row, copies the word out of video memory, blanks it, advances to the next
  row, and redraws the word intact. Spaces still break lines normally, and a
  single token wider than the row hard-wraps, so the path cannot loop. Kernel
  size: 24,508 bytes (+256 B).

Verified by building the kernel and booting it in QEMU 10.2.1
(`-accel tcg -cpu max -vga std`, 720×400 text mode), with before/after
captures for inputs such as `crops` and `photosynthesis`, plus a 102-character
token to exercise the hard-wrap path.

## Focus

- **Mathematics** — primary focus
- **Programming** — systems, assembly, and tooling
- **Telegram development** — building out a bot platform

## Links

- [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) — the upstream
  project this contribution landed in
