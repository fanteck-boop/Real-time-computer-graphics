# One Nisse, nine exercises

Mini project for Real-Time Computer Graphics, MED7, AAU Copenhagen.

**[Read the pictorial](https://fanteck-boop.github.io/Real-time-computer-graphics/)** · [Download the PDF](document.pdf) · [Watch the video](https://youtu.be/hzgWrebkKCs)

We scanned a small Christmas figure, a nisse, and used that one scan through the exercises of the course. The Nisse gets scanned, lit and photographed with a virtual camera, and after that it is taken apart by shaders, drawn many times over, lit by its surroundings and in the end rebuilt from small cubes.

Made by Tristan Samuel Alanne, Frederik Larsen and Simon Sand Andersen.

## The exercises

| Exercise | Where to find it |
| --- | --- |
| 1 Cube grid | `Assets/Scenes/Ex 1 CubeGrid.unity` |
| 2 Scanning | `Assets/Scenes/Ex 2 Capture.unity` |
| 3 Product photo, Unity and Blender | `Assets/Scenes/Ex 3 Lights unity and blender.unity` |
| 4 Camera and gallery | `Assets/Scenes/Ex 4 Galleri.unity` |
| 5 Shadow and smoke shader | `Assets/Scenes/Ex 5 Shadow.unity` |
| 6 Code shaders | `Assets/Scenes/Ex 6 Shaders.unity` |
| 7 Culling, LOD and mipmaps | `Assets/Scenes/Ex 7 Culling and Mips.unity` |
| 8 Image-based lighting | `Assets/Scenes/Ex 8 IBL.unity` |
| 9 Nisse made of cubes (Python) | `Ex9_Voxels/` |

## How to open it

The Unity project is made in Unity 6000.6.0f1 with URP. Open the folder in Unity Hub and pick a scene from `Assets/Scenes`.

The big files (scans, textures and images) are stored with Git LFS, so install Git LFS before you clone.

Exercise 9 is a Python app and not part of the Unity project. See `Ex9_Voxels/README.md` for how to run it.

## Other folders

- `Docs/` has our notes for each exercise.
- `Captures/` has the screenshots and videos used in the pictorial.
- `Tools/` has the Python scripts used to build some of the shader graphs.

## Generative AI

We used Claude Code to build large parts of the exercises. Page 3 of the pictorial shows what we did and what Claude built for each exercise.
