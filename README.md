# IDA Pro Docker

## Published Images

| Variant | Tag | Description |
|---|---|---|
| **Headless** | `:9.4` (or `:latest`) | Headless CLI runtime (`idat`, `idalib`), IDAPython, Node.js 26 LTS, and uv. No X11/GL dependencies. |
| **GUI** | `:9.4-gui` (or `:latest-gui`, `:gui`) | Includes X11 and OpenGL libraries needed to run the `ida` desktop GUI over an X server. |

## Quick Usage

### Headless (`idat` / idalib)

```bash
docker run --rm -it \
  -v "$PWD/work:/work" \
  -v ida-state:/home/ninja/.idapro \
  ghcr.io/theunknownzoo/ida-pro:9.4 idat -A -B /work/sample.bin
```

### GUI (via X11)

```bash
docker run --rm -it \
  -e DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -v ida-state:/home/ninja/.idapro \
  ghcr.io/theunknownzoo/ida-pro:9.4-gui ida /work/sample.bin
```
