# Sanyo MBC-555 emulator

The Sanyo MBC-550/555 (1983/84) in your browser. It is an MS-DOS computer with an 8088 that is not quite IBM-compatible: it has its own video, keyboard and floppy hardware. This emulator is plain JavaScript, without a build step or dependencies.

[![The emulator starts MS-DOS 2.11](msdos.gif)](https://companje.github.io/Sanyo-MBC-555-Emulator/emulator/index.html?disk=../disks/msdos211.img&title=MS-DOS%202.11)

This is a recording. **[Start MS-DOS 2.11 in the emulator](https://companje.github.io/Sanyo-MBC-555-Emulator/emulator/index.html?disk=../disks/msdos211.img&title=MS-DOS%202.11)** for the real thing. There is more about the Sanyo on [companje.nl/sanyo](https://companje.nl/sanyo).

## Run it yourself

The files have to come from a web server, for example:

    python3 -m http.server

Then open http://localhost:8000.

## On your own page

Copy the `emulator` folder to your site and add this at the end of the page:

```html
<script src="emulator/embed.js"></script>
```

A link to a disk image now opens the emulator below the link, and an image with a disk becomes a small running screen:

```html
<a href="disks/snake.img">Run SNAKE</a>
<img data-disk="disks/snake.img" alt="SNAKE" width="240">
```

The disks have to be on the same site as the page. Small screens only run while they are in view, so a page can have many of them.

### Disks that need MS-DOS

Name a disk with MS-DOS on the script tag, and tell after the disk what to start:

```html
<script src="emulator/embed.js" data-dos="disks/msdos211.img"></script>
```

| Link | What it does |
| --- | --- |
| `game.img?run=GAME` | boots MS-DOS with the disk in drive B: and types `GAME` |
| `game.img?basic=GAME` | the same, and runs `GAME.BAS` in BASIC (needs `BASIC` on the MS-DOS disk) |
| `game.hfe?swap=GAME` | boots MS-DOS, puts the disk in drive A: and types `GAME` |

## Disk images

- `.img`: raw sectors, 160, 180, 320 or 360 KB
- `.hfe`: HxC/Gotek images, including odd sector IDs, CRC errors and raw track data, which some copy protections check

You can also drop a disk image on the screen. Hold Shift to put it in drive B:. Changes to a disk are lost when you close the page.

Included in `disks`:

| Disk | |
| --- | --- |
| `msdos211.img` | MS-DOS 2.11 with DEBUG, EDLIN and BASIC. Press Enter twice for the date and the time |
| `msdos125.img` | MS-DOS 1.25, starts in Sanyo BASIC 1.32. Try `PRINT "HELLO"`, or `SYSTEM` to go to MS-DOS |
| `snake.img` | the snake game I wrote in 1996, ported to the Sanyo. Space to start, W A S D to steer |
| the others | my experiments in 8088 assembly |

## Keyboard

- F1–F5 are PF1–PF5, Shift+F1–F5 are PF6–PF10
- Ctrl+C, Pause or § is Break
- A phone or tablet gets keys below the screen

## What it emulates

The 8088, the WD1793 floppy controller, the 8259 interrupt controller, the 8253 timer, the 8251 for keyboard and speaker, the 8255, the 6845 and the three colour planes, with 256 KB of memory and the original boot ROM.

Not included: the 8087, serial port, printer and joystick. Timing is approximate.

| File | |
| --- | --- |
| `emulator/cpu8088.js` | the processor |
| `emulator/mbc555.js` | the machine around it |
| `emulator/disk.js` | disk images |
| `emulator/ui.js` | screen, keyboard and sound in the browser |
| `emulator/index.html` | one emulator with its buttons |
| `emulator/embed.js` | puts emulators on a page |

## Credits

- Made by Rick Companje, with code written by Claude (AI).
- Hardware details from the [MAME mbc55x driver](https://github.com/mamedev/mame/blob/master/src/mame/sanyo/mbc55x.cpp) and [John Elliott's notes](https://www.seasip.info/VintagePC/sanyo.html).
- The drive noise is cut from recordings of my own Sanyo.

## License

[MIT](LICENSE), for the code of the emulator. It does not cover the boot ROM (`mbc55x-v120.rom`, by Sanyo) and the software on the MS-DOS disks (by Microsoft and Sanyo).
