<!-- ak-author -->
<p align="center">
  <a href="https://eng-amer-karim.vercel.app"><img src="author.png" width="88" height="88" alt="Eng. Amer Karim"></a><br>
  <a href="https://eng-amer-karim.vercel.app"><b>Eng. Amer Karim</b> — Senior 2027 · One Day or Day One</a>
</p>

---

# WAVE — Chladni figures on a vibrating plate

A square plate driven at one of its resonant modes, in 3D. Thirty thousand sand grains are
thrown off the parts that move and settle on the lines that do not, so the figure that forms
is the zero set of the standing-wave solution rather than a picture of it.

**Live:** https://amerkarim114-hab.github.io/Chladni-Plate/

## How it works

- Displacement of the plate: `z = A[cos(nπx)cos(mπy) + cos(mπx)cos(nπy)]` over a square of
  side 2, the symmetric standing-wave family of a free square plate.
- The plate surface is a 120×120 mesh displaced by that function every time the mode changes.
- Each grain walks downhill on `|z|`, with the gradient computed by central differences, so
  grains converge onto the nodal lines and stay there. A settled-percentage readout shows the
  convergence.
- Mode, amplitude, symmetry and the strike control are live; PNG export is built in.

## Stack

JavaScript (ES modules, no build step), Three.js r160, plain CSS custom properties for the
two themes, bilingual English / Arabic interface with a full right-to-left switch.

## Run it

Open `index.html`. The only network request is the Three.js module from unpkg.

---

Built by Amer Karim.
