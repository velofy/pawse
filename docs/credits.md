# Credits and licences

Pawse is MIT licensed. This page gives the attribution for the bundled pomeranian footage and the licences of the icon, 3D dog, sounds and three.js.

## Pawse

Pawse is released under the MIT licence. See https://github.com/velofy/pawse/blob/main/LICENSE.

## Bundled real-dog clips

`idle.mp4`, `happy.mp4` and `sad.mp4` in `src-tauri/clips/` are derived from:

- Source video: "4K Free Stock Footage - Cute Fluffy Pomeranian Spitz Sitting Indoors | Adorable Pet Dog B-Roll" by **Free Stock Footage**, https://www.youtube.com/watch?v=EqsuyFGD_dw
- Licence: Creative Commons Attribution (CC BY), as declared on YouTube.
- Modifications: cropped tight around the dog, background removed with rembg (ISNet), repacked as packed-alpha H.264 (colour left, alpha matte right), and split into three behaviour segments (calm sit, alert, head-down).

The pipeline that produced them is `scripts/matte.py` and `scripts/pack-clips.sh`. The clips are not shown on this site because they are packed-alpha video and not viewable as ordinary images.

## Everything else

- App icon: original SVG in `src-tauri/icons/source.svg`, MIT, from the repository. The icon image on the overview page is that icon.
- 3D dog: procedural three.js code in `ui/dog.js`, MIT, no model files.
- Sounds: synthesized at runtime with WebAudio, no audio files.
- three.js in `ui/vendor/`: MIT, copyright the three.js authors.

The full statement is in https://github.com/velofy/pawse/blob/main/ASSETS.md.
