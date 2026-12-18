# Ricochet Ninja

<p align="center">
  <img src="media/cover_web.jpg" alt="Ricochet Ninja cover art by Danmakuman" width="420">
</p>

<p align="center"><b>THROW UP. THROW DOWN. BOUNCE YOUR SHURIKEN!</b></p>

**Ricochet Ninja** is a free homebrew action-puzzle game for the **MSX2** and **MSX2+**. The Black Ninja and his demons have seized the five worlds, and only one hero can stop them: the red Ricochet Ninja!

You have only **one shuriken**: throw it, let it bounce off walls, floors and ceilings, slice through several enemies in one throw, then go and get it back before they get you!

<p align="center">
  <img src="media/gameplay.gif" alt="Ricochet Ninja gameplay" width="512">
</p>

## ▶ Play in your browser

No download needed: play it right now in the [WebMSX](https://webmsx.org/) emulator.

### [▶ PLAY RICOCHET NINJA IN YOUR BROWSER](https://webmsx.org/?MACHINE=MSX2P&ROM=https://raw.githubusercontent.com/pacocyborg/Ricochet_Ninja_MSX2/main/rom/ricochet_ninja.rom&ROM_FORMAT=ASCII16)

## Download

| File | Description |
|---|---|
| [ricochet_ninja.rom](rom/ricochet_ninja.rom) | The game ROM (128 KB, ASCII16) |
| [Manual (booklet PDF)](manual/ricochet_ninja_manual.pdf) | Instruction booklet, Game Boy style |
| [Manual (print, US Letter)](manual/ricochet_ninja_manual_print.pdf) | Print version for US Letter paper |
| [Manual (print, A4)](manual/ricochet_ninja_manual_print_a4.pdf) | Print version for A4 paper |

You can also get the ROM and the manual from the [**Releases**](../../releases) page.

## Trailer

Watch the trailer: [ricochet_ninja_trailer.mp4](media/ricochet_ninja_trailer.mp4) (59 s, 720p).

## Features

- Single-screen action-puzzle game: each stage is one screen with several floors.
- **One shuriken** that ricochets off walls, floors and the ceiling and cuts through every enemy in its path. After a few bounces it drops, and you must walk over it (or catch it in the air) to pick it up. Until then, you are unarmed!
- **Throw diagonally up or down** by holding UP or DOWN while throwing, to hit enemies on the floors above or below you.
- **Combos**: every extra enemy hit by the same throw doubles the points. **BACKSTAB** enemies from behind for double points, and score a **STYLE HIT!** with a diagonal throw that defeats 2 enemies at least one floor above you.
- **SUPER shuriken** power-up: defeat 3 enemies with one throw and grab the item for a faster, wider shuriken with more bounces and double damage to bosses.
- **Heart** pickup in boss fights: backstab one of the boss's helpers to drop a heart that restores energy.
- **5 worlds**, 3 stages plus a boss each: **20 stages** and **5 bosses** (Red Oni, Blue Oni, the crow Tengu, Yurei and the Black Ninja).
- The tricky **monkey ninja** hops between floors in the stage before each boss.
- A **RANK CHECK** before each boss turns your backstabs, style hits and time bonus into energy for the fight.
- **FM (MSX-MUSIC) + PSG sound, auto-detected**: with MSX-MUSIC the music plays in FM, otherwise on the PSG.
- **TOP 5 hi-scores** with 3-letter initials (kept while the MSX stays on, reset at power off).
- **DEMO PLAY** attract mode after about 10 seconds on the title screen.

## Controls

| Action | Keyboard | Joystick |
|---|---|---|
| Walk left / right (air control too) | Cursor LEFT / RIGHT | LEFT / RIGHT |
| Throw the shuriken straight ahead | SPACE | Button A |
| Throw diagonally up (UP also jumps) | UP + SPACE | UP + Button A |
| Throw diagonally down | DOWN + SPACE | DOWN + Button A |
| Jump (UP also jumps) | M or GRAPH | Button B |
| Start, skip text screens, continue | SPACE | Button A |

The title screen reminds you: `A/SPACE:THROW  B/M:JUMP`

## How to run it

**Requirements:** MSX2 or MSX2+ (it does not run on MSX1). The game is a 128 KB MegaROM with mapper type **ASCII16**. 60 Hz is recommended.

**Real hardware**
- Copy `ricochet_ninja.rom` to the SD / CompactFlash card of a **MegaFlashROM SCC+ SD** or another flash cartridge that loads ROMs from its menu, and pick it in the menu. If the loader detects the mapper automatically, nothing needs to be set; otherwise choose ASCII16.
- From MSX-DOS you can write it to the flash with OPFX (or the cartridge's own tool); choose ASCII16 if it asks for the mapper.
- A cartridge burned with a ROM programmer also works (128 KB flash or larger).

**Emulator (openMSX)**
- Load `ricochet_ninja.rom` as an ASCII16 cartridge on an MSX2 or MSX2+ machine, for example:

```
openmsx -machine C-BIOS_MSX2+ -carta ricochet_ninja.rom -romtype ASCII16
```

**Browser**
- Use the [WebMSX link](https://webmsx.org/?MACHINE=MSX2P&ROM=https://raw.githubusercontent.com/pacocyborg/Ricochet_Ninja_MSX2/main/rom/ricochet_ninja.rom&ROM_FORMAT=ASCII16) above.

## Screenshots

| STYLE HIT! on the upper floors | SUPER shuriken |
|---|---|
| <img src="media/screenshot_style_hit.png" alt="STYLE HIT with a diagonal throw" width="384"> | <img src="media/screenshot_super.png" alt="SUPER shuriken power-up" width="384"> |
| **The crow Tengu boss (World 3)** | **The monkey ninja (stage 1-3)** |
| <img src="media/screenshot_tengu_boss.png" alt="Boss fight against the Tengu" width="384"> | <img src="media/screenshot_monkey_ninja.png" alt="The monkey ninja in stage 1-3" width="384"> |

## Manual

The English instruction booklet explains the controls, items, enemies, bosses, scoring, hi-scores and the demo.

- [Booklet PDF](manual/ricochet_ninja_manual.pdf) · [Print, US Letter](manual/ricochet_ninja_manual_print.pdf) · [Print, A4](manual/ricochet_ninja_manual_print_a4.pdf)

<a href="manual/ricochet_ninja_manual.pdf"><img src="manual/manual_preview.png" alt="Ricochet Ninja manual preview" width="760"></a>

## Credits

**DEVELOPED BY PACOCYBORG**

**ART BY DANMAKUMAN**

## License

Ricochet Ninja is **freeware**: free to play and share.
