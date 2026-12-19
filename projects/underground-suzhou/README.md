[← Selected projects](../../README.md) · [NetGuardian →](../netguardian/)

# Underground Suzhou

**Interactive 3D graphics** · C++ · OpenGL · FreeGLUT · 2026

I built a garden inside a cavern. The moon gate frames a path through the rocks, and a row of lanterns leads the eye across the water towards a pavilion.

![The illuminated moon gate, stepping stones and pavilion inside the cavern](garden.jpg)

## Four ways to explore

| Key | View | Look for |
| --- | --- | --- |
| **1** | Overall Scene | The path across the water |
| **2** | Underground Architecture | The moon gate, lattice window and overhead roots |
| **3** | Ancient Relics | A moving silk sleeve and fossil markings on fractured stone |
| **4** | Forgotten Suzhou | A seated figure, bamboo chair and painted fan |

## What changes when textures are disabled?

I kept the camera fixed and toggled textures with **T**. The fabric pattern and the painting on the fan disappear, while the folds and the silhouette remain visible.

| Textures on | Base materials |
| :---: | :---: |
| ![Patterned qipao and painted fan](textures.jpg) | ![The same view with textures disabled](materials.jpg) |

I generated the stone and wood textures procedurally. The qipao and fan use image textures, with mipmaps to reduce shimmering at a distance.

## Motion and rendering

- **Silk sleeve.** A cubic Bézier curve keeps one end attached to the rock while the free end sways and twists.
- **Water.** I cached the surface mesh and transparency weights so the renderer could reuse them across frames.
- **Camera.** Pausing with **Space** leaves the camera active. This made it possible to inspect a single pose from several angles.

Screenshots from my OpenGL project. Texture credits: Sanskruti Store (fabric) and [雨巷深深, via Sohu](https://www.sohu.com/a/514390161_121124703) (fan artwork).
