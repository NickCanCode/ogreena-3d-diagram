# Ogreena: 3D technical diagram

An interactive 3D technical diagram of **Ogreena**, the island society our NuVu group (Nick, Penny, Nate and Jordin) designed and built.

Drag to turn the model, switch between 3D, top and side views, show sizes in millimetres, and tap a numbered part to see what it is made of and what it means.

| # | Part | Material | What it means |
|---|------|----------|---------------|
| 1 | Snow globe | Clear blue sphere | The sacred water at the center of the island |
| 2 | 8 felt strips | Teal and green felt | Equal voices: every strip is the same length (direct democracy) |
| 3 | 8 gold loops | Gold ribbon | Anoula's gold, tying the island together like gifts tie people together |
| 4 | Moss | Green moss | The land, kept wild on purpose |
| 5 | White stones | Small gravel | The stones Anoula threw that became the islands |
| 6 | Base | Cardboard disc, Ø 250 mm | The island of Ogreena itself |

You can switch between two models:

- **Original scan**: the real piece, captured with a phone 3D scan (`model.obj` plus textures in `tex/`).
- **Clean model**: a simplified version built in code from simple shapes and sized from the scan.

Sizes are scaled so the cardboard base is 250 mm across. The page is plain HTML using [three.js](https://threejs.org/), with no build step.

**Live site:** https://nickcancode.github.io/ogreena-3d-diagram/
