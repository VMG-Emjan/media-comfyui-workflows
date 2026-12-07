# Getting started

[← Back to README](../README.md)

## Getting started

1. **Update ComfyUI.** Several graphs rely on recent core nodes (Qwen Image Edit Plus encoder, FLUX.2, ACE-Step 1.5, WAN first-last-frame) and the clothing/hair swap graphs use subgraphs.
2. **Load a workflow.** Drag the `.json` file onto the ComfyUI canvas, or use *Workflow > Open*.
3. **Install missing custom nodes.** With ComfyUI-Manager, use *Install Missing Custom Nodes* and restart ComfyUI.
4. **Download the models** listed for the workflow into the matching `ComfyUI/models/` subfolder (`diffusion_models` / `unet`, `text_encoders`, `vae`, `loras`, `controlnet`, `upscale_models`). Many graphs include download links in their note nodes or in node model metadata.
5. **Set the inputs** (`LoadImage` nodes, or the folder path in the batch/loop workflows) and queue the prompt.

### Custom node packs used

Only the two workflows marked "core nodes only" above run on a stock ComfyUI install. The others use these packs:

| Node pack | Used by |
|---|---|
| rgthree-comfy | Most workflows (Image Comparer, Fast Groups Muter/Bypasser, Power Lora Loader, Image Resize) |
| ComfyUI-Easy-Use | Batch loops, prompt lists, image-size helpers and VRAM cleanup (pose/dataset generators, outpainting, composite placement, Kontext, WAN v5) |
| ComfyUI-KJNodes | Set/Get routing, `ImageResizeKJv2`, SageAttention / Torch patches, `ImageConcatMulti` |
| ComfyUI-nunchaku | All Nunchaku workflows |
| ComfyUI-GGUF | WAN 2.2 GGUF workflows |
| ComfyUI-VideoHelperSuite | All video workflows |
| comfyui_controlnet_aux | DWPose / OpenPose / depth / canny preprocessing |
| ComfyUI-Frame-Interpolation, ComfyUI-VFI | RIFE interpolation (Dual-Stage, Lightning and Smooth v5 WAN workflows) |
| ComfyUI-RMBG | Background Composer |
| ComfyUI-AdvancedLivePortrait | Facial Expression Editor |
| LanPaint, cg-use-everywhere | Clothing and Hair Swap |
| comfyui-inpaint-nodes, ComfyUI_IPAdapter_plus | Inpainting & Outpainting Studio |
| ComfyUI_essentials | AnyPose+ Transfer, Composite Placement |
| ComfyUI-FlashVSR_Ultra_Fast | FlashVSR Upscaling |
| ComfyUI-MMAudio, ComfyUI-WanVideoWrapper, comfy_mtb, Comfyroll, ComfyUI-NAG, comfyui-adaptiveprompts, ComfyUI-mxToolkit | WAN 2.2 Smooth v5 (its in-graph note lists the links) |
| ComfyUI_LayerStyle, ComfyUI_StringOps, ComfyLiterals, ComfyUI-Jjk-Nodes | Multi-Angle Dataset Generator |
