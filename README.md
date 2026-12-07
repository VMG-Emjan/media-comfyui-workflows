<div align="center">

<img src="docs/assets/logo.svg" alt="ComfyUI Workflows logo" width="120">

# ComfyUI Workflows

**23 ComfyUI graphs you can drop on the canvas, each with a design note.**

Image editing, pose transfer, inpainting and outpainting, character datasets, image-to-video, upscaling and music.<br />
Every graph is a plain JSON export in `workflows/` with a matching write-up in `docs/`.

[![Workflows](https://img.shields.io/badge/workflows-23-f4c430?style=flat-square)](workflows/)
[![Design notes](https://img.shields.io/badge/design%20notes-23-4493f8?style=flat-square)](docs/04-qwen-image-edit-2509.md)
[![ComfyUI](https://img.shields.io/badge/ComfyUI-graph%20JSON-24292f?style=flat-square)](https://github.com/comfyanonymous/ComfyUI)

<a href="#get-started"><img alt="Get started" src="https://img.shields.io/badge/Get%20started-4493F8?style=for-the-badge" height="40"></a> <a href="#catalog"><img alt="Catalog" src="https://img.shields.io/badge/Catalog-24292f?style=for-the-badge" height="40"></a>

<br />

<img src="docs/assets/hero.svg" alt="Pick a workflow, load its JSON in ComfyUI, install the custom nodes and models it needs, then queue the prompt to get images, videos or an MP3 song." width="1000" />

<sub>From the catalog to a queued prompt in four steps.</sub>

<img src="docs/assets/readme/screen-graph-image-edit.jpg" alt="The 13 nodes of the Image Edit V1 workflow and their links, laid out at the positions stored in the JSON file." width="1000" />

<sub>Real graph of <code>workflows/İmage Edit V1.json</code>, drawn by a small script from the node positions and links stored in the file (no ComfyUI server was running here).</sub>

</div>

## What ComfyUI Workflows does

A catalog of 23 ComfyUI workflows for image editing, pose transfer, inpainting/outpainting, character dataset generation, image-to-video, video upscaling and music generation, each with a short design note.

## Overview

Every workflow is a ComfyUI graph export in [`workflows/`](workflows/) and has a matching write-up in [`docs/`](docs/) (challenge, solution, outcome, stack). The graphs cover current open model families (Qwen Image Edit 2509/2511, FLUX.1 Kontext, FLUX.2 Klein, SDXL, WAN 2.2, ACE-Step 1.5) and several speed/VRAM optimizations (Nunchaku 4-bit models, GGUF quantization, Lightning / LightX2V step-distill LoRAs, SageAttention).

## Catalog

### Image editing

| Workflow | What it does | Main models / key nodes | File |
|---|---|---|---|
| [Qwen Image Edit 2509](docs/04-qwen-image-edit-2509.md) | Baseline instruction-based image editing; core nodes only | Qwen Image Edit 2509 (FP8), Qwen2.5-VL 7B encoder, `TextEncodeQwenImageEditPlus`, `CFGNorm` | [json](<workflows/İmage Edit V1.json>) |
| [Fast Nunchaku Qwen Image Editor](docs/08-nunchaku-qwen-image-editor.md) | Same edit graph on a 4-bit, 4-step model for faster iteration | Nunchaku Qwen Image Edit 2509 (SVDQ FP4, Lightning 4-step), `NunchakuQwenImageDiTLoader` | [json](<workflows/Nunchaku İmage Edit.json>) |
| [AI Facial Expression Editor](docs/03-facial-expression-editor.md) | Changes a portrait's expression and shows a before/after comparison (4 nodes) | `ExpressionEditor` (AdvancedLivePortrait), rgthree Image Comparer | [json](<workflows/Face Expressions.json>) |
| [AI Clothing Swap v2](docs/06-clothing-swap-v2.md) | Transfers clothing from a second image onto the subject while keeping identity and colors | FLUX.2 Klein 9B (FP8), Qwen3 8B encoder, `LanPaint_KSampler`, `ReferenceLatent`, `SetLatentNoiseMask` | [json](<workflows/Clothe Swap.json>) |
| [Identity-Preserving Hair Swap](docs/16-identity-hair-swap.md) | Same FLUX.2 Klein + LanPaint graph, prompted to swap the hairstyle without changing the face | FLUX.2 Klein 9B (FP8), Qwen3 8B encoder, `LanPaint_KSampler`, `ReferenceLatent` | [json](<workflows/Hair Swap.json>) |

### Inpainting, outpainting and compositing

| Workflow | What it does | Main models / key nodes | File |
|---|---|---|---|
| [Multi-Method Inpainting & Outpainting Studio](docs/05-inpainting-outpainting-studio.md) | Several fill strategies in one graph: Fooocus inpaint, LaMa object removal, IP-Adapter tiled outpainting, masked fill/blur | JuggernautXL (SDXL), Fooocus inpaint head, LaMa (`big-lama.pt`), IP-Adapter Plus SDXL ViT-H | [json](<workflows/inpainting_outpainting FOOCUS .json>) |
| [Nunchaku Qwen Outpainting](docs/13-nunchaku-qwen-outpainting.md) | Pads the canvas and fills the new area with ControlNet inpainting guidance | Nunchaku Qwen Image (SVDQ FP4, Lightning 8-step), Qwen-Image InstantX ControlNet Inpainting, `ImagePadForOutpaint` | [json](<workflows/Outpaint Nunchaku .json>) |
| [Multi-Character Background Composer](docs/02-multi-character-background-composer.md) | Cuts out one, two or three characters and composites them onto a new background (63 nodes) | `RMBG` (6 instances), `AILab_ImageCombiner`, rgthree Fast Groups Muter for branch switching | [json](<workflows/Background Changer.json>) |
| [Qwen Product Composite Placement](docs/14-qwen-composite-placement.md) | Places an object into a scene with mask, canny, depth and OpenPose guidance | Qwen Image Edit 2509 (FP8) + Lightning 8-step LoRA, `QwenImageDiffsynthControlnet`, Depth Anything / Canny / OpenPose preprocessors | [json](<workflows/Qwen Edit 2509 Composite .json>) |
| [Two-Reference Scene Composition](docs/17-two-reference-scene-composition.md) | Stitches two reference images into one scene, then upscales 4x | FLUX.1 Kontext dev (FP8), T5-XXL + CLIP-L, `ImageStitch`, `ReferenceLatent`, 4x NMKD-Siax | [json](<workflows/Scene Create 2 image.json>) |
| [FLUX Kontext Scene Editor](docs/18-flux-kontext-scene-editor.md) | Single-reference scene/pose edit with an identity-preserving prompt and 4x upscale | FLUX.1 Kontext dev (FP8), `ReferenceLatent`, `FluxGuidance`, 4x NMKD-Siax | [json](<workflows/Scene create 1 image.json>) |

### Pose

| Workflow | What it does | Main models / key nodes | File |
|---|---|---|---|
| [Automatic Pose Transfer with DWPose](docs/10-pose-transfer-dwpose.md) | Extracts a skeleton from a reference photo and re-poses the subject | `DWPreprocessor`, Qwen-Image InstantX ControlNet Union, Qwen Image Edit 2509 (FP8) + Lightning 4-step LoRA | [json](<workflows/Open Pose With DWpose.json>) |
| [Reference-Based OpenPose Transfer](docs/11-reference-openpose-transfer.md) | Same pipeline, but takes a ready-made pose image instead of extracting one | Qwen-Image InstantX ControlNet Union, Qwen Image Edit 2509 (FP8) + Lightning 4-step LoRA | [json](<workflows/Open Pose.json>) |
| [Pixel-Accurate AnyPose+ Transfer](docs/15-anypose-plus-transfer.md) | Copies a pose precisely using AnyPose LoRAs and multiple reference latents | Qwen Image Edit 2511 (BF16) + Lightning 4-step, AnyPose base/helper LoRAs, `FluxKontextMultiReferenceLatentMethod` | [json](<workflows/Qwen-Image-Edit-2511 AnyPose.json>) |
| [Batch OpenPose Map Generator](docs/12-batch-openpose-map-generator.md) | Loops over an image folder and saves a DWPose skeleton map per image (8 nodes) | `DWPreprocessor`, Easy-Use `loadImagesForLoop` / `forLoopEnd` | [json](<workflows/Openpose generator.json>) |

### Dataset generation

These generate training images for a character dataset; they do not train a model.

| Workflow | What it does | Main models / key nodes | File |
|---|---|---|---|
| [Batch Pose Dataset Generator (Nunchaku)](docs/07-pose-dataset-generator-nunchaku.md) | Renders a reference character in every pose from a folder of pose images, clearing VRAM between iterations | Nunchaku Qwen Image Edit 2509 (SVDQ INT4, 4-step), Qwen-Image InstantX ControlNet Union, Easy-Use loop + `cleanGpuUsed` | [json](<workflows/Lora Dataset Generator Nunchaku.json>) |
| [Qwen Multi-Angle Character Dataset Generator](docs/09-qwen-multi-angle-dataset-generator.md) | Produces camera-angle, pose and expression variants of one character from a structured prompt list | Qwen Image Edit 2509 Multiple-Angles LoRA, Nunchaku Qwen (SVDQ FP4, 4-step), `JjkText`, `easy promptLine` | [json](<workflows/Nunchaku Lora Dataset Generator QWEN.json>) |

### Video: image-to-video and upscaling

| Workflow | What it does | Main models / key nodes | File |
|---|---|---|---|
| [Dual-Stage WAN 2.2 I2V](docs/19-wan22-dual-stage-i2v.md) | Image-to-video with separate high-noise / low-noise sampling stages, then RIFE frame interpolation | WAN 2.2 I2V A14B (GGUF or SmoothMix safetensors), UMT5-XXL, 2x `KSamplerAdvanced`, RIFE, rgthree Power Lora Loader | [json](workflows/Img2VideoDouble.json) |
| [WAN 2.2 Lightning GGUF I2V](docs/22-wan22-lightning-gguf-i2v.md) | Lower-VRAM image-to-video with Q4 GGUF models and Lightning LoRAs | WAN 2.2 I2V A14B (Q4 GGUF), Lightning high/low-noise LoRAs, RIFE (`rife47`) | [json](<workflows/Wan 2.2 Lightning Olivio.json>) |
| [Optimized WAN 2.2 14B GGUF I2V](docs/26-wan22-14b-gguf-i2v-optimized.md) | Image-to-video with speed patches applied to the model | WAN 2.2 I2V 14B (Q4_K_S GGUF or FP8), LightX2V step-distill LoRA, SageAttention + Torch settings patches (KJNodes) | [json](workflows/wan22_14B_i2v_gguf.json) |
| [Multi-Mode WAN 2.2 Smooth Workflow v5](docs/25-wan22-smooth-multimode-v5.md) | Largest graph (163 nodes): image-to-video, text-to-video and first-to-last-frame modes plus MMAudio sound generation | SmoothMix WAN 2.2 I2V/T2V, `WanFirstLastFrameToVideo`, MMAudio, CLIP Vision H, RIFE | [json](<workflows/WAN 2.2 Smooth Workflow v5.0.json>) |
| [FlashVSR Video Upscaling](docs/21-flashvsr-video-upscaling.md) | Upscales a video and also writes a side-by-side comparison video | `FlashVSRNode`, VideoHelperSuite load/info/combine, `ImageResizeKJv2`, `ImageConcatMulti` | [json](<workflows/Video-Upscale-FlashVSR Ultra - by AIknowledge2Go.json>) |

### Audio

| Workflow | What it does | Main models / key nodes | File |
|---|---|---|---|
| [ACE-Step 1.5 Soundtrack Generator](docs/01-ace-step-soundtrack-generator.md) | Turns section-tagged lyrics and genre tags into an MP3 song of configurable length; core nodes only | ACE-Step 1.5 turbo, Qwen 0.6B / 1.7B ACE-Step encoders, `EmptyAceStep1.5LatentAudio`, `SaveAudioMP3` | [json](<workflows/audio_ace_step_1_5_split Soundtrack.json>) |

## Get started

1. Update ComfyUI.
2. Drag a `.json` from `workflows/` onto the canvas.
3. Use ComfyUI-Manager's *Install Missing Custom Nodes* and download the listed models.
4. Set the inputs and queue the prompt.

Full steps and the custom node packs each graph needs: [Getting started](docs/getting-started.md).

## Showcases

### 1. Edit an image with an instruction

<img src="docs/assets/readme/image-edit.svg" alt="Card: the node chain of the Image Edit V1 workflow and its models." width="800" />

<img src="docs/assets/readme/screen-graph-image-edit.jpg" alt="The Image Edit V1 graph drawn from its JSON." width="800" />

<sub>Real graph of <code>workflows/İmage Edit V1.json</code>, drawn from the positions and links stored in the file.</sub>

### 2. Generate a soundtrack

<img src="docs/assets/readme/ace-step.svg" alt="Card: the three steps of the ACE-Step soundtrack workflow." width="800" />

<img src="docs/assets/readme/screen-graph-ace-step.jpg" alt="The ACE-Step soundtrack graph with its three groups: load models, duration and prompt." width="800" />

<sub>Real graph of <code>workflows/audio_ace_step_1_5_split Soundtrack.json</code>, groups and nodes as stored in the file.</sub>

### 3. Review a workflow as JSON

<img src="docs/assets/readme/json.svg" alt="Card: the structure of a workflow JSON file." width="800" />

<img src="docs/assets/readme/screen-json.jpg" alt="The first 60 lines of Face Expressions.json." width="800" />

<sub>Real file: the first 60 lines of <code>workflows/Face Expressions.json</code>.</sub>

## How it works

Each file is a ComfyUI graph export: nodes with positions, sizes and widget values, plus the links between them.
ComfyUI runs the graph after the custom nodes and models are installed. Layout: [Project structure](docs/project-structure.md).

## Quality

- All 23 workflow files parse as JSON (node counts from 4 to 163, counted while making this README).
- The graphs were not executed here: no ComfyUI server or models were available.

## Known limitations

Not pinned to a ComfyUI or node version, models are not included and can be large, no example inputs or outputs.
Details: [Status and limitations](docs/limitations.md) · credits for adapted workflows: [Credits](docs/credits.md).

## Documentation

| Page | What is in it |
|---|---|
| [Catalog](#catalog) | Every workflow with its design note |
| [Getting started](docs/getting-started.md) | Setup and custom node packs |
| [Project structure](docs/project-structure.md) | Folders |
| [Credits](docs/credits.md) | Sources of adapted workflows |
| [Status and limitations](docs/limitations.md) | Known limits |
