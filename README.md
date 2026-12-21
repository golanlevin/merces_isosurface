# Merce's Isosurface

2009/2026 | Golan Levin remixing Merce Cunningham + OpenEnded Group

[![A smooth, pale gray, blob-like form, shaped by the motion-captured joints of Merce Cunningham's hands, casting a soft shadow on a gray background](img/merces_isosurface.jpg)](https://vimeo.com/4272382)

---

> Four artists (Brian Knep, Golan Levin, Casey Reas and Sosolimited) were invited to independently re-purpose Merce Cunningham's dance performance data into new digital forms. The source of the data was the *LOOPS* project (2001-2008), a digital portrait of Merce Cunningham by artists Marc Downie, Shelley Eshkar and Paul Kaiser. Motion capture information of Cunningham's performance has been released as open source data by the Cunningham Foundation and OpenEnded Group (the artists' organization) for this purpose. The *LOOPS* project is funded by the LEF Foundation; the four remixes were commissioned by the 2009 Boston Cyberarts Festival.

*Merce's Isosurface* (2009: Golan Levin remixing Merce Cunningham + OpenEnded Group) returns a mortal coil to the disembodied datapoints of Merce Cunningham's *LOOPS* performance. Here, the digitally captured coordinates of Cunningham's fingers and knuckle joints are used to structure a smooth field of simulated energy. The result is a twitchy, fleshy blob, animated by Cunningham's own movements, which dances in the liminal territory between pure abstract form and medical information visualization.

---

## Software

* [**2009 version** (in openFrameworks/C++)](merces_isosurface_openframeworks_2009/)
* [**2026 version** (ported to three.js)](merces_isosurface_2026/)

### About the 2026 JavaScript version

The 2026 version is a faithful port of the 2009 software to JavaScript and [three.js](https://threejs.org/), so that the work can run in any modern web browser. It reproduces the original's metaball energy field, its marching-cubes isosurface, its lighting and its blurred drop shadow, and it plays the same *LOOPS* motion-capture data. A few deliberate changes improve smoothness on current displays: the form is drawn at 60 frames per second, with every other frame interpolated halfway between frames of the 30 fps capture; lighting is computed per pixel rather than per vertex; a slight dither removes banding in the gradients; and the isosurface grid (128³ instead of 120³) and the shadow silhouette (1/4 instead of 1/8 of screen resolution) are a little finer. See the [2026 version's README](merces_isosurface_2026/README.md) for details and instructions for running it.

### About the 2009 C++ source

The 2009 source code is preserved for reference. It was written for an early version of [openFrameworks](https://openframeworks.cc/) (v0.06, using the ofxOpenCv addon), and built on Windows with Code::Blocks. It is not expected to build with current versions of openFrameworks without changes. Project files and compiled binaries have been omitted.

### About the motion capture data

The motion-capture data was provided by the [OpenEnded Group](https://openendedgroup.com/about/) and Cunningham Foundation. It consists of two BVH files, one for each of Cunningham's hands (`lwrist.bvh.txt` and `rwrist.bvh.txt`). Each describes 21 joints of the wrist, fingers and thumb, over 819 frames recorded at 30 frames per second (about 27 seconds). The files were converted for this project by Moshe Mahler of the CMU Graphics Lab. A copy is included with each version: [2009 (C++)](merces_isosurface_openframeworks_2009/apps/golan/golan_loops/bin/data/) and [2026 (JS)](merces_isosurface_2026/data/).

---

## Video and Image Documentation

[![Merce Cunningham performing *LOOPS* (links to performance video)](img/merce_performance.jpg)](https://vimeo.com/17228065)

* [*Merce's Isosurface* screen recording (2009)](https://vimeo.com/4272382)
* [Merce Cunningham *LOOPS* performance excerpt](https://vimeo.com/17228065)
* [Flickr screenshot photoset](https://www.flickr.com/photos/golanlevin/albums/72157616981651119/)

---

## Exhibition History

* *Designing the Computational Image, Imagining Computational Design*, Miller ICA Gallery, Carnegie Mellon University, Pittsburgh, PA. 9/2017.
* *PixelAche Festival*. Kiasma Art Center, Helsinki, Finland. 3/2010.
* *Vantage*, Archer Gallery, Clark College, Portland, Oregon. 1/2010.
* *Loops Exhibition*, Boston Cyberarts Festival 2009, MIT Museum, Boston. 5/2009.

---

## Credits

* Hand Performance: Merce Cunningham
* Software, Art, Remix Concept: Golan Levin
* Motion capture data: Courtesy OpenEnded Group and Cunningham Foundation
* Mocap parsing code: Lucas Walter, Bioviewer
* Metaball code: Andreas Jönsson, Angelcode
* Mocap file conversion: Moshe Mahler, CMU Graphics Lab
* Commissioned by the Boston Cyberarts Festival, 2009, with support from the LEF Foundation.
* Many thanks to George Fifield of the Boston Cyberarts Festival, and to the other artists involved.

---

## License

The software in this repository, both the 2009 and the 2026 versions, is licensed under the [GNU General Public License, version 3 or later](LICENSE) (GPL-3.0-or-later). This is required in part because the motion-capture parsing code derives from Lucas Walter's *Bioviewer*, which is licensed under the GPL v2.

Some contents of this repository are not covered by that license:

* **Motion-capture data.** The BVH files are courtesy of the [OpenEnded Group](https://openendedgroup.com/about/) and the Cunningham Foundation, and remain subject to their terms.
* **three.js.** The copy of three.js bundled in [`merces_isosurface_2026/lib/three/`](merces_isosurface_2026/lib/three/) is © the three.js authors, under the [MIT License](merces_isosurface_2026/lib/three/LICENSE).
* **Metaball code.** The metaball and marching-cubes code in both versions derives from [Andreas Jönsson's metaballs sample](https://www.angelcode.com/dev/metaballs/metaballs.html), published by AngelCode.

---

## How to Cite

Golan Levin, *Merce's Isosurface*, 2009/2026. Software. `https://github.com/golanlevin/merces_isosurface`.

<!-- claude --resume f285d68b-c4af-4f75-9b25-997378ba3e10 -->