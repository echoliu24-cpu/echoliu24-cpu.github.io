# Echo Liu · Selected works

[Explore the portfolio](https://echoliu24-cpu.github.io/) · [Enter the cabinet](https://echoliu24-cpu.github.io/rubric/) · [Browse all 26 rooms](https://echoliu24-cpu.github.io/rubric/rooms.html)

## The Existentialist’s Rubric

What would a book look like if you could walk into a single sentence?

Twenty-six literary worlds share a cabinet of black glass suspended in a field of stars. Each of its six faces has nine openings. A book on an edge appears on two faces, and a book at a corner appears on three. You can find your way back to the same story from a different direction.

[![The rotating cabinet of literary scenes](images/cabinet.jpg)](https://echoliu24-cpu.github.io/rubric/)

Swipe about two thirds of the way across the cabinet to turn to the next face, or press **1–6** to choose a side. Select a room once to approach it and again to enter. Scroll to zoom. Press **Esc** to step back. A small gold mark records a visit in your browser.

All 26 rooms have **Side** and **Aerial** views. Eight also have a view from **Below**. Use the buttons or press **S**, **A** or **B**. Drag to look around and scroll to move closer. Select **Room** or press **Esc** to return to the opening.

In the main view, tap inside a story or press **R** to replay it. The library responds to its globes instead. The [illustrated guide](https://echoliu24-cpu.github.io/rubric/rooms.html) opens each scene at the angle you choose.

Gatsby waits at the end of the pier on face 1. Turn the cabinet toward face 6 to look across the bay from the waterline. Step inside and watch the fireworks stop while the water keeps moving.

On face 1, watch Usher’s reflection fall before the house cracks, or step inside Proust’s teacup to see a village rise from the tea. Face 2 opens onto Macondo in the rain. Look down into the same courtyard from face 5, then tap a sphere in the Library of Babel to change the light.

The rooms are built in JavaScript with Three.js. The page generates the meshes, lights and textures as it loads. Neighbouring openings share a single point of view and story clock. Each face is a single sheet of black glass. As the cabinet turns, a reflection travels across the slender dividers and catches the outer edge. Hand control is optional. Selecting the hand icon loads MediaPipe and requests camera access. The hand tracking runs in the browser.

## The Gem

[Open The Gem](https://the-gem-orpin.vercel.app/)

A study of how a faceted crystal catches light. Drag to rotate it or scroll to change its size. With hand control enabled, move your palm to change the hue and pinch to resize it. This project is hosted separately.

## Local preview

From the repository root, run `python3 -m http.server 8000 --bind 127.0.0.1` and open [localhost](http://127.0.0.1:8000/). No build step is required. The Rubric includes Three.js and works offline with WebGL. Optional hand control loads MediaPipe over the internet.
