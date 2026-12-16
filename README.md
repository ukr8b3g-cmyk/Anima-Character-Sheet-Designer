# Anima Character Sheet Designer — v2.0.3

[日本語](README.ja.md) · [SnapRef workflow](examples/WAI-Anima-Turbo-SnapRef-3View.json) · [Download v2.0.3](https://github.com/ukr8b3g-cmyk/Anima-Character-Sheet-Designer/releases/tag/v2.0.3) · [Previous version v2.0.2](https://github.com/ukr8b3g-cmyk/Anima-Character-Sheet-Designer/releases/tag/v2.0.2) · [All versions](https://github.com/ukr8b3g-cmyk/Anima-Character-Sheet-Designer/releases)

## v2.0.3 — SnapRef v3 FP8

If WAI-ANIMA and Turbo are already installed, add these two components.

| New component | Location under ComfyUI |
|---|---|
| [SnapRef v3 FP8](https://huggingface.co/0ppxnhximxr/snapref-v3/resolve/main/snapref_v3_fp8.safetensors?download=true) · 392 MB | `models/loras/snapref_v3_fp8.safetensors` |
| [SnapRef v3 · ComfyUI](https://huggingface.co/0ppxnhximxr/snapref-v3/tree/main/comfyui/snapref) | `comfyui/snapref/` → `custom_nodes/snapref/` |

Update the entire SnapRef folder above, including `web`. Restart ComfyUI and refresh the browser. In an existing workflow, select `snapref_v3_fp8.safetensors` under **SnapRef (Advanced) → adapter** and save the workflow. Keep the same connections. Select [v2s PRE1](https://huggingface.co/0ppxnhximxr/snapref-v2s/resolve/main/snapref_v2s_pre1.safetensors) in the same menu to switch back.

### Generation models

The supplied template uses **WAI-ANIMA v1.0 (base 1.0)** and **Anima Turbo LoRA v0.2**. Keep the subfolders below, or select your actual installed filenames inside the input/model subgraph.

| Template generation file | Source | Under ComfyUI/models |
|---|---|---|
| ANIMA/waiANIMA_v10Base10.safetensors | [WAI-ANIMA v1.0](https://civitai.com/models/2544636?modelVersionId=2983680) | diffusion_models |
| qwen_3_06b_base.safetensors | [Anima TE](https://huggingface.co/circlestone-labs/Anima/resolve/main/split_files/text_encoders/qwen_3_06b_base.safetensors) | text_encoders |
| qwen_image_vae.safetensors | [Anima VAE](https://huggingface.co/circlestone-labs/Anima/resolve/main/split_files/vae/qwen_image_vae.safetensors) | vae |
| anima/anima-turbo-lora-v0.2.safetensors | [Turbo v0.2](https://civitai.com/models/2560840?modelVersionId=2979642) | loras |

Template settings: **LoRA 0.7 · 10 steps · CFG 1.5 · Euler / simple**, CLIP type `stable_diffusion`. The original text/tag template saves WebP at quality70. These are starting settings from the supplied workflow, not guaranteed optimal settings for every model or character.

Create character reference sheets with **Anima** in ComfyUI. Choose up to **13 views**, generate each view independently, then assemble them into one sheet. Use a text description or convert an image into appearance tags with **PixAI Tagger v1.0 FP16** or **WD EVA02 Large v3**.

The familiar sheet controls build on the author's [MOSS-Image](https://github.com/ukr8b3g-cmyk/MOSS-Image-Character-Sheet-Designer), [H3](https://github.com/ukr8b3g-cmyk/H3-Character-Sheet-Designer) and [Qwen-Image 2.1](https://github.com/ukr8b3g-cmyk/Qwen-Image-2.1-Character-Sheet-Designer) designers. Anima adds an editable **base prompt for every view** in the Prompts tab.
<img width="1642" height="836" alt="Clip_49" src="https://github.com/user-attachments/assets/87440350-686a-4ae0-aad9-6127b9ca0930" />

![Example character sheet](docs/images/example-sheet.webp)

## SnapRef image reference (v2)

The [WAI-ANIMA + Turbo workflow](examples/WAI-Anima-Turbo-SnapRef-3View.json) starts with full-body front, side and back views. In the Designer's view selector, choose a preset or select any of the 13 views: six head angles, three full-body angles, clothing front/back, hands and footwear. Each selected view uses the same model path. We tested SnapRef on and off on the GPU with the three full-body views.

1. [SnapRef v3](https://huggingface.co/0ppxnhximxr/snapref-v3/tree/main/comfyui/snapref) — Copy all files into `ComfyUI/custom_nodes/snapref/` with `__init__.py` directly inside it.
2. [snapref_v3_fp8.safetensors](https://huggingface.co/0ppxnhximxr/snapref-v3/resolve/main/snapref_v3_fp8.safetensors?download=true) — Place the file in `ComfyUI/models/loras/` and restart ComfyUI. The supplied workflow uses **SnapRef (Advanced)** in Character & Style mode (`cs`) with **Two characters** off.
3. Choose the reference in **Load Image**. For image-only generation in v2.0.1 or later, turn **SnapRef ON / OFF** on, set the Tagger to manual input and leave the manual prompt empty. In the supplied **cs** mode no trigger word or reference caption is needed. The Designer supplies the view directions. Turn image tagging on if you also want appearance tags. In **style** mode, describe the intended character because the reference supplies only the style.
4. With SnapRef off, use image tagging or enter a description to specify a character. With both off and the manual prompt blank, generation uses just the view and part instructions. If multiple subjects are detected with multiple-subject tags disabled, automatic appearance tags are skipped and explicit part instructions still apply. The standard **Save Image** node saves the sheet.

The SnapRef example starts with character and series name tags off. With both SnapRef and image tagging on, the adapter supplies visual features and the Tagger supplies appearance text. If inferred tags change the outfit, switch off tagging to use the reference alone.

Built-in view prompts describe visible surfaces and screen direction. To request a medical illustration, enter the terminology in your own prompt. With both reference and appearance text disabled, each view can depict a different person.

Existing v1 workflows remain compatible. The original text/tag workflow can run without SnapRef. The default full-body back prompt now asks for a direct rear view showing the back of the head and both heels. You can edit it in **Prompts**.

Faces, clothing, colors, accessories and unseen surfaces may differ from the source. Character/series tags can also bring a familiar costume into the result. This is not an exact image-reproduction workflow.

## Install and open the workflow

1. In your `ComfyUI/custom_nodes` folder, run:

   ```bash
   git clone https://github.com/ukr8b3g-cmyk/Anima-Character-Sheet-Designer.git
   ```

2. Using **ComfyUI's Python environment**, install `requirements.txt` if those packages are missing. Image tagging also requires either `onnxruntime` for CPU, or a compatible `onnxruntime-gpu` setup for CUDA. Use one ONNX Runtime package, not both. These Python dependencies are not installed automatically by the node.
3. Install [Save WEBP Meta](https://github.com/ukr8b3g-cmyk/ComfyUI-save-webp-meta-node), for the original text/tag workflow. The LoRA loader is a standard ComfyUI node; rgthree and Anima Ref Adapter are not required.
4. Download the generation files listed below. Restart ComfyUI and reload the browser after installation/updates.
5. Open the workflow JSON in `examples`, or download the **Workflow ZIP** for your installed version. That ZIP includes the supplied sample image; load it in the standard **Load Image** node, or choose your own image. Copying an image beside the JSON does not install it into ComfyUI's input directory.

Use a recent ComfyUI with native Anima and subgraph support. Local validation used ComfyUI 0.43.0 / frontend 1.57.4. Standard and user-assigned node titles are retained; the supplied subgraph controls follow English/Japanese locale.

### Tagger models: automatic setup or manual installation

**PixAI v1.0 FP16 is recommended and selected by default for its newer data and tag coverage.** The [official PixAI v1.0 model card](https://huggingface.co/pixai-labs/pixai-tagger-v1.0) lists a May 2026 cutoff, while [WD EVA02 Large v3](https://huggingface.co/SmilingWolf/wd-eva02-large-tagger-v3) lists tags through February 28, 2024. Choose **WD EVA02 Large v3** if you prefer the established WD tagging approach or its results. Only the selected Tagger is needed; generation model files above are separate.

![Select PixAI FP16 or WD](docs/images/tagger-models.png)

**Turn on Use Image Input, then select the Tagger model.** The selected model is checked and its missing files are downloaded automatically. This also works from the supplied parent subgraph; you do not have to open the internal Tagger to start the download.

- Only the selected model is acquired: **PixAI FP16 by default**, or **WD** when selected. Valid installed files are reused, including after restarting ComfyUI.
- **Analysis device** selects CPU/CUDA execution; changing it does not trigger a download or switch models.
- Opening a saved workflow with **Use Image Input already ON** also starts this check. Cloning/installing the extension alone does not download weights. Text mode (OFF) needs no Tagger weights.
- If generation starts before setup finishes, the execution path waits for the model files and verifies them before analysis. Concurrent requests do not download the same files twice.

Manual installation and the internal button remain available:

- **Manual:** download every file in the selected row, keep its exact name, and place it in the indicated folder under `ComfyUI/models/anima_tagger` (or your configured shared models directory).
- **Progress / retry:** open the input/model subgraph with its top-right arrow and find **Anima Image Tagger**. Progress, verification, storage path and completion status appear there. **Download selected model** starts or retries acquisition of only that model. The button can also prepare a model while image input is OFF.

![Internal Tagger download/status button](docs/images/tagger-download.png)

The screenshot shows **Model ready**, meaning the selected model is already installed. Downloads verify the pinned file size and SHA-256. Mismatched existing files are reported and are **not silently overwritten**; use the matching files linked below, then recheck. Failed downloads stop and can be retried with the button. Turning image input OFF prevents new automatic requests; a download already started may finish. Acquired dates are shown when recorded; file modification time is a separate value. Images are analyzed locally.

After manually installing, moving or repairing model files, click **Check model files** inside the Tagger. It rechecks the selected model without downloading or generating. Status is also rechecked when loading the workflow or switching models; ordinary status requests reuse completed checks for up to five seconds.

| Tagger | Required files (direct links) | Folder under models/anima_tagger |
|---|---|---|
| **PixAI v1.0 FP16 — recommended/default** | [model_fp16.onnx](https://huggingface.co/Mexes/pixai-tagger-v1.0-onnx-fp32-fp16-int8/resolve/0800778563144a0e6fdf41ddadd84aae3cb0dbcf/model_fp16.onnx) (992,916,002 bytes), [selected_tags.csv](https://huggingface.co/Mexes/pixai-tagger-v1.0-onnx-fp32-fp16-int8/resolve/0800778563144a0e6fdf41ddadd84aae3cb0dbcf/selected_tags.csv), [preprocess.json](https://huggingface.co/Mexes/pixai-tagger-v1.0-onnx-fp32-fp16-int8/resolve/0800778563144a0e6fdf41ddadd84aae3cb0dbcf/preprocess.json) | pixai_v1_fp16 |
| WD EVA02 Large v3 FP32 — alternative | [model.onnx](https://huggingface.co/SmilingWolf/wd-eva02-large-tagger-v3/resolve/b25b82a03f7282e41aa2f257a52c7583b710bd1c/model.onnx) (1,260,435,999 bytes), [selected_tags.csv](https://huggingface.co/SmilingWolf/wd-eva02-large-tagger-v3/resolve/b25b82a03f7282e41aa2f257a52c7583b710bd1c/selected_tags.csv) | wd_eva02_large_v3 |

#### Manual installation: directory layout

Create the folders below if they do not exist, and keep the downloaded filenames unchanged. **Install only your selected Tagger; both models are not required.** The paths below use the standard `ComfyUI/models` directory. If you use a configured shared models directory, use its `anima_tagger` folder instead.

**PixAI v1.0 FP16 — recommended/default**

```text
ComfyUI/
└─ models/
   └─ anima_tagger/
      └─ pixai_v1_fp16/
         ├─ model_fp16.onnx
         ├─ selected_tags.csv
         └─ preprocess.json
```

**WD EVA02 Large v3 — alternative**

```text
ComfyUI/
└─ models/
   └─ anima_tagger/
      └─ wd_eva02_large_v3/
         ├─ model.onnx
         └─ selected_tags.csv
```

Select the installed Tagger in **Anima Image Tagger**, then click **Check model files**. **Model ready** confirms that the selected files passed verification.

Each CSV maps model output positions to tag names. Keep it paired with that model; do not substitute a tag-autocomplete dictionary. PixAI here is an unofficial **FP16 ONNX export** of [official PixAI Tagger v1.0](https://huggingface.co/pixai-labs/pixai-tagger-v1.0), distributed by [Mexes](https://huggingface.co/Mexes/pixai-tagger-v1.0-onnx-fp32-fp16-int8). It is not FP8. INT8 is no longer supported. Weights are not bundled with the extension.

## Quick start: text or image

![Input switch and models](docs/images/input-controls.png)

| Use Image Input | What happens |
|---|---|
| **true / ON** | Standard Load Image → Tagger → appearance tags → new T2I sheet. Connected manual text is ignored. |
| **false / OFF** | Your connected String (Multiline) description → new T2I sheet. No image analysis or Tagger weights are needed. |

In text mode, describe one subject and its appearance: face, hair if applicable, clothing, colors and accessories. Add quality tags yourself if wanted; the node supplies no automatic quality prefix or negative output. Edit the normal negative **CLIP Text Encode** inside the rendering subgraph.

When working without an image, disconnect Load Image: ComfyUI validates a connected image filename even if the image branch is OFF. In image mode, a crop focused on the intended subject can reduce unrelated background or other-person tags, at the cost of omitting features outside the crop.

**Analysis device**: `auto` tries CUDA, then the same selected model on CPU if the GPU backend is unavailable. `cpu` forces CPU; `cuda` requires a working CUDA provider. Auto never switches PixAI to WD or vice versa. Advanced settings contain confidence thresholds (higher values admit fewer tags), raw-tag exclusions and scoped additions; most users can start with defaults.

![Optional identity and multiple-subject switches](docs/images/identity-options.png)

- **Include character names:** add detected character-name tags to portrait/body views. This can improve recognizable identity or pull in a known costume.
- **Include series names:** add detected series/copyright tags where supported. WD has no dedicated copyright category.
- **Allow multiple subjects:** permit analysis of multiple subjects; their features may mix. Leave OFF for a single character sheet.

The original text/tag template has character/series names ON and multiple subjects OFF. New standalone Tagger nodes start with all three OFF. Artist/style tags are not automatically adopted into generation prompts. Preview outputs can be connected to **Preview Any** for inspection.

## Sheet controls

### Layout and view selection

![View selector and presets](docs/images/view-selector.png)

Choose views directly or select a preset: Standard5, Basic4, Turnaround3, Single, 7 views, Head6, Clothing front/back or All13. Clothing shape, Hands and Feet refine the relevant views.

Explicit clothing/hand/footwear choices remove incompatible automatic appearance tags from the affected views. **Auto** retains the extracted outfit, including mixed garment layers. Your manual text, Part prompts, additional tags and original analysis results are preserved. These choices guide generation; they do not guarantee the exact garment or viewpoint.

**Auto / Manual output size controls the finished sheet.** Each view is generated separately, and Assemble places it into the selected layout. The mannequin guide is a composition preview and is not sent to Anima. These UI screenshots were captured during preview development.

### Part prompts: add an appearance instruction

![Part prompt editor](docs/images/part-prompts.png)

Choose a part and add a change, for example **Footwear → `black boots`**, or **Hands / gloves → `fingerless gloves`**. These instructions are added to related selected views. They do **not** replace the view's base prompt. Overall / other applies to portraits and full-body views. Changes save as you type.

### Prompts: inspect or replace the internal view prompt

![Editable base prompt per view](docs/images/prompt-editor.png)

This is a major Anima-specific control. Open **Prompts → Edit view prompts**, choose a view, edit its base prompt and press **Apply**. **Reset this prompt** restores that view's default. Blank overrides are allowed.

For example, the front base prompt describes framing and orientation: `full body, standing, front view, neutral pose, complete subject visible`. Input appearance, relevant Part prompts and settings are added separately. Keep phrases short and separate them with **comma + space**. The settings preview does not include the connected input or the actual run's seed; final per-view prompts are available in `view_records`.

### Style and Settings

![Style options](docs/images/styles.png)

**None** adds no style instruction. Other styles add a rendering direction. Anima remains an illustration model; photographic styles are experimental.

![Generation and sheet settings](docs/images/settings.png)

- **Generation resolution:** size used to render each view. Higher settings can improve detail and increase time/VRAM; enlarging only the finished sheet does not create face detail.
- **Subject:** Auto or an explicit subject category for the generated views.
- **Sheet background:** assembly background color.
- **Saved data (JSON):** advanced state inspection/editing; normally leave it alone.

## Limits and validation

Independent generation can change identity, clothing, left/right orientation and small details between views. Garment-only panels may retain a person/mannequin or become front-facing. Missing source details may be invented. Tagging does not guarantee faithful reproduction, and complex 13-view sheets need visual review.

Inputs are limited to4,000 Unicode code points /16,000 UTF-8 bytes; Part prompts1,000 and each view base prompt2,000 code points. Saved state/config is limited to64KiB. Manual output sizes remain within the installed runtime's limits and at most16,777,216 pixels. These are extension limits, not Anima token limits.

For v1.0.2, **46 Python tests and 25 JavaScript tests** pass, including automatic acquisition, selected-model isolation, subgraph controls, error retry boundaries and reuse of the first download across ComfyUI processes sharing the same model folder. Missing-file cases use small test fixtures; existing installed model weights are not removed or downloaded again. This update does not change generation prompts or sampling, and no new GPU quality claim is made.

Earlier v1.0 validation: Local checks: **39 Python tests +18 JavaScript tests**, UI locale switching, save/reopen and exact API-wiring comparison passed. The supplied sample produced a five-view1824×1072 WebP in44.3s on one local run; cropping and orientation/detail variation remained. This single image/seed is not a general quality or speed guarantee. See [CHANGELOG](CHANGELOG.md).

## License

Original code is MIT-licensed; images, artwork, models and external components have their own rights and terms. See [LICENSE](LICENSE) and [NOTICE](NOTICE.md). Model weights are downloaded separately. Comfy Registry/Manager registration is separate from this GitHub release.
