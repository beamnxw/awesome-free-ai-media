# Awesome Free AI Media

**Free AI for images, video, voices and music — the links, the limits, and the local alternatives.**

Pick a result. Open an existing tool. Start creating.

[Images & video](#local-images--video) · [Voice & music](#local-voice-audio--music) · [Hosted free tiers](#hosted-free-tiers) · [Starter credits](#one-time-starter-credits) · [Free-tier changes](#free-tier-changes-to-know) · [Copy-paste prompts](PROMPTS.md)

**42 resources** · 3 browser apps · 13 ongoing hosted free routes · 1 starter-credit offer · 25 local tools/model projects

## Start here

| I want to… | Open this | Know this first |
| --- | --- | --- |
| Generate an image in a browser | [Perchance](https://perchance.org/ai-text-to-image-generator) | The provider advertises free use without an account; availability and queues can vary. |
| Get a daily image allowance | [Leonardo](https://app.leonardo.ai/) | 150 tokens/day; the token cost varies by feature. |
| Turn text into a voiceover | [TTSMaker](https://ttsmaker.com/) | Free quota and voice-specific limits are shown on the site; a CAPTCHA may be required. |
| Make music to listen to | [Suno](https://suno.com/) | 50 song credits/day; Free has no commercial rights and no monthly download allowance. |
| Run image workflows on my computer | [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | Install a compatible model; its license and hardware requirements are separate. |
| Generate video locally | [Wan](https://github.com/Wan-Video/Wan2.2) | Plan for a model download and suitable GPU resources. |
| Generate speech locally | [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) | Download the model; language support is model-specific. |
| Get a transcript or subtitles | [whisper.cpp](https://github.com/ggml-org/whisper.cpp) | Local setup and a model download are required. |

**Two ways to spend $0 on access:** hosted free tiers have quotas; local tools use your own computer. Local software does not include free hardware or cloud GPU rental. A demo link is a place to try a project, not a promise of unlimited hosted compute.

**Reviewed:** 12 December 2026 (Europe/Moscow). We checked the linked official documentation, pricing pages and model cards. This is a documentation review, not a claim that every generator was run end to end. Each row links to its source.


## Open in your browser

Existing apps with a direct path from a file or script to a result. Local processing still needs a first-use model download and a capable device.

| Resource | Get this result | Open it | Main catch |
| --- | --- | --- | --- |
| **PsyonVox** | Text or documents → spoken audio with Kokoro | [Live app](https://voice.cyberpsyon.com/) · [Source](https://github.com/cyberpsyon/psyonvox) | Browser WASM/WebGPU; model download first. Kokoro language coverage applies. |
| **Backgrone** | Batch photos → removed backgrounds and ZIP | [Source and live-app link](https://github.com/ABCDullahh/backgrone) | Client-side model download; model licenses differ. README documents batches up to 20. |
| **Subvid** | Audio/video → transcript and subtitles | [Source and live-app link](https://github.com/midudev/subvid.app) | Browser Whisper/NLLB; device speed and model download affect processing time. |

## Hosted free tiers

These have ongoing or recurring free access according to the reviewed official pages. Allowances are **not additive across products** unless a provider says so. Account/card facts are included only where confirmed; use the source for current export and usage terms.

| Tool | Make | Free access | Important catch | Official source |
| --- | --- | --- | --- | --- |
| **[Perchance](https://perchance.org/ai-text-to-image-generator)** | Images | Provider advertises free, no-signup generation without a daily credit allowance | Queues/availability vary; commercial rights were not established in this review. | [Generator](https://perchance.org/ai-text-to-image-generator) |
| **[Bing Image Creator](https://www.bing.com/images/create)** | Images | Limited daily guest access; signed-in page advertises 10 Fast creations and unlimited Standard creations | Guest capacity, model and account restrictions apply; signed-in watermark controls are documented on the page. | [Official creator](https://www.bing.com/images/create) |
| **[Leonardo](https://app.leonardo.ai/)** | Images | **150 tokens/day** | Tokens are not image counts. Free-output ownership stays with Leonardo; its FAQ grants users a license including commercial use. | [Pricing and rights](https://leonardo.ai/pricing) |
| **[Krea](https://www.krea.ai/)** | Images, realtime, upscaling | **100 compute units/day; no card required** | Limited upscaling; this does not unlock every premium image/video model. | [Pricing](https://www.krea.ai/pricing) |
| **[Recraft](https://www.recraft.ai/)** | Images and vectors | Limited free credits; current generator page says **100/month**, while other official pages conflict | Free outputs are public, owned by Recraft and **not licensed for commercial use**. Check the dashboard quota. | [Allowance](https://www.recraft.ai/ai-image-generator) · [Rights](https://www.recraft.ai/pricing) |
| **[Raphael AI](https://raphael.app/)** | Images; limited video | Start without account/card; a free account receives unlimited **standard-quality images** | Free outputs have a watermark and personal/noncommercial terms. Unlimited does not cover every model or video. | [Free access](https://raphael.app/about) · [Terms by plan](https://raphael.app/pricing) |
| **[Craiyon](https://www.craiyon.com/)** | Images and edits | Limited free images plus daily edit credits; exact amount unpublished on reviewed pricing | Watermark-free/private/HD benefits are paid. Free commercial use requires attribution under the stated terms. | [Pricing](https://www.craiyon.com/en/pricing) |
| **[Dezgo](https://dezgo.com/)** | Images | Free version without an account, with rate/quality limits | Video and latest premium image models require paid Power Mode. Output rights depend on the selected model. | [Official FAQ](https://dezgo.com/) |
| **[PixVerse](https://pixverse.ai/en/)** | Video | **30 daily credits + 60 signup credits** | Log in to collect; daily credits expire at UTC day-end. Basic output is 540p with watermark. | [Official free-credit details](https://pixverse.ai/en/) |
| **[ElevenLabs](https://elevenlabs.io/)** | Voices and audio | **10,000 shared credits/month** | Free is personal use with attribution; commercial license starts on a paid tier. Free account does not include free video generation. | [Pricing](https://elevenlabs.io/pricing) · [Free-use FAQ](https://elevenlabs.io/video) |
| **[TTSMaker](https://ttsmaker.com/)** | Voiceovers | **20,000 characters/week**; some marked voices do not consume quota | Per-conversion limits vary in displayed UI/docs; CAPTCHA/ads. Download within 30 minutes. Provider allows commercial use. | [Generator](https://ttsmaker.com/) · [Plan limits](https://pro.ttsmaker.com/pricing) |
| **[Stable Audio](https://stableaudio.com/)** | Music and sound effects | **50 credits/month** per current official page | Account needed for personal generation; credit costs differ by output. Current page lists commercial licensing on Free. | [Official plan details](https://stableaudio.com/) |
| **[Suno](https://suno.com/)** | Songs | **50 song credits/day** | Free models/shared queue; **no commercial rights and no monthly song downloads**. Good for experimenting/listening. | [Pricing](https://suno.com/pricing) · [Download guide](https://suno.com/making-a-song-101) |

## One-time starter credits

| Tool | Make | Starter access | Important catch | Official source |
| --- | --- | --- | --- | --- |
| **[LobbyClip](https://www.lobbyclip.com/)** | Two-photo Hotel Lobby-style duo video for friends, couples and pets | **One lifetime 3-second, 480p trial per eligible Google account**, no payment card needed for the trial | Submit during 16:00–10:00 next day, Beijing time (UTC+8), subject to enabled generation and capacity; the trial is reserved even for failed or uncertain tasks. Additional videos, longer durations and 720p are paid. | [Official trial FAQ](https://www.lobbyclip.com/) (checked 2026-12-29; documentation review, no generation test) |
| **[Runway](https://app.runwayml.com/)** | Creative media including video | **125 credits once**; 5 GB asset storage | Credits do not refill monthly. Model, resolution and export access depend on the current Free account. | [Pricing](https://runway.com/pricing) |

## Local images & video

Downloadable applications and model projects. Local compute is your own; hosted services linked by the authors may be paid. **Name the checkpoint when checking its license**: an application's license does not automatically cover its models.

| Project | What it gives you | Setup / hardware | License or status to know |
| --- | --- | --- | --- |
| **[ComfyUI](https://github.com/Comfy-Org/ComfyUI)** | Image/video generation and editing workflows | Model/workflow determines memory needs | App GPL-3.0; model/custom-node licenses separate. Paid partner API nodes are optional. |
| **[Fooocus](https://github.com/lllyasviel/Fooocus)** | Straightforward SDXL generation, inpainting and image prompts | README states 4 GB NVIDIA GPU memory for its minimum setup | App GPL-3.0; checkpoints separate. **Bug-fix-only LTS**. |
| **[Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge)** | SD/SDXL and supported FLUX generation in a WebUI | Memory/offload controls; requirements vary by model | App AGPL-3.0; model licenses separate. |
| **[InvokeAI](https://github.com/invoke-ai/InvokeAI)** | Layered canvas, inpainting and generation workflows | Desktop installation; selected model controls memory needs | App Apache-2.0; model components carry their own terms. |
| **[FLUX.2](https://github.com/black-forest-labs/flux2)** | Images and reference-image editing | klein 4B is the lighter route; README states about 8 GB VRAM | **klein 4B weights Apache-2.0; 9B/dev weights noncommercial**. [Variant matrix](https://github.com/black-forest-labs/flux2#model-overview). |
| **[Z-Image](https://github.com/Tongyi-MAI/Z-Image)** | Text-to-image; few-step Turbo variant | CUDA/offload paths; variant affects memory | Code and official Turbo card Apache-2.0. [Official demo](https://huggingface.co/spaces/Tongyi-MAI/Z-Image-Turbo). |
| **[Qwen-Image](https://github.com/QwenLM/Qwen-Image)** | Image generation, text rendering and related edit models | Large model family; precision/offload matter | Code/base weights Apache-2.0; check variant cards. [Official demo](https://huggingface.co/spaces/Qwen/Qwen-Image). |
| **[Wan2.2](https://github.com/Wan-Video/Wan2.2)** | Text/image-to-video | Official TI2V-5B example: 24 GB VRAM with offload; larger variants need more | Code/official TI2V-5B card Apache-2.0. [Author-linked hosted route](https://wan.video/) has separate access/credits. |
| **[HunyuanVideo-1.5](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5)** | Text/image-to-video | README: NVIDIA/Linux; 14 GB minimum **with offloading** | Custom Tencent license with geographic/commercial conditions, including territory exclusions. [License](https://github.com/Tencent-Hunyuan/HunyuanVideo-1.5/blob/main/LICENSE). |
| **[LTX-2 / 2.5](https://github.com/Lightricks/LTX-2)** | Video with synchronized audio and editing tools | Heavy pipeline; FP8 and CPU/disk offload options | Code Apache-2.0; weights use a separate [community license](https://github.com/Lightricks/LTX-2/blob/main/LICENSE-2_x). Older LTX-Video recommends 2.5 for new work. |
| **[CogVideoX](https://github.com/zai-org/CogVideo)** | Text/image-to-video | Smaller variants have desktop-GPU examples; settings matter | Code/2B weights Apache-2.0; **5B has a separate license and commercial registration conditions**. [Official demo](https://huggingface.co/spaces/zai-org/CogVideoX-5B-Space). |
| **[FramePack](https://github.com/lllyasviel/FramePack)** | Progressive image-to-video via local Gradio | README: RTX 30/40/50, Windows/Linux, at least 6 GB VRAM | Code Apache-2.0; default checkpoint rights need a separate check. Author states there is **no official hosted service**. |

## Local voice, audio & music

Free local access is not a blanket grant for commercial use. Restricted or unclear weight licenses are marked in the final column.

| Project | What it gives you | Open / try | License or status to know |
| --- | --- | --- | --- |
| **[Kokoro](https://github.com/hexgrad/kokoro)** | Lightweight 82M text-to-speech | [Official demo](https://huggingface.co/spaces/hexgrad/Kokoro-TTS); Python and JS/WASM/WebGPU | Code and official 82M weights Apache-2.0. Language coverage varies; Russian is not supported. |
| **[Piper](https://github.com/OHF-Voice/piper1-gpl)** | Lightweight offline text-to-speech | [Voice samples](https://rhasspy.github.io/piper-samples/demo.html); local ONNX engine | Engine GPL-3.0-or-later; **individual voices have separate provenance/licenses**. [Voice licensing](https://github.com/OHF-Voice/piper1-gpl/blob/main/docs/LICENSING.md). |
| **[Chatterbox](https://github.com/resemble-ai/chatterbox)** | Expressive speech, multilingual synthesis and voice cloning | [Official multilingual demo](https://huggingface.co/spaces/ResembleAI/Chatterbox-Multilingual-TTS); CPU/CUDA/MPS paths | Code/main weights MIT; generated audio includes watermarking. |
| **[Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS)** | Narration, reference-voice cloning and voice design | [Official demo](https://huggingface.co/spaces/Qwen/Qwen3-TTS); CUDA-oriented examples | Code and named Base model Apache-2.0; check the selected checkpoint. |
| **[Fish Speech](https://github.com/fishaudio/fish-speech)** | Multilingual and expressive speech | Local Python/WebUI; [hosted product](https://fish.audio/) has separate pricing | **Source-available, conditional license**; code is Fish Audio Community License, S2-Pro weights Research License. Hosted services require separate permission. |
| **[Whisper](https://github.com/openai/whisper)** | Transcription and speech-to-English translation | Local Python/PyTorch + FFmpeg; choose a model size | Official code **and weights MIT**. Larger models benefit from GPU. |
| **[faster-whisper](https://github.com/SYSTRAN/faster-whisper)** | Batch transcription with CTranslate2 | Python, CPU INT8 or compatible NVIDIA stack | Implementation/original Whisper weights MIT; third-party checkpoints may differ. A library, not a browser app. |
| **[whisper.cpp](https://github.com/ggml-org/whisper.cpp)** | Local transcription across desktop/mobile/browser | [Official WASM demo](https://ggml.ai/whisper.cpp/); C/C++, CPU/Metal/GPU backends | Implementation/Whisper weights MIT. The example browser demo documents a 120-second input limit. |
| **[MusicGen / AudioCraft](https://github.com/facebookresearch/audiocraft)** | Prompt-to-music and melody-guided generation | [Official demo](https://huggingface.co/spaces/facebook/MusicGen); local PyTorch/Gradio | **Code MIT; weights CC-BY-NC-4.0**. GPU recommended for larger models. |
| **[ACE-Step 1.5](https://github.com/ACE-Music/ACE-Step-1.5)** | Songs, instrumental music, editing and remixing | [Official demo](https://huggingface.co/spaces/ACE-Step/Ace-Step-v1.5); local WebUI | Code/main model MIT; separately downloaded components retain their licenses. Hardware needs vary by variant. |
| **[Demucs](https://github.com/adefossez/demucs)** | Split audio into vocals, drums, bass and other stems | [Official samples](https://ai.honu.io/papers/htdemucs/index.html); local CPU/CUDA CLI | **Code MIT; trained-weight rights unclear in author's README**. Maintenance is slow; no new features planned. |

## Local image cleanup

| Project | What it gives you | Setup | License or model catch |
| --- | --- | --- | --- |
| **[Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN)** | Image upscaling/restoration with photo/anime checkpoints | Python or linked NCNN/Vulkan desktop route; tiling controls memory | Code BSD-3-Clause. Check the selected weights and optional restoration dependencies separately. [Model zoo](https://github.com/xinntao/Real-ESRGAN/blob/master/docs/model_zoo.md). |
| **[rembg](https://github.com/danielgatis/rembg)** | Background removal through local CLI/library | CPU/GPU; explicitly select a local model, e.g. `u2net` | Code MIT. **Default BRIA RMBG-2.0 commercial use needs a paid agreement**; other weights have their own terms. Cloud backends are optional and may cost money. |

Full documentation-review notes and additional source links: [SOURCES.md](SOURCES.md).


## Free-tier changes to know

Some popular recommendations no longer match what a new user gets:

| Service | What the current official page says | Source |
| --- | --- | --- |
| Ideogram | New accounts created since 26 November 2026 receive no free credits. Some older accounts or creator-badge accounts may still receive weekly credits. | [Official access guide](https://ideogram.ai/agents/agent-access) · [Quick start](https://docs.ideogram.ai/quick-start-guide) |
| Pika | The Free account has no included monthly credits; generation requires purchased credits. A $0 account is not a recurring free-generation allowance. | [Official pricing](https://pika.art/pricing) |
| Suno | Free generation credits do not mean unlimited downloadable songs: the current plan lists no monthly song downloads and no commercial rights. | [Official pricing](https://suno.com/pricing) |

These notices are not extra entries in the resource count.

## How to use this collection

1. Choose hosted access if you want to start in a browser; choose local tools if you want control over inference and have suitable hardware.
2. Read the limit or license column before investing time in a tool. An open-source application can load weights under a different license.
3. Follow the official link. Use [PROMPTS.md](PROMPTS.md) if you need a starting prompt.
4. For hosted products, check the live plan again before paying, publishing commercially or assuming a recurring quota.

No affiliate links. No bundled model weights. No repackaged installers. The tools remain with their original authors; this repository provides original summaries and links.

## Keep it useful

Found an expired free tier, a better official demo or a license change? [Open an issue](https://github.com/beamnxw/awesome-free-ai-media/issues) with the official source and the date. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and credit

The original text in this collection is [MIT licensed](LICENSE). Linked software, model weights, websites and generated outputs keep their own licenses and terms. Inclusion is not affiliation or endorsement.
