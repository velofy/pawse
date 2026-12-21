# Custom dog

Replace the bundled pomeranian with your own dog by packing three transparent clips and dropping them in Pawse's config folder, or switch to the 3D dog.

## How the dog is drawn

Pawse has two dog engines.

- **Real dog**: three packed-alpha H.264 clips, `idle.mp4` (loops during the break), `happy.mp4` (you answered yes) and `sad.mp4` (you answered not really). Colour sits on the left half of each frame and the alpha matte on the right; a WebGL shader in `ui/videodog.js` recombines them. This approach was chosen because it behaves the same in the macOS and Windows webviews.
- **3D dog**: a procedural dog built from three.js primitives in `ui/dog.js`, with no model files. Coat colour, name and hearts apply here.

The **Style** setting picks between them; see [Using Pawse](using-pawse.md).

## Use your own dog

Pawse looks for the three clips first in `dogclips/` inside its [config folder](configuration.md). The user clips are used only if all three files are present; otherwise the bundled set is used.

1. Film your dog against a plainish background at 1080p: a calm sitting take, an excited take, a head-tilt take.
2. Extract frames, matte them, and pack each clip. The exact commands are in the header of `scripts/pack-clips.sh` in the repository. They use `ffmpeg`, and `rembg` with `onnxruntime` and `pillow` through `scripts/matte.py`.
3. Copy `idle.mp4`, `happy.mp4` and `sad.mp4` into:
   - macOS: `~/Library/Application Support/com.anishfyi.pawse/dogclips/`
   - Windows: `%APPDATA%\com.anishfyi.pawse\dogclips\`

The packing steps from the script header, for reference:

```sh
ffmpeg -i mydog.mp4 -vf "crop=...,scale=1266:900" f/%04d.png
pip install rembg onnxruntime pillow
python scripts/matte.py isnet-general-use f matted
scripts/pack-clips.sh matted idle.mp4 1 195 --pingpong
scripts/pack-clips.sh matted happy.mp4 200 90
scripts/pack-clips.sh matted sad.mp4 300 75
```

Frame ranges and the crop are examples from the bundled clips; adjust them to your footage. Start a break with **Try a break now** to check the result.

## Rights to your footage

Bundled clips come from a CC BY video and carry an attribution requirement; your own footage has whatever rights you hold. See [Credits and licences](credits.md).
