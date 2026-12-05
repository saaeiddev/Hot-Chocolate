# Hot Chocolate

**An experimental programming language for AI and game development.**

Created by **AMIR SAEID DEHGHAN**.

## Interactive playground

The repository includes a stylized 3D creator's room. Click the laptop to open a browser IDE, explore the syntax, and run real `.hotc` programs in the browser.

After the first successful GitHub Pages deployment, the site will be available at:

https://saaeiddev.github.io/Hot-Chocolate/

## Source bundle

The complete site and language source is in [playground-source.zip](./playground-source.zip). The Pages workflow extracts this bundle into the published site.

Included in the bundle:
- Three.js 3D room and interactive laptop-to-IDE camera transition
- Responsive Hot Chocolate code editor with syntax highlighting, examples and output console
- `runtime/hot_chocolate.py` — the actual Python interpreter used by the browser playground through Pyodide
- `.hotc` starter examples for language basics, AI, game logic and a combined AI/game example
- MIT license

## Run the interpreter locally

Requires Python 3.10+ and only the Python standard library:

```bash
python runtime/hot_chocolate.py run examples/hello_world.hotc
python runtime/hot_chocolate.py run examples/ai_experiment.hotc
python runtime/hot_chocolate.py run examples/game_scene.hotc
python runtime/hot_chocolate.py repl
```

To run the website locally, extract `playground-source.zip`, serve its contents over HTTP (for example, `python -m http.server 8000`), then visit `http://localhost:8000`.

The browser playground loads Pyodide and the interpreter source on the first Run action. An internet connection is required to fetch Pyodide and Three.js from their CDNs.

## Current scope

Hot Chocolate 0.1.0 is an educational interpreted-language MVP. It includes variables, functions, conditionals, `while`, lists, arithmetic, and three modules:
- `ai`: tensor-like nested lists, dot product, ReLU, Sigmoid, Softmax, MSE, linear regression training and prediction.
- `game`: 2D/3D vectors, worlds, entities, velocity, movement, simulation ticks and JSON snapshots.
- `math`: common math functions and `pi`.

The game module provides game logic and lightweight simulation; it is not itself a 3D game engine. The 3D room is the interactive introduction to the language.

## License

MIT. See the license included in the source bundle.
