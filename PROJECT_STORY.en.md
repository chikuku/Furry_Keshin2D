# From a Side-View Drawing to an Animated Blue Cat: Project Notes

This is a personal project of adapting [Keshin2D](https://github.com/rotejin/Keshin2D) for my animal character. Keshin2D provides browser-based 2D mesh deformation, expressions, webcam tracking, and accessory physics. The blue cat and its source illustration are my own work. This case study describes one hands-on adaptation; it does not imply that Keshin2D already includes settings suited to every animal character.

The goal of this 1.0 version was to explore whether the original author’s project could be used to create a Live2D-style animated animal character. To experiment quickly, I chose a relatively simple illustration.

## Starting point

The source image was a 45-degree side-view cat illustration I drew. Since it was not a front view, the model first produced a front-facing character base from it. It then separated the head, eyes, nose, mouth, ears, whiskers, and body into layers so they could work with the model's mesh deformation and motion.

## Conclusion

There is no reliable way to hand the original base image to a program and automatically get a finished model. Image generation, cutting tools, and the framework provided a starting point; following the framework, I supplied hand-drawn assets. The final appearance still required inspecting each part and testing the model in motion.

## Major challenges and breakthroughs

[When the model first generated the output]
<p align="left">
  <img src="docs/images/bluecat_first_result.png" width="225" alt="the first generated the output before any adjustments">
</p>

[Ver 1. Demo]
<p align="center">
  <img src="docs/images/cat_demo.webp" width="225" alt="Cat demo">
</p>


### 1. Duplicate features in the base caused blur and ghosting

Early versions of the head base still contained features such as the eyes. The animated eyes were drawn over the eyes in the base, creating mismatched positions, blurry whites, or a soft-focus ghosting effect. A key breakthrough was to explicitly prompt the model to use a head base without the main facial features, then provide the moving features as separate parts. This prevented the same face from being drawn twice.

### 2. A human-oriented layer setup did not fully suit a cat

The junction between the cat's ear roots and the fur on top of its head could not simply use the same cuts as human hair or ears. The ears needed to be independent parts, with their front-to-back relationship to the head adjusted.

### 3. Eye and mouth placement had to be calibrated against the actual artwork

1. A cat's muzzle protrudes more than a human mouth, and the framework's default setup made the mouth look recessed relative to the nose. The mouth could not simply follow the center of its image: as the head turned, it needed to move with the protruding muzzle, while the left and right curves showed different amounts of perspective shortening.
2. Eyes that look nearly symmetrical do not always look natural when placed around a single geometric center. To make the eyes look toward the viewer, I had to adjust the position of the complete eye parts. By comparing front, left-turn, right-turn, and upward-looking views, I gradually tuned their position, size, and movement during turns.

### 4. Seams only became visible once the model moved

Because cat ears sit on top of the head and there is no hair to hide their roots, their seams were especially difficult. Ear, side-fur, and body cutouts could look connected in a still image, yet reveal white edges or the background when the mesh moved. The solution was to keep necessary overlap and color bleed and test the model from multiple directions instead of judging only the front view. I also had to revise the head-to-body junction to prevent a gap between the chin and the chest fur when the head tilted up.

### 5. Whiskers needed their own motion

If whiskers are drawn on the face base, they move only with the face and look pasted on. Separating the left and right whiskers as independent accessories made it possible to tune their thickness, placement, and physics separately, so they can sway slightly as the head moves.

## What I learned about the framework

**Strengths**
- This project is well organized and clearly structured. I was able to ask Codex to set it up, get it running smoothly, and start creating my own character right away.
- Without dedicated 3D modeling software, it can animate head turns, blinks, expressions, and mouth shapes in a browser.
- It supports webcam face tracking and mouse-based testing; its transparent output can also be used in a streaming scene.
- Parts, meshes, and parameters can be adjusted repeatedly, which makes gradual character-specific refinement possible.

**Limitations**

- A single illustration does not automatically become a consistently finished model due to the current model's capebility (Luna 6). Part boundaries, occlusion, overlap, and the coordinates of each part all affect the result.
- Changing artwork can disturb settings that were already tuned.
- The sample models and workflow are based on existing examples. Animal features such as ears, whiskers, and a protruding muzzle still need character-specific settings and hand adjustment.
- A correct still image does not guarantee correct results while turning, looking up, or switching expressions; the model must be operated and checked.
- In my setup, I need to use OBS’s Interact feature to switch the avatar to camera mode. This only works when the UI is visible, so I have to remove ui=0 from the URL. Otherwise, the controls are hidden, and the cat won’t follow my movements.  

## Copyright and credits

- The blue cat's source image is a 45-degree side-view illustration that I drew myself; I own the copyright to the original image.
- Keshin2D's code and original project assets retain their original authorship and applicable licenses. This Fork documents my personal adaptation of that project.
- The original character image and character asset files are not included in this GitHub repository.

