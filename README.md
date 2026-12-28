# SANGUINE

You are one white blood cell. **Reach the heart before it stops.**

![Red cells and a yellow sickle cell ahead in a violet vessel](docs/play.png)

Everything on screen is text characters, everything is blood, and every line of the game is written
in [Blood](https://github.com/anomalyco/blood). It opens a window of its own and draws every
character itself, so it needs no terminal, no font and no library, on Linux, macOS or Windows.

## Play

Take the file for your system from the [latest release](../../releases/latest):

| | |
|---|---|
| **Windows** 10, 11 | `sanguine-windows-x64.exe`: double-click it. If SmartScreen stops it, *More info*, *Run anyway* |
| **macOS** on Apple silicon | `sanguine-macos-arm64.zip`: unzip, then right-click *Sanguine*, *Open*. If macOS refuses, allow it in *System Settings*, *Privacy & Security* |
| **Linux** x64, arm64 | `sanguine-linux-x64` or `-arm64`: `chmod +x` it and run it. Any desktop, X11 or Wayland |

The game is not signed, which is why Windows and macOS ask. To build it yourself, with
[Blood](https://github.com/anomalyco/blood) installed:

    blood build -o sanguine
    ./sanguine            # --window: not the whole screen, --mute: no sound

## Options

Press **O**, or click *Options* on the title or while paused. The game remembers what you choose.

| | |
|---|---|
| Character size | from 3 x 6 pixels up. *Automatic* suits the screen, and makes characters larger on a slow computer. `+` and `-` change it while you play |
| Volume | M turns the sound off and on at any time |
| Brightness | of the vessels and everything in them |
| Screen shake | full, half or off |
| Full screen | or press F11 |

## Colours

| | |
|---|---|
| **White** | you, and the trail of lights that shows the way |
| **Red** | red cells: oxygen, grab them |
| **Cyan** | help: platelets, your shields, the way through a web |
| **Yellow, green, magenta, orange** | enemies, each with a pointer over it: shoot |

| | |
|---|---|
| Mouse, or WASD / arrows | steer and aim |
| Click or Space | fire an antibody; hold to keep firing |
| Right click, Shift or E | surge: dash through anything, unhurt |
| F or middle click | storm, when charged |
| 1 2 3 or click | choose a difficulty or a mutation |
| P, O, M, Esc | hold your breath, options, sound, leave |

## How it works

- Your oxygen always drains. **Red cells** refill it. Run out and the heart stops.
- **Play on the beat.** The ring around your aim closes on every heartbeat. A fresh click as it
  shuts sends a piercing shot worth far more.
- **Enemies hatch from the walls** once you can see them, in wheels, corkscrews, shears and nests.
  Some let you pass and come up from behind: an arrow at the screen's edge shows the side.
- **The vessel forks.** Lean toward a branch and the blood takes you in: one is full of oxygen, the
  other has shields with hunters around them. In the rapids you go half as fast again.
- **Platelets** become shields. **Fibrin webs** block the vessel: go through the hole.
- After each vessel you divide, and keep one of three mutations.
- The Embolus blocks the heart. Its mouth opens on the beat.

Your rank at the end is a blood type. O- is the rarest.

## Inside

    src/
      main.blood             the loop: hands in, picture out
      math.blood             vectors and easing
      keep.blood             remembers your options and best score
      game/
        game.blood           the rules: enemies, shots, forks, scoring, the boss
        vessel.blood         the shape of the vessels and where they fork
        body.blood           every creature, as a shape a ray can hit
      picture/
        render.blood         traces eight rays per character, on every core
        glyph.blood          picks the character whose shape best fits what they saw
        typeface.blood       the font: ninety-five characters as pen strokes
        screen.blood         turns characters into pixels
        glass.blood          the blood on the lens
        hud.blood            gauges, menus, signs and lettering
        menu.blood           the options menu
        frame.blood          puts one frame together from all of these
      window/
        window.blood         one window, the same to the game on every system
        x11.blood            Linux: the X11 protocol, straight down its socket
        win32.blood          Windows: user32 and gdi32
        appkit.blood         macOS: messages to AppKit
      sound/
        sound.blood          synthesizes every sound, and plays it on each system
    tools/
      lab.blood              plays the game by itself, to measure and film it
    docs/                    pictures for this page

On Linux, sound goes to `pacat`, `pw-cat` or `aplay`, and the game is silent if there is none. The
lab answers questions about the game's balance:

    blood run --release sanguine.lab.main -- balance 24
    blood run --release sanguine.lab.main -- pace 1        # how busy each vessel is
