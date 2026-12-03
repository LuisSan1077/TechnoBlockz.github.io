# TECHNO // BLOCKS

**Build a techno track, then play a 3D falling-block game locked to its beat.**

The drums play one-shot samples and the bass, acid and stab are synthesized live in the browser. The game runs on your track's tempo: pieces fall one row per beat, so the track you write sets the difficulty.

**[Play it live](https://luissan1077.github.io/TechnoBlockz.github.io/)** · works on desktop and phone · headphones recommended

![Studio: a drum-machine style 16-step sequencer with light-up step keys for kick, clap, hats, rim, bass, acid and stab](docs/studio.png)

## How it works

| Studio | Play |
|---|---|
| Lay down a loop on a **16-step grid** with eight instruments: kick, clap, hat, open hat, rim, bass, acid and stab. Pick a key and scale, set tempo and swing, chain patterns A to D into an arrangement, or start from a preset (Berlin Warehouse, Acid Rave, Minimal, Hard Techno). | Your loop becomes the game's soundtrack. **Pieces fall on the beat.** Each line you clear brings in the next layer of your track, and a minute with no lines drops one back out. Moving on the kick fills the **groove meter**, which multiplies your score. |

![Play: falling blocks over a 3D DJ booth, with an LCD score, the track's lineup of layers, the next pieces and the groove meter](docs/play.png)

## Product decisions

- **One loop, two modes.** The track you write *is* the game's music and its clock, so building and playing feel like one product instead of two features side by side.
- **The music is the progress bar.** Instead of a level number, the track itself grows as you play: clearing lines unlocks layers (kick → hats → clap → bass → acid…). Players hear how well they're doing.
- **Rhythm rewards, not just speed.** The groove multiplier pays off for moving in time, which is the core idea of the game, and gives skilled players a ceiling to chase.
- **Onboarding in four screens.** A first-run walkthrough explains the loop (build it, then play it; the beat is the clock; lines are instruments; move on the kick) and can be replayed from Instructions.
- **Built to share.** When a run ends, a **score card** shows your score, lines, level and the layers you reached. Copy or save it and post it, or jump straight back in.
- **Phone-first controls.** Big thumb-sized buttons for left, right, soft drop, hard drop and rotate, laid out under the board.
- **It looks like the gear it imitates.** The interface is styled as drum-machine hardware: every button is a key that sinks when you press it, a light shows what's switched on, numbers sit on small LCD screens, and the beatmaker's step keys are color-coded by beat. Each falling piece is a different piece of studio gear (light pads, fader ridges, speaker grilles, chrome plates), and clearing a line announces the instrument it brings in.

<img src="docs/mobile.png" alt="Phone layout: the board with touch keys underneath, and the studio stacked for a narrow screen" width="520">

## Built with

- **Web Audio API** for every instrument, scheduled with a look-ahead clock so the sequencer stays sample-accurate. Kick, clap, hats and rim play WAV one-shots from `sounds/`; bass, acid (a 24 dB/oct 303-style filter with a gated amp) and stab (detuned saws with a plucked filter) are synthesized from oscillators, filters and envelopes.
- **three.js** for the 3D stage behind the board.
- Vanilla JavaScript, HTML and CSS in a single file. No build step and no backend; it's hosted on GitHub Pages.

## Run it locally

Serve the folder with any static server (for example `npx serve .`) and open it in a browser. If you open `index.html` straight from disk, the browser blocks the drum samples, so the drums fall back to their synthesized versions.

To change a drum sound, replace its file in `sounds/` (`kick.wav`, `clap.wav`, `hat.wav`, `ohat.wav`, `rim.wav`) with any short mono or stereo WAV.

## Credits and privacy

- Fonts: Big Shoulders Display, Barlow, Barlow Condensed, VT323, Anton, Chakra Petch and Share Tech Mono, self-hosted under the SIL Open Font License 1.1 (`fonts/OFL.txt` and `fonts/OFL-*.txt`). three.js r128, self-hosted (MIT, `vendor/THREE-LICENSE.txt`).
- Drum samples in `sounds/` were synthesized for this project, and are free to reuse. Everything else is synthesized in the browser.
- Your song and your best score are saved only in this browser's local storage (`tb-song` and `tb-best`). No cookies, analytics or third-party requests.
