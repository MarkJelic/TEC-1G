# matrix-demo: RGB 8x8 showcase for the TEC-1G

A self-running show for the TEC-1G RGB 8x8 matrix, written to go into the
updated DIAG ROM. It also runs from RAM under MON3 for testing. It has 15
show scenes and 7 hold scenes for checking the matrix. Each pixel has 64
colours: red, green and blue each get four brightness levels.

The row scan, its timing and the four perceptual brightness levels come
from the matrix-duty2, duty3 and duty4 tests (MatrixTests and LESSON.md),
which were proven on the hardware.

Files:

- `matrix-demo.z80`: the source (ASM80, a single file plus `lib-constants.z80`).
- `matrix-demo.hex`: the RAM test build, code at $4000.
- `lib-constants.z80`: the port and constant include, the same file used by MatrixTests.

## Running the RAM test build

1. On the TEC-1G, start MON3's Intel HEX load (Fn-4).
2. Send `matrix-demo.hex` at 4800, 8, N, 2. On the Windows laptop, use Tera Term's File > Send file.
3. Wait for PASS, then GO 4000.

The demo starts in RUN mode on scene 1. AD returns to MON3.

To assemble it yourself: `npx -y asm80@1.11.14 -m Z80 matrix-demo.z80`

## Keypad controls

| Key | Action |
|---|---|
| **+** | Next scene (wraps from 22 to 1) |
| **-** | Previous scene |
| **GO** | Hold: freezes the current frame, and RUN stops advancing. Press GO again to release. Changing scene also releases it. |
| **0** | Restart the current scene from its first frame |
| **F** | Switch between RUN and STEP |
| **AD** | Exit back to MON3, or to the DIAG menu |

- **RUN** (free run) plays scenes 1-15 in turn, about 4-9 seconds each, and loops for ever. It fades out and in between scenes.
- **STEP** stays on the current scene and keeps animating it. Use + and - to move between scenes.
- **HOLD** (GO) freezes the frame on the matrix, which is handy for spotting a dead LED.
- The test scenes (16-22) only come up when you step to them with + or -. If RUN is on when you land on one, it moves on to scene 1 when that scene's time runs out.

The two right-hand 7-seg digits show the scene number. The LCD shows:

```
RGB DEMO  14/22 RUN
Digital rain
+ Next - Prev GO Hld
0 Rst F Mode AD Exit
```

The mode word on row 1 is RUN, STEP, HOLD, or BURN for the burn-in entry. The LCD is written two characters at a time between scans, so it never holds up the matrix.

The RUN loop is arranged from plainer to more impressive, and finishes
with the multi-colour message. The burn-in entry uses the same order
(then the seven test scenes).

## Scenes

| # | Scene | What it shows |
|---|---|---|
| 1 | TEC-1G title | "TEC-1G" scrolls in a chunky 2-pixel-stroke font, 8 rows tall. Each letter is a single solid colour: T red, E green, C blue, hyphen yellow, 1 cyan, G magenta. |
| 2 | Warp | A starfield flying out from the centre. Stars speed up and brighten as they go, leaving streak trails. |
| 3 | Bouncing balls | Red, green and blue balls under gravity with fading trails. The colours add where they cross. |
| 4 | Heartbeat | A red heart beating "lub-dub" |
| 5 | Twinkle | Random white and coloured sparkles that fade out |
| 6 | Colour cycle | Rainbow diagonals that swap direction, breathing through the fade levels |
| 7 | Wipes | Eight directions (across, down, both diagonals, and back), each with a dim leading edge and a white line ahead of the new colour |
| 8 | Box zoom | A bright square with a fading trail zooms out and in, then rainbow squares flow out and in |
| 9 | Spiral | A rainbow spiral winds in with a white head, holds, then unwinds outward |
| 10 | Radar | A colour-wheel fan opens out and closes in, then a green radar sweep with a fading trail and red blips that glow and fade |
| 11 | Plasma | Three moving sine waves mapped through the rainbow |
| 12 | 64 colours | Red, green and blue each follow their own wave, so all 64 colours turn up |
| 13 | Fire | Heat rises from a random hot row below the screen, then spreads and cools: red through orange and yellow to white |
| 14 | **Digital rain** | Matrix-style green rain. Heads are white-green and flicker white, and tails fade through the green levels. Columns and speeds are random. It runs longest, at about 9 s. |
| 15 | Message | A long message scrolling with rainbow bands running through it, ending on "I heart my TEC-1G" |
| 16 | Test: all white | Every LED on (R+G+B), all at full level, for power-draw checks |
| 17 | Test: all red | Every red LED at full level |
| 18 | Test: all green | Every green LED at full level |
| 19 | Test: all blue | Every blue LED at full level |
| 20 | Test: levels 0-3 | Columns in pairs at levels 0, 1, 2 and 3. The rows are white, red, green and blue, two rows each. |
| 21 | Test: row/col walk | A lit row walks down, then a lit column walks across, in white, red, green and then blue |
| 22 | Test: pixel walk | One pixel visits all 64 positions, in white, red, green and then blue |

