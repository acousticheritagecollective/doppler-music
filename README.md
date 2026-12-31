# Doppler Music

A sonic compositional framework by Ɇ₥łⱠłØ ₥₳ⱤӾ, (p)2026.

Compose with speakers tied to motors. They spin like propellers or race along belts between poles, in a brutalist concrete yard of 100 × 100 m. What you hear is the pitch bending as each one flies past, bounces off the walls or disappears behind a block.

**Live:** [acousticheritagecollective.org/dopplermusic](https://acousticheritagecollective.org/dopplermusic/) · Use headphones: the sound is binaural.

![Doppler Music menu](screenshots/menu.jpg)

## How it works

| Mode | What it does |
|---|---|
| **Composer empty** | Start a piece in an empty yard |
| **Random** | Start from a random piece: tuned, collision-free and fully editable |
| **Composer open session** | Continue a session saved on your computer |
| **Open show** | Listen to a piece a composer sent you |

### Composer

![Composer](screenshots/composer.jpg)

Right-click the map to place:

- **1 pole doppler**: a motor on a pole spins a speaker at the end of a rope.
- **2 pole doppler**: a belt between two poles carries the speaker back and forth.
- **Multi-pole doppler**: a belt runs a closed circuit of up to 16 poles.
- **Concrete walls and blocks**: they reflect and block the sound.
- **Listener position or area**: a fixed point, or a zone to walk in.

On belts, the speaker can hang from a **rope**, which swings and whips at every turn, or be **belt-fixed**, which follows the belt exactly for a clean, steady doppler. Random uses both.

You set the speed, direction and spin-up of each motor; the wave, frequency, level and rope length of each speaker; the height and spotlight of each pole; and the light, fog, walls, roof, temperature and humidity of the space.

Two master faders act on everything at once: **Voltage** (every motor, from stopped to double speed) and **Frequency** (every speaker, ±24 semitones).

**New** and **Random** in the top bar swap the whole piece at any time; Undo brings the previous one back. On the map, belt-fixed speakers sit on a white plate.

**TEST** plays the piece while you edit it, with the emitted and heard frequency of each speaker.

### Show

![Show](screenshots/show.jpg)

**SHOW** turns the map into a first-person space. **Export show** saves a file that listeners open with **Open show**.

| Random: golden | Random: acid | Random: sodium |
|---|---|---|
| ![](screenshots/random-golden.jpg) | ![](screenshots/random-acid.jpg) | ![](screenshots/random-sodium.jpg) |

## Controls

| Composer | |
|---|---|
| Right-click (long press on touch) | Add, or options for an object |
| Drag / wheel | Move objects or the map / zoom |
| Shift + drag a pole | Move the whole system |
| Alt while dragging | No snapping |
| Space | TEST on or off |
| Arrows, Q, E during TEST | Walk, turn your head |
| Ctrl/Cmd + Z, D, S | Undo, duplicate, save session |

| Show | |
|---|---|
| Mouse | Look |
| WASD or arrows, Shift | Walk, run |
| Q, E | Turn your head |
| F, Esc | Full screen, exit |

## The physics

The doppler is not a pitch effect. For every path, the engine solves when the sound now reaching the listener left the speaker, and reads the oscillator at that moment. The frequency shift follows from there.

- **Motion**: conical pendulum for the propellers; a hanging mass with drag for the ropes on belts, or a rigid mount on the belt itself. Slow motors let the rope hang, fast ones lift it.
- **Reflections**: first and second order image sources, each with its own doppler. Tabulated absorption for rough concrete, scattering 0.01.
- **Occlusion**: diffraction over and around each block (Maekawa / Kurze-Anderson), in four frequency bands.
- **Air**: absorption by ISO 9613-1. Speed of sound from the temperature.
- **Reverberation**: a feedback delay network tuned to the Eyring RT60 of the yard.
- **Binaural**: a spherical head model (Woodworth, Brown-Duda).

**Limits:** speed is capped at Mach 0.85. The head is a mathematical model, not a measured HRTF, so left and right are clearer than front and back. It is an instrument, not a certified acoustic simulator.

## Run it

Everything is in `index.html`. There is no build step. Upload it to any web host, or serve it locally:

```bash
git clone https://github.com/acousticheritagecollective/doppler-music.git
cd doppler-music
python3 -m http.server 8000
```

Open `http://localhost:8000` in a current desktop browser with WebGL 2. An internet connection is needed to load three.js and the fonts.

```
├── index.html      # The whole app
├── ahc.ico         # Tab icon
├── examples/       # The same piece as a session and as a show
└── screenshots/
```

Sessions and shows are plain JSON files. Nothing is uploaded: your pieces stay on your computer.

## Built with

JavaScript, [three.js](https://threejs.org/) and the [Web Audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API) (AudioWorklet). Concrete textures are generated in code. Type: Anybody, Barlow Semi Condensed and Noto Sans, from Google Fonts.

## Credits

Ɇ₥łⱠłØ ₥₳ⱤӾ, [The Acoustic Heritage Collective](https://acousticheritagecollective.org/).

## License

[MIT](LICENSE) for the code. The names and logos of Doppler Music and The Acoustic Heritage Collective are not included.
