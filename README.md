# TPS demo — public assets

Public asset library for `tps-demo-mobile`. Only art ships here; **no source code**.

The game streams these files at runtime (first tap on a skin downloads it once,
then it is cached locally in `user://skins/`).

## Layout

| Path | Size | Used by |
| --- | --- | --- |
| `characters/alicia.glb` | 7.6 MB | anime female skin (ALICIA) |
| `characters/malec.glb`  | 7.9 MB | anime male skin (MALEC), VRoid AvatarSample_C |

Raw URLs:

```
https://raw.githubusercontent.com/viktoughman-gif/tps-demo-assets/main/characters/alicia.glb
https://raw.githubusercontent.com/viktoughman-gif/tps-demo-assets/main/characters/malec.glb
```

`malec.glb` is a texture-compressed repack of VRoid's official `AvatarSample_C`
(released by pixiv under VRoid's sample-model terms); the original 20 MB png
sheets were resized to 1024px and re-encoded.

## Adding a model

```bash
git add characters/<name>.glb
git commit -m "character: <name>"
git push origin main
```