"Full" means the brightest level the scan gives, the same as level 3 in the
lesson. Each row is still lit only 1/8 of the time, and each LED for
1533 T of every 1828 T row period.

The title letters and colours are the `TITDAT` stream near the end of the
source (pattern, colour pairs). To change the closing message, edit `MSG2`.
Upper and lower case both work, as do digits, space and `! - . : + = *`.
`@` gives a heart. If you change that message's length, set its duration in
`SCNTAB` to the number of columns × 4 / 32. Each character is its width
plus 1 column; a space is 3 columns.

## How it works (for the lesson)

- **Frame buffer:** one byte per pixel, `%00RRGGBB`, so each pixel holds 64 colours. Scenes only draw into this buffer.
- **Scan:** per row there are three slices of 3, 9 and 36 units (30 T each), the scheme from matrix-duty4. A level-1 pixel is lit in slice A only, level 2 in A and B, and level 3 in all three. That gives lit times of 112, 404 and 1533 T, about 7%, 26% and 100%, measured on the emulator. The rows are blanked before each colour change, as in the matrix-duty tests.
- **No dark gap for the conversion:** after a scene draws a frame, the next scan converts the frame buffer into bitplanes one row at a time. It does this inside the 36-unit wait of each row, padded so the timing matches. The planes are double-buffered and swap at the end of that scan.
- **Fades** don't touch the frame buffer. The scan just starts 1, 2 or 3 slices later, so every level drops by one. That one trick gives both the scene transitions and the breathing.
- **Timing:** every row takes exactly 1828 T, and a scan takes about 15,100 T, about 265 scans a second. Each animation step (a "tick") is 4 scans plus the scene's drawing time. The matrix is blank while a scene draws, which takes 0.4-2.6 ms depending on the scene, so the show runs at about 55-64 ticks a second.

## DIAG ROM integration notes

Findings from the DIAG 1.1 source (`ROMs/DIAGs/source` in MarkJelic/TEC-1G):

- The DIAG ROM is Craig Hart's, assembled with TASM (`-80 -b -fFF`) into a 16K image. The main code runs from $C300. Its RAM variables sit at $0800-$0985, the Pi/GLCD/SD buffers from $1000 to about $1700, and the stack at $3FFF and below. In the 16K image, $E1AA-$FFEB is free ($FF): about 7.7 KB.
- **Correction: `matrix_library.asm` is not the 8x8 display code.** It is the QWERTY matrix *keyboard* scanner (KEYSCAN, matscan, KEY2ASC). The Matrix keyboard test (`ks: call KEYSCAN`), the joystick test (`ms: call matscan`) and others use it, so it must stay. The old mono 8x8 demo that this replaces lives in `Diags_Main.asm`:
  - Code: `ex8` through `ex8Scan`, including `e8anim`, `scrollText` and the scan loop (about 224 bytes).
  - Data: `pacTable` in `Diags_Strings_Variables.asm` (56 bytes). The `ex8X`/`ex8Y` equates are in `Diags_includes.asm`, and the RAM variables `e8x8Buff`, `scBit` and `scByte` take 10 bytes.
  - Removing all of that frees about 280 bytes of ROM. Keep `barDly`, which other tests use.
