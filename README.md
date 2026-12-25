# Weltenflug

![A market with stalls and lanterns between snowy log houses](.github/media/market.jpg)

**A hundred seconds above a frozen valley.**

Weltenflug is a camera flight made with the engine [Skald](https://github.com/skaldengine/skald): along a frozen river, through a village on market day, past a dragon and up to a castle under the northern lights, with 31 people going their ways below. There is nothing to play. It shows what the engine draws in a large landscape, and serves as a measure of its speed.

| | |
|---|---|
| ![The dragon flies above the valley](.github/media/tal.jpg) | ![The castle at night under the northern lights](.github/media/burg.jpg) |
| ![The way to the castle between two banners](.github/media/tor.jpg) | ![The frozen river and a bridge](.github/media/fluss.jpg) |

All pictures are taken from the running game.

## Watch it

**Without anything else, on Windows:** download both parts of the finished program, [1 of 2](https://github.com/skaldengine/skald/releases/download/v0.0.1/skald-weltenflug-1of2.zip) and [2 of 2](https://github.com/skaldengine/skald/releases/download/v0.0.1/skald-weltenflug-2of2.zip) (2.7 GB together), unpack them into the same folder and start the program. It is the flight as built with Skald 0.0.1.

**From this repository**, to change it:

1. Get [Skald 0.2.1](https://github.com/skaldengine/skald/releases/tag/v0.2.1), unpack it and add its folder to your `PATH`. Skald is an early alpha for Windows and needs a graphics card with mesh shaders and ray tracing: GeForce RTX 20, Radeon RX 6000, Intel Arc A or newer. So far it has only been tried on an Intel Arc A750. `skald doctor` says whether your computer can run it.
2. Clone this repository and fetch the models, textures and sounds. They are too large for Git, so they are in a release of the engine. The script needs Python 3.11 or newer, downloads 3.2 GB and unpacks the 4.8 GB this game uses:

   ```sh
   git clone https://github.com/skaldengine/weltenflug
   cd weltenflug
   python art/assets.py
   ```
3. Start. The first time the engine prepares the models, which takes a few minutes and space in `cache/`:

   ```sh
   skald play
   ```

## Change it

```sh
skald dev      # every saved file appears in the running game
skald edit     # or work in the editor
skald play --no-vsync --bench 88    # measure the whole flight
skald check                         # is every file valid?
```

| Look at | To see |
|---|---|
| [`scripts/weltenflug.luau`](scripts/weltenflug.luau) | The few lines that start the parts: people, giants, houses, sky |
| [`scripts/weltenflug/`](scripts/weltenflug) | People with rounds of their own |
| [`cutscenes/flug.toml`](cutscenes/flug.toml) | The flight of the camera |
| [`scenes/schau.toml`](scenes/schau.toml) | A second scene, to look at the figures alone |

File names and comments are German. The [table of German words](https://github.com/skaldengine/skald/blob/main/docs/en/getting-started.md#german-words-you-will-meet) helps. [AGENTS.md](AGENTS.md) has the way to work for coding agents, `skald docs` the whole manual.

### How the models were made

The programs in `art/` make most of them. You do not have to run them. They need Python 3.11 or newer with `numpy`, `scipy` and `pillow`.

| Program | Makes |
|---|---|
| `art/tal.py` | The valley, the frozen river, the mountains and the height map |
| `art/dorf.py`, `art/markt.py`, `art/deko.py`, `art/burg.py` | Village, market, props, castle |
| `art/pflanzen.py` | Trees and bushes |
| `art/textures.py`, `art/klang.py` | Texture sets, sounds |
| `art/welt.py` | The scene: where everything stands |
| `art/trailer.py` | A trailer from films of the flight |

Two things come from elsewhere. The arena on the hill, the sword, the fire, the rocks and the people are those of [Winterwacht](https://github.com/skaldengine/winterwacht), and `art/vorlage/` holds its scene, because `art/welt.py` builds the temple from it. The dragon was modelled in Blender for Skald, `art/drache.py` only converts it.

## Sources and licences

[Apache License 2.0](LICENSE), for the code, the texts and all models, textures and sounds. Nothing was taken from others.
