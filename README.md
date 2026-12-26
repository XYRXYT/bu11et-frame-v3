<p align="center">
  <img src="assets/bu11et-frame.png" alt="Bu11et Frame V3" width="100%">
</p>

<p align="center">
  <strong>Roblox thumbnail LoRA for FLUX 3 Image Klein Base</strong><br>
  Checkpoint 4 &nbsp; · &nbsp; 1920 × 1080 &nbsp; · &nbsp; ComfyUI
</p>

<p align="center">
  <strong><a href="https://github.com/XYRXYT/bu11et-frame-v3/releases/download/v3.0.0/Bu11et-Roblox-GFX-v3.safetensors">Download model (1.29 GB)</a></strong> &nbsp; / &nbsp;
  <a href="https://github.com/XYRXYT/bu11et-frame-v3/blob/v3.0.0/Bu11et-Frame-V3.json">Workflow</a> &nbsp; / &nbsp;
  <a href="https://github.com/XYRXYT/bu11et-frame-v3/blob/v3.0.0/FRAME.txt">AI prompt</a>
</p>

## Set up Frame

Use [ComfyUI](https://github.com/Comfy-Org/ComfyUI) with FLUX 3 support. The workflow uses built-in nodes and runs locally without an API key.

Download the **Frame V3** adapter above. Get the other three files from [Black Forest Labs on Hugging Face](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy/tree/main). Sign in and accept the model terms if prompted. Choose **Klein Base BF16**.

| File | Folder under `ComfyUI/models/` |
| --- | --- |
| `Bu11et-Roblox-GFX-v3.safetensors` | `loras/` |
| `flux3-image-klein-base-bf16.safetensors` | `diffusion_models/` |
| `qwen3vl_4b_bf16.safetensors` | `text_encoders/` |
| `flux2-vae.safetensors` | `vae/` |

Restart ComfyUI. Open the [workflow file](Bu11et-Frame-V3.json), click **Download raw file**, then drag the JSON onto the canvas. Press **Run** to try the built-in scene.

## Write a prompt

Start the positive prompt with `b11gfx` once. Describe who is doing what, where the camera is, and how the light hits the subject.

For help, give [FRAME.txt](FRAME.txt) to an AI assistant as its instructions. Send a brief to expand it, or send an image to a vision assistant for a caption. Paste the resulting paragraph into **Bu11et Frame / Positive prompt**. The workflow generates from text.

<details>
<summary>Render settings and SHA-256</summary>

The workflow uses strength `1.0`, 25 steps, CFG `3.5`, Euler and the simple scheduler. It crops four pixels from the top and bottom of a 1920 × 1088 render. Change the seed for another composition.

```text
15e61af97f4cee4f45409420f9a38e882eb02fbf3dfb5946decaaa58163ded25
```
</details>

## Model notice

Bu11et Interactive modified FLUX 3 Image Klein Base by training this LoRA. Black Forest Labs Inc. grants model rights directly to recipients under the [FLUX Kommunity License v.1.0](https://github.com/XYRXYT/bu11et-frame-v3/blob/v3.0.0/LICENSE.md). This is an independent Bu11et release.

> This FLUX Model is licensed by Black Forest Labs Inc. under the FLUX Kommunity License. Copyright Black Forest Labs Inc. IN NO EVENT SHALL BLACK FOREST LABS INC. BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH USE OF THIS MODEL.

<p align="center"><strong>Bu11et Interactive</strong></p>
