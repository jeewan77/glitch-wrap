# GLITCH WARP

An interactive, neon particle-warp toy that runs in the browser. Thousands of glowing particles rush toward you in four modes, with glitch cuts and synthesized sound effects, in the style of a VJ visualizer.

**Live demo:** `https://<your-username>.github.io/glitch-warp/`

## Features

- **Four modes:** tunnel, vortex, rings and grid
- **Steer:** move the mouse or your finger and the scene bends toward it
- **Warp:** press and hold to stretch particles into speed lines
- **Glitch cuts:** screen tearing, colour split and flash
- **Auto cut:** switches scene about every 1.5 seconds
- **Sound:** whooshes and glitch blips made with the Web Audio API (off by default)
- Works on desktop and mobile, with no dependencies

## Controls

| Input | Action |
|---|---|
| Move mouse / drag finger | Steer the tunnel |
| Hold click / press and hold | Warp speed |
| `1` `2` `3` `4` | Switch mode |
| `Space` or **GLITCH** button | Trigger a glitch |
| `A` or **AUTO CUT** button | Toggle auto scene switching |
| `M` or **SOUND** button | Toggle sound |

Browsers block audio until you interact with the page, so turn sound on after your first click or tap.

## Run it locally

No build step is needed. Download `index.html` and open it in any modern browser.

```bash
# or serve it locally
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy on GitHub Pages

1. Put `index.html` in the root of a public repository.
2. Go to **Settings → Pages**.
3. Set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then save.
4. Your site goes live at `https://<your-username>.github.io/<repo-name>/`.

## How it works

- A single self-contained HTML file with inline CSS and JavaScript
- Particles are projected from 3D positions onto a 2D canvas
- Glitches copy random horizontal strips of the canvas onto itself, offset sideways
- Sound uses oscillators from the Web Audio API

## License

MIT. Use it, change it and share it freely.
