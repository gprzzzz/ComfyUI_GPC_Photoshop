# GPC Photoshop for ComfyUI

Edit, refine and upscale inside Photoshop with your own [ComfyUI](https://github.com/comfyanonymous/ComfyUI)
workflows. Edit locally with Flux 2 Klein, or with Google's Nano Banana through a Magnific API key. Finish
the whole image in one click with NVIDIA DLSS 5.

Select an area, write what you want, click the button. The panel sends the selection and its
surroundings to ComfyUI, runs a workflow, and places the result back over the selection, lined up,
blended in, at full resolution.

<p>
  <img src="docs/images/panel-edit.png" width="19%" align="top" alt="Edit tab: prompt, reference slots, strength">
  <img src="docs/images/panel-refine.png" width="19%" align="top" alt="Refine tab: prompt, negative, strength, tile ControlNet">
  <img src="docs/images/panel-upscale.png" width="19%" align="top" alt="Upscale tab">
  <img src="docs/images/panel-magnific.png" width="19%" align="top" alt="Magnific tab with three results">
  <img src="docs/images/panel-post.png" width="19%" align="top" alt="Post tab: the Enhance with DLSS5 button and its result">
</p>

## What it does

| Tab | For | Bundled template |
| --- | --- | --- |
| **Edit** | Changing what's inside a selection with an instruction ("make the garage doors white"), optionally with reference images | Flux 2 Klein 4B |
| **Refine** | Img2img: repainting a selection or the whole image while keeping its shapes | SDXL (Juggernaut XL) with a tile ControlNet to help avoid hallucination, tiled automatically for bigger selections |
| **Upscale** | Making the whole image, or a part of it, 2–4× larger with new detail | Z-Image Turbo, running a custom UltimateSDUpscale style tiled upscale |
| **Magnific** | Editing with Nano Banana 2.1, Nano Banana 2 or Pro (paid, online, through your Magnific API key) | No local model needed |
| **Post** | One-click effects on the whole image, added as a smart object: **Enhance with DLSS5** | NVIDIA DLSS 5 (Windows, RTX 30 or newer, [runtime setup](docs/install.md#5-dlss-5-optional)) |

- Results show up as thumbnails; the first one previews in the document right away. Keep the ones you
  like as layers, discard the rest.
- Results land exactly over the area they were made for, as layers or smart objects, with soft edges.
- The panel builds its settings from the workflow itself. Any ComfyUI workflow becomes a panel template
  by adding a few small **marker nodes**, no code. See [Templates](docs/templates.md).
- No Creative Cloud app or Adobe sign-in needed: it's a classic CEP panel.

A quick tour: typing a prompt in each tab, opening **Advanced** on Refine to see every setting, and a
Magnific run whose three results arrive as thumbnails.

<p align="center">
  <img src="docs/images/panel-tour.gif" width="320" alt="A tour of the panel: the four tabs, the Advanced settings, and a Magnific run with three results">
</p>

## Examples

**Edit** with Flux 2 Klein: "make the garage doors white"

![Before and after a Flux 2 Klein edit](docs/images/example-edit.jpg)

**Refine** with SDXL (strength 0.75, ControlNet strength 0.6): soft, smeared trees get real leaves (detail). Best for smallish images/selections. Things start to get weird past 2048x2048.

![Soft trees before and after an SDXL refine](docs/images/example-refine.jpg)

**Upscale** 2× with Z-Image Turbo: the same small area of the photo, before and after. This looks a lot like what refine does, but is capable of pushing the image to much larger resolutions than refine.

![A detail of the original next to the Z-Image 2× upscale: stone, window frame and shrubs come out sharp](docs/images/example-upscale.jpg)

**Magnific** with Nano Banana 2.1: "Turn this into a night photograph: deep blue sky after dusk, warm
light glowing from every window, the porch light on, soft landscape lights along the walk…"

![The house by day, and the same house at night from Nano Banana 2.1](docs/images/example-magnific.jpg)

**Post** with Enhance with DLSS5: one click on the whole image, default settings. Siding, stone, foliage and
lawn come out crisper, with the same layout and no invented objects. It lands over the image as a smart object.

![The house before, and after Enhance with DLSS5](docs/images/example-post.jpg)

## Quick start

No ComfyUI yet, on Windows? Try the [setup program](docs/install.md#setup-program-windows-beta) (beta): it installs ComfyUI, the panel and whichever workflows you tick.

Otherwise, you need Photoshop 2022 (v23) or newer, on Windows or macOS, and a working ComfyUI.

1. Install the node pack into ComfyUI and restart it:
   ```bash
   cd ComfyUI/custom_nodes
   git clone https://github.com/gprzzzz/ComfyUI_GPC_Photoshop.git
   ```
2. Close Photoshop and run the panel installer from the `photoshop` folder of this repo:
   `install_windows.bat` (double-click) or `install_mac.sh` (in Terminal).
3. Start Photoshop and open **Window › Extensions (legacy) › GPC ComfyUI**. The dot at the top right turns
   green when the panel reaches ComfyUI at `http://127.0.0.1:8188`.
4. Get the models for the templates you want to use. The panel tells you what's missing.

The [install guide](docs/install.md) has the details: models and node packs per template, another
ComfyUI address, the Magnific key, updating and troubleshooting.

## Guides

- [Install](docs/install.md): ComfyUI side, Photoshop side, models, Magnific, troubleshooting
- [Usage](docs/usage.md): each tab, references, results, settings, tips
- [Templates](docs/templates.md): how the bundled workflows work, making your own, the marker nodes,
  comparing settings without Photoshop, developing

## License

[GPL-3.0](LICENSE). The bundled workflows follow the graphs of
[Krita AI Diffusion](https://github.com/Acly/krita-ai-diffusion), rebuilt for Photoshop. The DLSS5 node comes from Blueforcer's
[ComfyUI-DLSS5-Enhancer](https://github.com/Blueforcer/ComfyUI-DLSS5-Enhancer) (MIT). Not affiliated
with Adobe, Magnific, Google, NVIDIA or Black Forest Labs; Nano Banana, Photoshop and the model names belong to
their owners.
