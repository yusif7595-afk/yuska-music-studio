YUSKA MUSIC STUDIO — BETA

Files:
- index.html: the Studio website (static, client-side)
- Open index.html in a modern browser while connected to the internet.
- JSZip is loaded from jsDelivr CDN. Audio and pack data are processed locally in the browser; they are not uploaded by this page.

Features:
- Create a Song Pack with a name and pack ID.
- Add multiple OGG tracks.
- Edit track titles and artist names; remove tracks.
- Add a PNG pack icon.
- Export a combined Song Pack .mcaddon (Behavior Pack + Resource Pack).
- Re-open a previously exported Studio-format .mcaddon and edit its catalog.

Limits:
- OGG is the supported audio input format.
- This is a beta generator and has not yet been validated in Minecraft 1.26.70 / BDS.
- Song Pack must be used with Yuska Music V1.9.7.
- Only include audio you own or are authorized to use.
- The Studio has not been published online. For GitHub Pages deployment, upload index.html to a repository and enable Pages for the chosen branch/folder.

Generated Song Pack data format:
- Behavior Pack contains songpack.json and scripts/register.js.
- Resource Pack contains sounds/sound_definitions.json and sounds/yuska_music/track_NN.ogg.
- The BP sends metadata chunks through system.sendScriptEvent("yuska_music:catalog", ...).
