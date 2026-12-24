BUBBLE STAR - FIRST TEST PACK

This pack converts the approved AI-generated concept sheet into simplified
pixel sprites. It is a first test pack, not a hand-drawn finished animation set.

WHAT TO UPLOAD
Use the seven .bin files inside art/ for the existing multi-state player.
Do not upload the whole ZIP, poses/, preview/, or this README to the Pico.
Keep your working main.py with its ST7735 fixes. This pack does not replace it.

1. Back up the Pico's current art folder to your Mac first.
2. Unzip this pack on your Mac.
3. In Thonny, stop the running program and open the Pico's /art folder.
4. Copy the seven files from this pack's art folder into Pico /art, replacing
   the old files with the same names. This assumes your modified loader uses
   filename = '/art/' + filename, as configured earlier in this project.
5. Restart the Pico. Close Thonny before starting the Mac watcher.

FILENAMES AND BEHAVIORS
character_anim.bin  Idle -> blink -> bounce (loop)
hangry_anim.bin     Hungry expression (three repeated frames)
eating_anim.bin     Idle -> eating -> eating
crying_anim.bin     Hungry/sad expression (placeholder; no tears yet)
get-up_anim.bin     Hungry -> bounce -> idle
grow_anim.bin       Idle -> bounce -> full
chonk_anim.bin      Full expression (three repeated frames)

Each behavior file is 98,304 bytes (3 frames). Total: 688,128 bytes.
The existing player controls frame rate; at 8 FPS each three-frame sequence
takes 0.375 seconds. Timing can be refined after the screen test.

INDIVIDUAL POSES
poses/ contains idle.bin, blink.bin, bounce.bin, hungry.bin, eating.bin,
and full.bin. Each contains ONE complete 128x128 frame (32,768 bytes).
These are optional source poses, not additional required player files.

FORMAT
128x128 pixels, RGB565, big-endian (high byte first), row-major top to bottom.
No header or palette. Black background. Artwork is simplified on a 32x32
logical canvas, enlarged 3x and centered on the display frame.
RGB red encodes as F8 00. RGB blue encodes as 00 1F.
No bar.bin is included; the player's optional missing-bar warning is expected.

VERIFICATION AND LIMITS
All files were checked for size, frame boundaries and RGB565 round-trip
accuracy. Byte order was checked with known red and blue values.
No physical display test has been performed, and your current local main.py
was not available for inspection. Format was verified against the original
project's 128x128 big-endian RGB565 animation loader.
Some frames repeat. Poses were extracted from a concept sheet and can differ
slightly in outline between frames. The purpose is to test the new character
on your working display before investing time in polished animations.

If colors are wrong or filenames are not found, keep the existing driver
and share your current main.py so the pack can be matched to that version.