- **Hook points.** Both tables call tests with a return address already pushed, so the demo's RET goes straight back:
  - `menuTable`: change `.dw ex8msg, ex8` to `.dw ex8msg, rgbDemo`. Then change the string `ex8msg` to something like `"RGB 8x8 Demo"`. Return lands at `menuRet`, which waits for the AD key to be released and beeps.
  - `burnTable`: change `.dw ex8msg, ex8` to `.dw ex8msg, rgbBurn`. The burn entry plays all 22 scenes once (about 2 minutes) and returns to the burn-in loop. A key press during burn-in also returns at once, although DIAG's own NMI-to-reset exit may get there first.
- **Simplest way in:** the source uses ASM80 syntax (EQU, DB, `$` hex) rather than TASM's, so don't paste it into the TASM build. Assemble it on its own for ROM:
  1. Set `DEMOORG EQU $E200`, which is just past the current end of code ($E1A9), and assemble with ASM80.
  2. Burn the bytes at ROM offset $2200.
  3. In the DIAG source, add `rgbDemo .equ 0E200h` and `rgbBurn .equ 0E203h`. A jump table at the start keeps those two addresses fixed.

  I test-built at $E200 and ran it on the emulator with that ROM area write-protected: it ran cleanly, with no writes to ROM, and the RAM test build is 4,965 bytes, so a ROM build at $E200 would end at $F564. It needs no MON3 or DIAG routines; it drives the LCD, 7-seg, keypad and matrix ports itself.
- **RAM:** `DEMORAM EQU $2000` uses $2000-$24FF (1,280 bytes). That is free in the DIAG (between its buffers and the stack) and under MON3 (user RAM). `DEMORAM` must be on a 256-byte boundary.
- **Stack:** it uses about 24 bytes of the caller's stack, plus the return address.
- **Saved and restored:** IX, IY and BC'/DE'/HL'. Interrupts are switched off while it runs and the previous state is put back on exit, because DIAG runs with EI and an IM1 stub. The 7-seg and matrix are blanked on exit.
- **Ports:** keypad DA on $03 bit 6 and key code on $00, both polled. LCD on $04/$84, using fixed 60 µs delays and no busy polling. 7-seg on $01/$02. Matrix on $05 (rows), $06 (red), $F8 (green) and $F9 (blue).

## Size

4,965 bytes of ROM, of which data is about 1.3 KB: font 253, title stream, scene table and names, LCD text, and the sine, angle and spiral tables. That is over the ~4 KB aim, but it fits easily in DIAG's 7.7 KB of free space (a ROM build at $E200 would end at $F564). The easiest savings, if you want them: drop an early scene such as warp or the 64-colour wave, shorten the scene names, or trim the font to only the characters you use.

## Tested on the emulator only, not on hardware

- The Z80 emulator checked:
  - RUN order 1-15 with wrap-around.
  - Every key: + and - (including presses made during a fade), GO hold and release, 0 restart, F RUN/STEP, and AD exit with SP restored.
  - The burn-in pass of all 22 scenes, and any key ending it.
  - No writes outside the RAM block and stack, and none into ROM in the $E200 build.
  - Row timing: every row 1828 T, in both the converting and the normal scans.
  - The light actually emitted per pixel, which gave the 7%/26%/100% ratios.
- Preview GIFs were rendered from the light the emulated scan actually produced, with a display gamma applied. Real LEDs will look different, especially the dim levels.
- Not yet seen on hardware:
  - Whether the matrix-off gap during drawing (0.4-2.6 ms in every 16-19 ms) shows as flicker. Fire, rain, radar, wipes, spiral and warp have the longest gaps.
  - Whether the fixed LCD delays are long enough for your LCD.
  - Whether the keypad's NMI (if your board routes DA to NMI) disturbs anything. The demo doesn't rely on it.
