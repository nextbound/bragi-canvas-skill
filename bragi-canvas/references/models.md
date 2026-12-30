# Bragi Canvas — model catalogue

This is a snapshot of the hardcoded model catalogue (`plugin/src/models/`). The authoritative list for a given session is whatever `list_models` returns — it filters by which provider keys the user has configured and which provider-model pairs are connected in settings. Use this doc only to *understand* each model's purpose and typical params.

Model IDs below are exact strings to pass as `modelId` in `generate`.

---

## Image models

| Model | `modelId` | Providers | Modes | Key params |
|-------|-----------|-----------|-------|-----------|
| GPT Image 2 | `gpt-image-2` | OpenAI / fal.ai / TokenRouter / APIMart / SVRouter | text-to-image (accepts upstream image refs) | `aspectRatio` (15 + Auto), `imageSize` (Auto/1K/2K/4K), `quality` (Auto/Low/Medium/High) |
| GPT Image 2 (Official) | `gpt-image-2-official` | APIMart / SVRouter | text-to-image | same controls as GPT Image 2; the official channel honors `quality` |
| GPT Image 2.6 (plugin 1.51.0+) | `gpt-image-2.6` | APIMart | text-to-image (up to 16 image refs) | `variant` (flare/sunburst), `aspectRatio` (15 + Auto), `imageSize` (1K/2K/4K), `quality` (Auto/Low/Medium/High/Extra high/Max) |
| GPT Image 2.5 | `gpt-image-2.5` | APIMart / SVRouter | text-to-image (accepts up to 16 image refs) | `variant` (flare/sunburst), `aspectRatio` (15 + Auto), `imageSize` (1K/2K/4K), `quality` (Auto/Low/Medium/High/Extra high/Max) |
| Muse Image (1.54.0+) | `muse-image-ext` | APIMart | text-to-image (0–9 ordered image refs) | `aspectRatio` (Auto + 7 ratios) |
| Kling 4.0 long image (1.53.0+) | `kling-v4-long-image` | APIMart | image-ref-to-image (1–3 product images) | `length` (short/medium/long), `resolution` (1K/2K) |
| Nano Banana Pro | `nano-banana-pro` | Gemini / fal.ai / TokenRouter / APIMart / SVRouter | text-to-image | `aspectRatio` (10), `imageSize` (1K/2K/4K), `background` (Auto/Transparent on 1.67.1+) |
| Nano Banana 2 | `nano-banana-2` | Gemini / fal.ai / TokenRouter / APIMart / SVRouter (1.79.0+) | text-to-image | `aspectRatio` (14), `imageSize` (512/1K/2K/4K) |
| Nano Banana 3 (1.58.0+) | `nano-banana-3` | Gemini Developer API (paid tier) / SVRouter (1.79.0+) | text-to-image (optional ordered image refs) | `aspectRatio` (10), `imageSize` (1K/2K/4K), `background` (Auto/Transparent on direct Gemini only) |
| Grok Imagine | `grok-imagine` | xAI / fal.ai | text-to-image, image-ref-to-image | xAI Image 2.0: `aspectRatio` (14 incl. Auto), `resolution` (1K/2K), `quality` (Low/Medium); fal.ai keeps 9 legacy ratios |
| Midjourney | `midjourney` | Legnext / APIMart | text-to-image | `version`: `v8.2` or `niji-7`, plus `niji-8` and `v9` on APIMart. Other controls depend on the selected version and provider. |
| Luma Uni-1 | `luma-uni-1` | Luma | text-to-image, image-ref-to-image | `aspectRatio` (5) |
| FLUX.2 Klein 9B | `flux-2-klein-9b` | BFL / Runpod / fal.ai | text-to-image, image-ref-to-image | `aspectRatio` (9), `targetLongEdge` (1K/2K/3K; Runpod/fal max 2K) |
| Seedream 5.5 | `seedream-5.5` | BytePlus / SVRouter / BeatAPI (1.77.0+) | text-to-image (accepts up to 10 image refs) | `aspectRatio` (8), `resolution` (1K/1.5K/2K/UHD), `background` (auto/transparent/opaque), `output_format` (png/jpeg) |
| Seedream 5.0 Pro | `seedream-5.0-pro` | Volcengine / BytePlus / SVRouter (after 1.76.2) | text-to-image (accepts up to 10 image refs) | `aspectRatio` (8), `resolution` (1K/1.5K/2K), `optimizeMode` (Standard/Fast) |
| Seedream 5.0 Flash | `seedream-5.0-flash` | Volcengine / BytePlus / SVRouter (after 1.76.2) | text-to-image (accepts up to 10 image refs) | `aspectRatio` (8), `resolution` (1K/1.5K/2K) |
| Seedream 5.0 | `seedream-5.0` | Volcengine | text-to-image | `aspectRatio` (8), `resolution` (2K/3K) |
| Seedream 5.0 Lite | `seedream-5.0-lite` | Volcengine / BytePlus / SVRouter | text-to-image | `aspectRatio` (8), `resolution` (2K/3K/4K) |
| Seedream 4.5 | `seedream-4.5` | Volcengine / TokenRouter | text-to-image | `aspectRatio` (8), `resolution` (2K/4K) |
| Z-Image Spicy | `z-image-spicy` | MuleRouter | text-to-image | `aspectRatio` (1:1, 2:3, 3:2, 3:4, 4:3, 4:5, 5:4, 9:16, 16:9), `prompt_extend` |
| Qwen Image Edit Spicy | `qwen-image-edit-spicy` | MuleRouter | image-ref-to-image | requires one upstream image |

GPT Image 2's OpenAI and OpenAI-compatible image routes convert `imageSize` + `aspectRatio` into a concrete pixel `size`; APIMart and SVRouter's GPT Image 2 family send the selected aspect ratio as `size` and the same tier as `resolution`. APIMart's stable `gpt-image-2` Bragi model ID routes to the official upstream model ID so `quality` is honored. `gpt-image-2-official` remains a separate Bragi model for explicitly selecting the APIMart/SVRouter official channel; the non-official SV gateway route deliberately does not forward the OpenAI `quality` enum. SVRouter Nano Banana Pro, 2 and 3 use the gateway aspect-ratio `size` + `resolution` payload shape.

GPT Image 2.6, introduced in plugin 1.51.0, uses the same still-image interaction on APIMart only. Its `variant` picks `gpt-image-2.6-flare` (default) or `gpt-image-2.6-sunburst`. Use it only when the installed plugin reports `gpt-image-2.6` in `list_models` after explicit enablement. GIF, SVG, masks, markup, and complexity controls are not supported in Bragi.

GPT Image 2.5 is one Bragi model with two upstream builds behind the `variant` param: `flare` (faster, the default) and `sunburst` (editing precision). It reuses the APIMart `size` + `resolution` payload shape but has no Auto size tier and adds two quality tiers (`xhigh`, `max`); both builds honor `quality` and accept up to 16 reference images via `image_urls`. Pass `variant` in `params` — the bare `gpt-image-2.5` id is not callable upstream, so Bragi appends the selected build for you. Like GPT Image 2, it takes ordered upstream image nodes while keeping MCP mode `text-to-image`.

The SVRouter pairing uses the same catalog model and variant control,
routing to `sv-gpt-image-2.5-flare` or `sv-gpt-image-2.5-sunburst`. Configure the
SVRouter gateway token in Bragi, not the upstream APIMart key. Adding this pairing
does not enable the model or change an existing APIMart selection; connect and
select SVRouter explicitly in settings. The gateway submits asynchronous image
tasks and returns public result URLs, which Bragi downloads without gateway auth.

Seedream 5.5 uses `dola-seedream-5-5-261028`. It returns one image from text and up to 10 ordered upstream images. Use PNG (the default) with `background: "transparent"`. UHD uses explicit dimensions up to 8,294,400 pixels, including 3840 × 2160 for 16:9. Through SVRouter (`sv-seedream-5.5`, plugin 1.52.0+) the same sizes, `background`, and `output_format` apply; select SVRouter explicitly in settings.

With BeatAPI (1.77.0+), Seedream 5.5 uses the fixed API ID `seedream-5.5`, one image per request, up to 10 ordered image references, and 1K, 1.5K or 2K. UHD, background and format controls are unavailable on this route. Enable the provider pairing explicitly.

Seedream 5.0 Pro and Flash each produce one image from text plus up to 10 ordered upstream image refs. Lite and 4.5 accept up to 14. Keep MCP mode `text-to-image` for all Seedream models. Pro and Flash cap output at 2K and default to JPEG. Only Pro takes `optimizeMode: "fast"`. In plugin releases after 1.76.2, SVRouter (`sv-seedream-5.0-pro`, `sv-seedream-5.0-flash`) offers the same sizes and Pro speed choice; select SVRouter explicitly in settings and confirm it with `list_models`.

Choose a version next to **Midjourney** in the generator, or use `params.version` with MCP. On Legnext, V8.2 Standard omits `--hd`. V8.2 HD appends `--hd` and is billed by Legnext at 1.5x the Standard rate. Explicit prompt flags take precedence over catalog parameters on Legnext.

On APIMart, V8.2 and niji 8 offer Standard or HD, Relax or Fast, and Default or Raw. Niji 7 also offers Turbo. V9 (1.81.0+) supports Fast only, Standard or HD, and an independent Thinking control (`thinking: "on"`), which increases cost. To use ordered upstream images as style references, pass `reference_kind: "style"`. The default `"image"` treats them as image prompts. APIMart saves the returned candidates separately on the canvas.

FLUX.2 Klein 9B supports text-to-image and single reference image generation through BFL, Runpod, or fal.ai. BFL accepts up to 3K long edge; Runpod and fal.ai are capped at 2K. Steps, guidance and safety settings use fixed provider defaults and are not exposed as parameters.

GPT Image 2 accepts ordered upstream image nodes as references while keeping MCP mode `text-to-image`; do not pass `image-ref-to-image` for this model. Through MCP, connect each image node to the prompt node with `toEnd: "arrow"`, then call `generate` on the prompt node; Bragi waits for the newly imported edge state before reading the images. When GPT Image 2 uses TokenRouter, Bragi keeps those image refs inline and uploads them as multipart files to `/v1/images/edits`; TokenRouter ModelArk Asset IDs are only for Seedance refs.

Nano Banana 3 is an opt-in Gemini Developer API model available starting in Bragi Canvas 1.58.0. Use `nano-banana-3` only when `list_models` advertises it. Connect up to 14 image nodes to a prompt node and use `text-to-image`. Bragi sends the images inline in canvas order, with a combined 20 MB request limit including the encoded images and prompt. Each generation saves one final raster image. Defaults are `aspectRatio: "1:1"` and `imageSize: "1K"`. Starting in 1.67.1, choose `background: "transparent"` to request a PNG with an alpha channel. Omit it or use `background: "auto"` to retain the default behavior. Only pass this parameter when `list_models` advertises it. Through SVRouter (1.79.0+), Nano Banana 2 and 3 accept up to 14 ordered image references via Bragi Relay; the gateway fetches and encodes them. Nano Banana 3 transparency remains direct Gemini only. SVRouter returns an accepted task ID and supports **Resume checking** after the ten-minute pause, including after restart.

MuleRouter Z-Image Spicy maps the selected `aspectRatio` to fixed dimensions inside MuleRouter's 256–1536 px range, then submits an async CarrotHub image task internally. Qwen Image Edit Spicy uses only the first ordered upstream image. Bragi waits for completion and writes the returned image URL to the canvas.

---

## Video models

| Model | `modelId` | Providers | Modes | Key params |
|-------|-----------|-----------|-------|-----------|
| Seedance 2.6 (plugin 1.69.0+) | `seedance-2.6` | BytePlus / SVRouter (plugin 1.72.0+) / BeatAPI (1.77.0+) | text-to-video, first-frame, first-last-frame, image-ref, video-ref, video-edit, video-extend | `duration`, `ratio`, `resolution`, `generate_audio`, `output_format` |
| Seedance 2.6 Flash (plugin 1.80.0+) | `seedance-2.6-flash` | BytePlus | text-to-video, first-frame, first-last-frame, image-ref, video-ref, video-edit, video-extend | `duration`, `ratio`, `resolution` (480p/720p/1080p), `generate_audio`, `output_format` |
| Seedance 2.5 | `seedance-2.5` | Volcengine / BytePlus / SVRouter / APIMart (since 1.57.0) | text-to-video, first-frame, first-last-frame, image-ref, video-ref; edit and extend through Volcengine, BytePlus, or SVRouter | `duration`, `ratio`, `resolution`, `generate_audio`; `output_format` through Volcengine, BytePlus, or SVRouter |
| Seedance 2.5 Flash (since 1.57.0) | `seedance-2.5-flash` | APIMart | text-to-video, first-frame, first-last-frame, image-ref, video-ref | `duration` (4–30s), `ratio`, `resolution` (480p/720p), `generate_audio` |
| Seedance 2.0 | `seedance-2.0` | Volcengine / BytePlus / fal.ai / TokenRouter / Token360 / SVRouter / APIMart (since 1.57.0) | text-to-video, first-frame, image-ref, video-ref; first-last-frame through APIMart | `duration` (4–15s or Auto through existing providers), `ratio`, `resolution` (480p/720p/1080p/4k), `generate_audio` |
| Seedance 2.0 Fast | `seedance-2.0-fast` | Volcengine / BytePlus / TokenRouter / Token360 / APIMart (since 1.57.0) | text-to-video, first-frame, image-ref, video-ref; first-last-frame through APIMart | `duration` (4–15s or Auto through existing providers), `ratio`, `resolution` (480p/720p), `generate_audio` |
| Seedance 2.0 Mini (since 1.57.0) | `seedance-2.0-mini` | APIMart | text-to-video, first-frame, first-last-frame, image-ref, video-ref | `duration` (4–15s), `ratio`, `resolution` (480p/720p), `generate_audio` |
| Wand Vega 1.0 Lite (unreleased) | `wand-vega-video-1.0-lite` | TokenHub Singapore | text-to-video, first-frame, first-last-frame, reference-to-video | `duration` (4–15s), `ratio`, `resolution` (768P default) |
| Wand Vega 1.0 Pro (unreleased) | `wand-vega-video-1.0-pro` | TokenHub Singapore | text-to-video, first-frame, first-last-frame, reference-to-video | `duration` (Auto or 4–15s), `ratio`, `resolution` (720P default) |
| Wand Vega 1.5 Lite (unreleased) | `wand-vega-video-1.5-lite` | TokenHub Singapore | text-to-video, first-frame, first-last-frame, reference-to-video | `duration` (Auto or 2–30s), `ratio` (no 21:9), `resolution` (720P default) |
| Wand Vega 1.5 Pro (unreleased) | `wand-vega-video-1.5-pro` | TokenHub Singapore | text-to-video, first-frame, first-last-frame, reference-to-video | `duration` (Auto or 4–30s), `ratio`, `resolution` (720P default) |
| Wand Vega 1.0 Max (unreleased) | `wand-vega-video-1.0-max` | TokenHub Singapore | text-to-video, reference-to-video (audio only) | `duration` (Auto or 4–15s), `ratio`, `resolution` (720P default) |
| Kling 4.5 Preview (1.73.0+) | `kling-4.5-preview` | APIMart (`kling-v4.5-preview`) | text-to-video, first-frame, first-last-frame | `duration` (3–45s), `resolution` (480p/1080p), `aspect_ratio` (text only); always includes audio |
| Kling 4.0 | `kling-4.0` | APIMart | text-to-video, first-frame, first-last-frame, keyframes, image-ref, video-ref, video-edit, video-extend | `duration` (3–30s), `resolution` (720p/1080p), `aspect_ratio`, `edit_duration` (source/3–30s), `audio_setting`; always stereo audio |
| Kling 3.0 | `kling-3.0` | Kling / Pika / APIMart / fal.ai / TokenRouter / SVRouter | provider-dependent | `duration` (5/10s), `aspect_ratio`; Pika hides the quality selector; APIMart is Motion Control only |
| Kling 3.0 Omni | `kling-3.0-omni` | Kling / APIMart | text-to-video, first-frame, first-last-frame, image-ref, video-ref, video-edit | `duration` (3–15s), `aspect_ratio`, `mode` (std/pro/4k), `multi_shot` (default true), mode-specific audio control |
| Kling 2.6 | `kling-2.6` | Kling / TokenRouter | same as 3.0 | same |
| HappyHorse 1.1 | `happyhorse-1.1` | DashScope | text-to-video, first-frame, image-ref, video-edit | `resolution` (480P/720P/1080P; video-edit 720P/1080P only), `ratio` (9 values, t2v + image-ref only), `duration` (3-15s, not video-edit), `audio_setting` (video-edit only) |
| Wan 3.0 | `wan-3.0` | DashScope | text-to-video, first-frame, first-last-frame, image-ref, video-ref | `variant`: standard/prime (plugin 1.45.0); `resolution` (480P/720P/1080P), `ratio` (Adaptive + 5 fixed ratios), `duration` (Auto/2–30s), `audio` |
| Vidu Q4 Preview (plugin 1.45.0) | `vidu-q4-preview` | APIMart | first-frame, image-ref | `duration` 3–16s, `resolution` 540p/720p/1080p/2K/4K, `aspect_ratio` (image-ref only), `audio`, `seed` |
| Wan 2.7 | `wan-2.7` | DashScope / MuleRouter | provider-dependent (see note) | DashScope: `resolution` (720P/1080P), `ratio`, `duration` (2–15s), `prompt_extend`, `audio_setting` (video-edit only). MuleRouter: `resolution` (720p/1080p), `duration`, `prompt_extend` (no `ratio`) |
| Veo 3.1 | `veo-3.1` | Gemini / fal.ai / SVRouter | provider-dependent; Gemini/fal include text-to-video, first-frame, first-last-frame, image-ref (≤3); SVRouter exposes text-to-video + first-frame | `durationSeconds` (4/6/8s), `aspectRatio` (16:9/9:16), `resolution` (720p/1080p) |
| Veo 3.1 Lite | `veo-3.1-lite` | Gemini | text-to-video, first-frame (no image-ref) | same as 3.1 |
| Grok Video | `grok-video` | xAI / fal.ai / SVRouter | provider-dependent; xAI Video 1.5 adds video-edit, fal.ai/SVRouter keep text-to-video, first-frame, image-ref, video-extend | `duration` (xAI 1–15s; extend 2–10s), `aspect_ratio` (7), `resolution` (480p/720p/1080p; image-ref max 720p) |
| MiniMax-H3 | `minimax-h3` | APIMart / Pika | text-to-video, first-frame, first-last-frame, image-ref, video-ref | `duration` (4–15s), `resolution` (2K/768P), `aspect_ratio` (Adaptive + 6 fixed ratios), `watermark` |
| PixVerse V7 (check list_models) | `pixverse-v7` | APIMart | text-to-video, first-frame, reference-to-video | `duration` (3–60s), `resolution` (480p/720p/1080p/2k), `aspect_ratio`, `audio` off by default |
| Muse Video (1.53.0+) | `muse-video-ext` | APIMart | text-to-video, image-ref | `duration` (2–10s, default 10), `resolution` (720p), `aspect_ratio` (Auto + 7 ratios); output includes audio |
| Muse Video 2.0 Ext (1.65.0+) | `muse-video-2-ext` | APIMart | text-to-video, first-frame, first-last-frame, image-ref | `duration` (4–30s, default 10), `resolution` (`720p`), `aspect_ratio` (Auto + 8 ratios), `generate_audio` (`true` by default or `false`) |
| Happywan (1.55.0+) | `happywan` | Pika | reference-to-video | `duration` (2–45s or Auto), `resolution` (480p/720p/1080p), `aspect_ratio` (Adaptive or fixed), `generate_audio`, `watermark` (MCP) |
| Happywan (1.56.0+) | `happywan` | DashScope Model Studio | text-to-video, first-frame, first-last-frame, reference-to-video | `version` (1.76.0+: `standard` or `prime`), `resolution` (480p/720p/1080p for both, plus `4k` or `4k-hdr` for Prime). |
| Happywan (1.78.0+) | `happywan` | SVRouter (Standard only) | text-to-video, first-frame, first-last-frame, reference-to-video | `version` (standard), `duration` (2–45s or Auto), `resolution` (480p/720p/1080p), `aspect_ratio`, `generate_audio`, `watermark` (MCP) |
| MAGI-2 | `magi-2` | Higgsfield / Pika / Sand AI / MachGen when advertised | text-to-video; first-frame, first-last-frame, and reference-to-video when listed | `duration` (4–30s, default 5), `resolution` (1080p), `aspect_ratio` (21:9, 16:9, 4:3, 1:1, 3:4, 9:16), `generate_audio` (on by default), `seed` (MCP) |
| MAGI-2.5 | `magi-2.5` | MachGen | text-to-video; first-frame; first-last-frame; reference-to-video | `duration` (4–30s or Smart), `resolution` (1080p), `aspect_ratio` (including adaptive), `generate_audio`, `seed` (MCP) |
| Fast H3 Omni | `fast-h3-omni` | SVRouter | text-to-video, first-frame, first-last-frame, image-ref | `seconds` (5.875/8/10.125/12.25/14.375), `canvas` (16:9/1:1/9:16/4:3), `seed` |
| Omni-Flash-Ext | `omni-flash-ext` | APIMart / SuChuang | text-to-video, first-frame, multi-image-ref, video-ref | `duration` (4/6/8/10s), `resolution` (720p/1080p/4k), `aspect_ratio` (16:9/9:16) |

**All video generations are async.** `generate` returns `generation_started` and the result lands on the canvas minutes later.

TokenHub support is available in Bragi Canvas 1.60.0 and later. Configure the Singapore key and enable each Wand Vega model in Bragi before using its `list_models` entry. All five also offer 480P, 1080P, 2K, and 4K. Duration defaults to 5 seconds and Auto is `"-1"` where offered. Ratio defaults to `adaptive` with 21:9, 16:9, 4:3, 1:1, 3:4, and 9:16 where offered.

Wand Vega reference-to-video accepts up to 9 images, 3 videos, and 3 audio files, with a maximum of 12 files total. Wand Vega 1.0 Pro requires at least one image or video with audio references. Max accepts up to three audio files and its image reference feature requires asset-group configuration that this candidate does not expose. Frame modes take exactly one image or two ordered images. The candidate excludes 1.5 Pro draft and final linking, Max conversations, and asset-group creation.

Fast H3 Omni requires plugin 1.43.0 and a deployed SVRouter Reactor
worker/channel. Its gateway model ID is `sv-fast-h3-omni`; do not pass
that provider ID as the MCP catalog `modelId`. Keep `seconds` fractional: these
are exact allowed clip lengths, not rounded whole-second durations. Canvas
selects fixed output dimensions; arbitrary resolution and video references are
unsupported. Image-reference generation takes up to nine images and three
ordered audio references (native prompt tokens `<Picture 1>`, `<Audio 1>`, and so on). Frame modes also
require an appearance reference image. Each job has an independent bounded GPU
session; output duration differs from billable GPU time. Bragi downloads the
completed MP4 from the authenticated gateway content endpoint and retains the
accepted task for normal resume checking. As of 1.43.0, a completed live MP4
remains unverified after an upstream GPU execution failure. Do not interpret
offline client tests as proof of gateway deployment or upstream availability.

HappyHorse 1.1 is aggregated on DashScope: the mode picks the upstream id (`happyhorse-1.1-t2v` / `-i2v` / `-r2v`, and `happyhorse-1.0-video-edit` for video-edit, because Alibaba ships no 1.1 editing build). `first-frame` takes exactly one image and ignores `ratio`; `image-ref` takes 1-9 reference images; `video-edit` takes one upstream video plus 0-5 reference images and follows the source clip's length, so it exposes neither `duration` nor `ratio`. Reference media goes up as Bragi Relay HTTPS URLs, and the model, endpoint, and API key must all belong to the region the DashScope base URL points at.

xAI keeps the stable Bragi IDs `grok-imagine` and `grok-video`. Image requests use `grok-imagine-image-2.0`. The xAI video entry is aggregated: text, first-frame, and reference generation use `grok-imagine-video-1.5`, while the official edit and extension endpoints still require `grok-imagine-video` because xAI rejects those operations on 1.5. Grok Image 2.0 edits accept 1–3 ordered upstream images; Auto ratio omits `aspect_ratio` so edits follow the first image. Grok Video 1.5 text/first-frame generation supports 1080p and reference-to-video accepts 1–7 images at up to 720p. Video edit and extension each require exactly one upstream video; edit inherits duration/ratio/resolution, while extension sends only a 2–10 second extension duration. Always read the provider-effective modes and params from `list_models` because fal.ai and SVRouter keep their existing routes.

Seedance 2.6 uses [BytePlus ModelArk](https://docs.byteplus.com/en/docs/modelark/seedance-2-6) model `dreamina-seedance-2-6-261215`. Enable it explicitly and use the configured BytePlus connection. It offers 720p, 1080p, and 4K, 4–30 seconds or Auto, and MP4 or MOV. It does not offer 480p or Draft. Use Adaptive for frame, edit and extend modes and Auto duration for edit. It accepts up to 30 images, 10 videos and 10 audio references. Reference video and audio each have a total 30-second limit. Bragi selects the upstream reference/edit/extend operation from the requested mode; still write an explicit edit/extend instruction.

Seedance 2.6 Flash (1.80.0+) uses the separate BytePlus ModelArk ID `dreamina-seedance-2-6-flash-261215`. Enable it explicitly. It supports 480p, 720p, and 1080p (10-bit HEVC at 1080p), but no 4K or Draft. The same task modes, Auto or 4–30 seconds, MP4/MOV, and adaptive ratio constraints apply; reference limits are 10 images, 5 videos and 5 audio clips. Accepted tasks use the persistent queue and pause checking after ten minutes; resume the original task, not a new generation.

Starting in plugin 1.72.0, Seedance 2.6 can also run through SVRouter (`sv-seedance-2.6`) after the user enables that pairing. It has the same modes, resolutions, durations, formats and reference limits as BytePlus. The gateway refuses 480p and Draft before charging. 4K runs one task at a time per gateway account, so further 4K tasks wait in the provider queue.

BeatAPI (1.77.0+) offers Seedance 2.6 at 720p, 1080p or 4K, with 4–30 whole seconds, audio on or off, and MP4 output. Video edit retains the source duration; video extension generates the requested continuation length. No Draft or format option. Reference video duration contributes to billed seconds. Use the provider-effective options from `list_models`.

Seedance 2.5 uses upstream model `doubao-seedance-2-5-260628` on Volcengine, `dreamina-seedance-2-5-260628` on BytePlus, and `sv-seedance-2.5` through SVRouter. It accepts up to 30 reference images, 10 reference videos, and 10 reference audio clips; audio-only reference generation is supported by selecting `video-ref`. First-frame and first-last-frame modes require exactly one or two ordered upstream images and cannot be mixed with other reference media. Video edit and video extend require an upstream video. First-frame, first-last-frame, video-edit, and video-extend require `ratio: "adaptive"`; video-edit also requires `duration: "-1"` (Auto). Other tasks accept Auto or 4–30 seconds. MOV output is saved with a `.mov` extension.

**Draft Mode (plugin 1.44.0; SVRouter in 1.46.0):** only Seedance 2.5 on BytePlus or SVRouter adds `draft` to `resolution`; ordinary `480p` remains distinct and the default stays `720p`. Other duration, ratio, audio, format, and reference rules remain unchanged. Discover support with `list_models` before using it. Direct 4K on BytePlus uses `resolution: "4k"` when advertised; it is not Draft Mode. A completed draft is a 480p video node with persistent draft identity. Its **Generate 1080p** or, on BytePlus in plugin 1.62.0 or later, **Generate 4K** toolbar action uses the original draft task and API model ID, including custom `ep-...` IDs, with the current credentials of the provider that created the draft. It creates a separate final video and preserves the draft. An SVRouter draft is finalized by SVRouter (`sv-seedance-2.5`), which checks that the draft belongs to the same account, has succeeded, and used the same model; a BytePlus draft cannot be finalized through SVRouter, or the reverse.

BytePlus Seedance defaults to `https://ark.ap-southeast.bytepluses.com/api/v3/contents/generations/tasks`, but the provider settings can override the complete task endpoint for Seedance 2.0, Seedance 2.0 Fast, and Seedance 2.5. Bragi normalizes trailing slashes and polls by appending `/{task_id}` to the configured task endpoint.

Every Volcengine and BytePlus model (Seedance and Seedream) lets the user replace the API model ID in settings, for example with a custom `ep-...` inference endpoint. A custom API model ID identifies where to send a request; it does not change the selected catalog model's capabilities. Continue using the catalog `modelId` returned by `list_models` in MCP `generate`. Bragi resolves the configured API ID internally and keeps Seedance 2.0, 2.0 Fast, and 2.5 rules tied to the selected model. Providers that route by mode, including DashScope Wan, retain their own upstream routing.

Through Volcengine, BytePlus, and SVRouter, Seedance 2.5 determines reference-to-video, editing, and extension subtasks partly from prompt intent. For `video-edit`, explicitly use editing language such as “add”, “remove”, “replace”, or “change”. For `video-extend`, explicitly say “extend”, “continue”, or “continue the story”. This avoids the provider classifying the queued task differently and returning an asynchronous `InvalidParameter.TaskTypeConstraint` failure.

### Seedance on APIMart (since 1.57.0)

Enable the model and connect it to APIMart explicitly. Mini and Flash each have their own catalog ID. In MCP use `seedance-2.5-flash` for Flash, whose APIMart API ID is `seedance-2-5-flash`. The other four API IDs match their Bragi IDs.

All five modes require a prompt. `first-frame` takes one upstream image and `first-last-frame` takes exactly two in the saved image order. Frame modes reject separate video and audio refs. Use `image-ref` for images with optional audio, or `video-ref` for video with optional images and audio. Seedance 2.5 and 2.5 Flash also accept audio alone in `video-ref`. Use explicit modes when calling MCP. Bragi uploads local media through its temporary Relay. PDFs and provider asset IDs are unsupported on this route.

Standard 2.0 and 2.5 offer 480p, 720p, 1080p and 4K. Fast, Mini and Flash offer 480p and 720p. Use 4–15 whole seconds on the 2.0 family and 4–30 on 2.5 and 2.5 Flash. Resolution defaults to 720p, duration to 5 seconds, and generated audio to on. Seedance 2.5 and Flash use Adaptive ratio for frame modes. APIMart has no Draft, Format, editing, extension, or native real-person enrollment controls for these pairings.

Reference limits by model are:

- 2.0, Fast and Mini allow up to 9 images, 3 videos and 3 audio clips.
- 2.5 allows up to 30 images, 10 videos and 10 audio clips.
- Flash allows up to 10 images, 5 videos and 5 audio clips.

APIMart may apply additional limits on its active channel. Query `list_models` for the controls of your enabled pairing.

TokenRouter Seedance maps `seedance-2.0` / `seedance-2.0-fast` to Dreamina model IDs and accepts reference images, audio, and videos. When both a TokenRouter key and TokenRouter Asset group ID are configured, Bragi routes reference images/audio/videos through that explicit ModelArk group and passes them as `asset://...`; without a group ID, local refs use temporary HTTPS URLs. BytePlus and Volcengine keep their own provider-scoped asset IDs.

Token360 Seedance uses the official `seedance-2.0` / `seedance-2.0-fast` model IDs through `https://api.token360.ai/v1`. Without a Token360 Asset group ID, Bragi uploads local reference media to temporary HTTPS URLs. With an Asset group ID configured, Token360 image refs are uploaded as RealFace / Virtual Portrait assets, cached on the source node, and sent as `asset://ta_...`; audio and video refs still use HTTPS URLs.

Pika is an aggregated Kling provider for `kling-3.0`. It uses the current Pika `kling-3.0` routes and exposes `text-to-video`, `first-frame`, and `motion-control`; Bragi hides the quality selector because Pika no longer exposes the old Standard/Pro/4K route family. Pika does not currently list a compatible Kling 3.0 Omni model, so Bragi does not expose Pika for `kling-3.0-omni`. Always use the provider-effective modes and params from `list_models`.

Wan 3.0 uses DashScope's unified video endpoint. In plugin 1.45.0, `variant` selects `standard` (default, `wan3.0-video`) or `prime` (`wan3.0-video-prime`) without changing the Bragi ID `wan-3.0`. `first-frame` requires exactly one upstream image; `first-last-frame` requires exactly two and cannot be mixed with reference video/audio/files. Reference modes accept up to 10 images, 5 videos, 5 audio clips, and one upstream PDF file, which Bragi uploads to temporary HTTPS URLs. Video and audio reference clips must each fit the upstream 1–15 second limit, and the total reference-video and reference-audio durations must each remain within 15 seconds. Output may be 2–30 seconds at 480P, 720P, or 1080P; generated audio is on by default. International-region users must set the DashScope Base URL to the workspace-scoped Singapore `/api/v1` endpoint that matches their API key.

Wan 2.7 is a single model (`wan-2.7`) with two providers whose modes differ — always read the modes from the model's `list_models` entry for the active provider:

- **DashScope** is aggregated: one `wan-2.7` id routes internally to the t2v / i2v / r2v / video-edit upstream models. It offers all modes: `text-to-video`, `first-frame`, `first-last-frame`, `image-ref`, `video-ref`, `video-extend`, and `video-edit`. The API model id is not editable.
- **MuleRouter** offers only `first-frame` (the spicy I2V variant): it requires one upstream image, can use the first upstream audio, uses lowercase `resolution` values, and has no `ratio` param. Pass `modelId: "wan-2.7"` with `mode: "first-frame"`.

Bragi uploads local image/audio refs to temporary HTTPS URLs before calling either provider. The old `wan-2.7-i2v-spicy` model id no longer exists; saved settings are migrated to `wan-2.7`.

SVRouter video models use stable `sv-*` gateway ids. Seedance 2.0 and 2.5 receive refs as top-level `images` / `audios` / `videos` plus `metadata` for ratio, duration, resolution, `generate_audio`, mode, and output format; Auto duration is forwarded as `metadata.duration = -1`, matching direct Ark Seedance behavior. Fal-routed SVRouter models such as Kling, Grok, and Veo receive top-level `images` plus the provider-effective media params.

APIMart Omni-Flash-Ext accepts 0, 1, or 3 reference images and at most 1 reference video. Bragi re-uploads every APIMart image/video reference through the temporary Bragi Relay before sending `image_urls` / `video_urls`; APIMart never receives data URIs or third-party source URLs. When using `video-ref`, Bragi omits `duration` because APIMart derives timing from the reference video.

APIMart MiniMax-H3 uses upstream model `MiniMax-H3`. `first-frame` and `first-last-frame` map one or two ordered images to explicit frame fields and cannot be mixed with reference media. `image-ref` accepts up to 9 images plus 3 audio clips; `video-ref` accepts up to 3 videos and may combine them with up to 9 images and 3 audios. Audio alone is invalid. Bragi re-uploads every image/video/audio input through the temporary Relay. Prompts are required and capped at 7000 characters; duration is any whole number from 4–15 seconds, resolution is 2K or 768P, and frame-controlled modes derive their ratio from the input image.

Pika MiniMax-H3 uses the same Bragi model ID and five modes, routed to Pika's text, image, and reference endpoints. Pika's reference route also supports audio-only input: select `video-ref` when there is only audio, and cite the inputs as `@Audio1`, `@Image1`, or `@Video1`. It accepts at most 9 images, 3 videos, 3 audio clips, and 12 files total; video references total at most 15 seconds. Bragi uploads local files through Relay before submission. Pika's text route maps Adaptive ratio to 16:9; frame modes omit ratio. Pika maps `watermark` to `aigc_watermark`.

Happywan on Pika accepts a prompt and ordered image, video, or audio references. A prompt with audio alone also works. Cite references as `Image 1`, `Video 1`, and `Audio 1`. Use `reference-to-video`. Maximum counts are 50 images, 10 videos, and 10 audio clips, with video and audio each totaling up to 45 seconds and at least two seconds per clip.

DashScope Model Studio is an opt-in route for the same Happywan model. With its matching regional workspace connection, use `text-to-video`, `first-frame`, `first-last-frame`, or mixed `reference-to-video`. Connect only one or two images for frame modes, which use Adaptive ratio. Other modes support the existing ratio control. Use 480p/720p/1080p and 2–45 seconds or Auto. Starting in plugin 1.76.0, select `version: "standard"` or `version: "prime"` independently of resolution. Both support 480p/720p/1080p. Prime additionally supports `resolution: "4k"` (SDR) or `resolution: "4k-hdr"` (HDR), which save 10-bit HEVC MP4. Without `version`, 4K requests still use Prime and lower resolutions use Standard. Check Prime access in the configured region before using either 4K option. Tail-only, editing, and extension are not exposed. Pika remains reference-only and does not offer these 4K options. SVRouter is opt-in starting in 1.78.0 and maps to the gateway's Standard Happywan route (`sv-happywan`). It shares the four modes and reference limits, but only exposes `standard` and 480p/720p/1080p. Use direct DashScope for Prime and 4K. Once a task ID is accepted, wait for it or use **Resume checking** after ten minutes; never submit a second task to recover the first.

Starting with plugin 1.55.0, Pika is an additional opt-in route for MAGI-2; it does not replace Higgsfield. Use the existing canvas modes and the usual `@Image1`, `@Video1`, and `@Audio1` citations for reference-to-video. Explicitly select reference-to-video when one or two images are style or subject references rather than frame controls. Pika limits video and audio each to 30 seconds total and two seconds minimum per clip. No PDF references for generation.

When the active provider is Sand AI, MAGI-2 supports only text-to-video and general image-reference video. Both require prompt text. Connect one to ten images as general references, not first or last frames; video, audio and PDF reference files are not supported on this route. Resume checks on the existing task rather than submitting again.

MachGen exposes the existing `magi-2` model and the distinct `magi-2.5` model. Use `provider: "machgen"` only when advertised. MAGI-2 supports 540p, 720p, and 1080p; MAGI-2.5 supports 1080p. Duration is 4–30 seconds or Smart (`-1`) at 1080p. The ratio includes Adaptive; 540p/720p adaptive requires an image. At lower resolutions, prompt text is required in every mode. At 1080p, only first-frame and first-last-frame may omit the prompt. Reference-to-video requires a prompt and at least one reference; limits are 10 images/5 videos/5 audio for MAGI-2 and 50/10/10 for MAGI-2.5. Both accept MP4/MOV videos and WAV/MP3 audio, each 2–30 seconds; MAGI-2 additionally limits each modality to 30 seconds total. Starting in 1.82.1, MachGen MAGI-2.5 automatically scales reference images above 16 million pixels per image before upload, preserving the aspect ratio and original vault file. MAGI-2 and other providers are unchanged. Use the existing reference citations and resume checks on the same task if interrupted.


Kling 3.0 Omni uses the native Kling `/v1/videos/omni-video` endpoint or APIMart's `/v1/videos/generations` endpoint with the same upstream model ID, `kling-v3-omni`. Ordered upstream images map to first/last frame roles in `first-frame` and `first-last-frame`; `image-ref` sends up to 7 reference images and automatically adds missing `<<<image_N>>>` prompt references. `video-ref` sends one feature reference video. `video-edit` sends one base video, may also include ordinary reference images, adds any missing `<<<image_N>>>` references, and follows the base video's duration. Native Kling accepts up to 4 reference images when a video is present; APIMart sends video-edit references through `image_urls`. Connected media is uploaded to temporary HTTPS URLs. The generator bar exposes intelligent multi-shot as `Multi shots` by default, with `Single shot` as the alternative; generated audio is labeled `Audio On` / `Audio Off`. Advanced provider calls may also pass custom `multi_prompt` shot lists and subject-list payloads.

SuChuang Omni-Flash-Ext uses the provider's `google_omni` endpoint. It accepts text plus up to 7 reference images, sent as temporary Bragi Relay URLs in the comma-separated `images` field. SuChuang does not support reference videos on this endpoint and only supports 720p/1080p sizes; choose APIMart when you need `video-ref` or `4k`.

Vidu Q4 Preview (plugin 1.45.0) uses APIMart `viduq4-preview`. First-frame accepts exactly one image and an optional prompt, inherits the image ratio, and cannot use reference audio. Image-ref requires a prompt, 1–15 images, and optionally up to three MP3 clips of 3–12 seconds each (50 MB maximum per file). Even one image is explicitly sent as a reference, not a starting frame. APIMart validates reference-audio duration. Video, PDF, and end-frame inputs are unsupported. Audio defaults on; `audio: "false"` requests silent output; seed 0 is random.

---

## Text models

| Model | `modelId` | Providers | Multimodal inputs (active provider) |
|-------|-----------|-----------|-------------------------------------|
| Claude Opus 4.7 | `claude-opus-4-7` | Anthropic / AWS Bedrock / TokenRouter | image + PDF (Anthropic/Bedrock/APIMart-style slugs); no video/audio |
| Claude Sonnet 4.6 | `claude-sonnet-4-6` | Anthropic / Bedrock / TokenRouter | image + PDF |
| Gemini 3.5 Flash | `gemini-3.5-flash` | Gemini / TokenRouter | image + PDF + video + audio |
| Gemini 3 Flash | `gemini-3-flash` | Gemini / TokenRouter | full multimodal on Gemini / gemini slugs |
| Gemini 3.1 Pro | `gemini-3.1-pro` | Gemini / TokenRouter | full multimodal on Gemini / gemini slugs |
| Grok 4.3 | `grok-4-3` | xAI / TokenRouter | image + PDF on xAI / `x-ai/*` TokenRouter slugs |
| Grok 4 Fast | `grok-4-fast` | xAI / TokenRouter | image + PDF on xAI / `x-ai/*` TokenRouter slugs |
| Qwen 3.6 Plus | `qwen-3-6-plus` | DashScope / TokenRouter | image + PDF + video + audio on DashScope; qwen slugs on TokenRouter |
| GPT-5.5 Pro | `gpt-5.5-pro` | OpenAI / TokenRouter / APIMart | image + PDF |
| GPT-5.5 | `gpt-5.5` | OpenAI / TokenRouter / APIMart / SVRouter | image + PDF |

Text model output is a text node. Bragi validates upstream media against a model × provider capability matrix before calling the provider. OpenAI, xAI, and APIMart GPT models use the Responses API for image/PDF refs. Anthropic and Bedrock send PDFs as `document` blocks (≤32 MB). Gemini keeps small images inline and uploads large or non-image refs through Bragi Relay as `fileData.fileUri`. DashScope Qwen uses the native `multimodal-generation` endpoint. TokenRouter capabilities depend on the upstream slug (`google/*`, `qwen/*`, `anthropic/*`, etc.). If the output contains a line that is exactly `---SPLIT---`, Bragi splits it into multiple connected text nodes.

---

## Audio models

| Model | `modelId` | Providers | Mode(s) | Key params |
|-------|-----------|-----------|---------|-----------|
| Breeze TTS 2 Multilingual | `breeze-tts-2-multilingual` | BreezeBlue | tts (Design only) | `preview_count` 1–3, default 1; upstream description + target script; separate reference-audio files |
| Seed Audio 1.5 | `seed-audio-1.5` | BytePlus / SVRouter | `tts`, `video-dubbing`, `stem-separation` | `output_format` (wav/mp3), `sample_rate`, speech rate (audio output only), loudness, pitch, target language. Plugin 1.50.0 and later also return finished videos and labeled stems |
| ElevenLabs TTS v3 | `elevenlabs-tts-v3` | ElevenLabs / fal.ai / SVRouter | tts | 8 English voices, stability/similarity/style/speed; native ElevenLabs supports voice ref cloning |
| MiniMax TTS | `minimax-tts` | MiniMax / fal.ai / SVRouter | tts | 12 ZH+EN voices, speed 0.5–2.0; native MiniMax supports voice ref cloning |
| Grok TTS | `grok-tts` | xAI | tts | 5 voices, 9 language options |
| ElevenLabs Music | `elevenlabs-music` | ElevenLabs / fal.ai | music | `music_length_ms` 3–300s, instrumental toggle |
| MiniMax Music | `minimax-music` | MiniMax / fal.ai | music | instrumental OR with-lyrics (needs upstream text node for lyrics) |
| Mureka Music | `mureka-music` | Mureka | music | `generation_mode`: `prompt`, `lyrics`, or `instrumental`; lyrics mode needs upstream text |
| Sonilo Music | `sonilo-music` | Sonilo | music, video-to-music | Text mode: `duration` 5–360s. Video mode: one upstream video, `prompt_influence` 0–1. Both: `output_format` MP3/M4A/WAV. |
| ElevenLabs SFX v2 | `elevenlabs-sfx` | ElevenLabs / fal.ai / SVRouter | sound-effect | `duration` ∈ {1,3,5,10,20,30}s |

Mureka Music is asynchronous. The target node remains the music/style prompt in all three generation modes. In `lyrics` mode, ordered upstream text nodes are joined as lyrics; in `prompt` mode Mureka writes the song from the target prompt; in `instrumental` mode it uses the target prompt without vocals. Bragi always requests one Mureka choice per task and uses `batchCount` 1–4 for variations.

Sonilo Music is asynchronous. `music` sends the target prompt to text-to-music. `video-to-music` requires exactly one directed upstream video file and uses the target prompt to guide its score; Bragi uploads the video through its temporary Relay. The video determines output duration. Sonilo receives one variant per task; `batchCount` creates separate tasks. Both modes return an audio file node after polling.

Three audio-node utilities exist in the Obsidian UI, but they are **not MCP `generate` models** today and do not appear in `list_models`:

| Utility | Backing service | Output |
|---------|-----------------|--------|
| Voice Changer | Native ElevenLabs `eleven_multilingual_sts_v2` | converted audio file |
| Speech-to-Text | fal.ai ElevenLabs Scribe v2 | text node |
| Audio Isolation | fal.ai ElevenLabs audio isolation | cleaned audio file |

---

## How mode selection works in `generate`

- The catalogue is **provider-scoped**: `list_models` returns, for each model, only the modes and params of its *active* provider. A provider may expose a subset of a model's modes (e.g. MuleRouter `wan-2.7` is `first-frame` only). Never pass a mode or param taken from this doc or from another provider — use the model's `list_models` entry as the source of truth.
- If you pass no `mode`, Bragi picks the **first mode in that `list_models` entry** (the active provider's first mode), not necessarily the catalogue default. Vidu Q4 Preview is the exception: one image defaults to first-frame, while multiple images or image plus audio default to image-ref. For MuleRouter `wan-2.7` that is `first-frame`, not `text-to-video`.
- For video with reference images, pass `mode` explicitly when you want a specific role. Some models infer it from connected files. See the `generate` reference for Wand Vega and other models that infer modes in MCP.
- Unsupported modes are rejected by MCP `generate` **before** the provider is called, with an error like `Mode "<mode>" is not supported by <provider> for <modelId>. Supported modes: …`. If a mode isn't in the `list_models` entry, don't pass it.

### Provider-effective params and reference delivery

`list_models` params are also provider-effective: a provider may narrow a param's options/default/range or hide it entirely (e.g. MuleRouter `wan-2.7` hides `ratio` and uses lowercase resolutions). Aggregated providers route one model id to several upstream ids internally and expose a non-editable API model id. Reference media is delivered per a catalog declaration — relay HTTPS URL, inline data, a provider-native `asset://` id, or passthrough — handled automatically by Bragi; agents always just connect upstream nodes.

---

## Provider key + connection → model availability

The user has to configure at least one provider key and connect that provider to the model in Bragi settings. Absent key or no connected provider-model pair → model is hidden from `list_models`. Common pairings:

- OpenAI key → GPT Image 2, GPT-5.5, GPT-5.5 Pro
- Gemini key → Nano Banana Pro/2, Veo 3.1 (+Lite), Gemini 3.x text including Gemini 3.5 Flash
- Anthropic key OR AWS Bedrock → Claude 4.x text
- Volcengine (ARK) key → Seedream (5.0 Pro / Flash / 5.0 / Lite / 4.5) / Seedance 2.5 / 2.0 native. Each model must also be activated in the Ark console.
- BytePlus Singapore ModelArk key → Seed Audio 1.5, Seedream 5.5 / 5.0 Pro / Flash / Lite and Seedance 2.5 / 2.0. Activate the respective models in ModelArk. The configurable Seedance endpoint and optional face-reference asset group apply to Seedance.
- Token360 key → Seedance 2.0 / 2.0 Fast via `https://api.token360.ai/v1` (+ optional Asset group ID for RealFace / Virtual Portrait image refs)
- Kling AK+SK → Kling 2.6 / 3.0 / 3.0 Omni native
- Pika key → Kling 3.0 aggregated routes
- MachGen API key (from https://www.machgen.ai/docs/rest_api) → MAGI-2 and MAGI-2.5 video, opt-in
- Higgsfield key (`key-id:secret` in a single field) → MAGI-2 video (text-to-video in plugin 1.47.0; check `list_models` for frame and reference modes)
- fal.ai key → fal-ai/* variants of almost everything (universal fallback)
- TokenRouter key → selected text/image/video models via `https://api.tokenrouter.com/v1` (+ optional ModelArk Asset group ID for Seedance `asset://...` refs)
- MuleRouter key → Z-Image Spicy, Qwen Image Edit Spicy, Wan 2.7 (`first-frame` only)
- DashScope key (video) → Wan 3.0 (Standard/Prime in plugin 1.45.0) + Wan 2.7 (Wan 2.7 includes `video-edit`)
- DashScope key → Qwen Voice audio + Qwen 3.6 Plus text (native multimodal)
- xAI key → Grok text/image/video/TTS
- APIMart key → GPT Image 2, GPT Image 2 (Official), GPT Image 2.5, GPT-5.5, GPT-5.5 Pro, Kling 3.0 Omni, Kling 4.0, MiniMax-H3, Omni-Flash-Ext, Vidu Q4 Preview (plugin 1.45.0), and the five Seedance pairings (since 1.57.0)
- BeatAPI key → opt-in Seedance 2.6 and Seedream 5.5. See recovery guidance before retrying a paused submission.
- SVRouter key → gateway `sv-*` routes for GPT Image 2 / GPT Image 2 (Official), selected image/video/audio models, and GPT-5.5 text. The stored settings key remains `svnewapi` for compatibility.
- BFL key → FLUX.2 Klein 9B image generation
- Runpod or fal.ai key → FLUX.2 Klein 9B image generation with provider-specific long-edge limits
- SuChuang key → Omni-Flash-Ext via `https://api.wuyinkeji.com`
- Luma key → Luma Uni-1 image generation
- MiniMax key → native TTS/Music and voice ref cloning
- Mureka key → prompt-to-song, upstream-lyrics-to-song, and instrumental music generation
- Sonilo key → text-to-music and soundtrack generation from one upstream video
- ElevenLabs key → native TTS/Music/SFX and voice ref cloning (TTS returns binary mp3)
- Legnext key → Midjourney V8.2 / niji 7


### Kling 4.5 Preview (plugin 1.73.0)

Enable the APIMart pairing explicitly, then confirm it in `list_models`. All modes need prompt text. Connect exactly one image for `first-frame`, or two in first-to-last order for `first-last-frame`. The output follows the first frame's ratio in both image modes; only the text mode accepts an aspect ratio. Reference video, reference audio, editing and extension are not available.

### Kling 4.0 (plugin 1.45.0)

Plugin 1.45.0 adds `kling-4.0` through APIMart (`kling-v4`). Enable the model and connect it to APIMart explicitly. The eight Bragi modes separate frame controls from reference generation, editing, and extension. Do not send Kling 3 parameters such as `mode`, `multi_shot`, `multi_prompt`, `element_list`, `negative_prompt`, `sound`, or `audio`.

First-frame and first-last-frame use exactly one or two images and allow an empty prompt. Keyframes uses a `[Keyframes]` block with one first frame, up to eight intermediate frames and an optional last frame (ten frame entries total). Frame modes reject video/audio references. Reference generation permits ten images, five videos totaling at most 30 seconds, and three audio clips of 5–30 seconds each, with fifteen references total. Use `image-ref` for images with optional audio; use `video-ref` for videos with optional images/audio or for audio-only generation. A single reference image is sent explicitly as a reference, never as a first frame.

Editing requires one source video of at least three seconds, may add ten reference images, and defaults to the source duration and ratio with original audio. Set `edit_duration` to a whole number from 3 through 30 to override source length. Source videos longer than 30 seconds are trimmed upstream. Extension requires one source video and permits one target ending image; its `duration` is the added segment and the result includes the original clip. Extension inherits framing and audio handling. `audio_setting` applies to editing and video references: `default`, `origin`, or `auto`. All outputs include stereo audio; muting generation is unsupported.

## APIMart image tasks

From 1.76.2, Nano Banana Pro and 2, GPT Image 2, Official, 2.5 and 2.6, Kling 4.0 long image and Muse Image support the same saved task recovery as Midjourney. When APIMart returns a task ID, use **Resume checking** after a ten-minute pause. Immediate image responses skip the queue.

## APIMart Muse Image (1.54.0+)

Use `muse-image-ext` when `list_models` advertises it. A nonempty prompt is required. Connect up to nine image nodes in canvas order with at most 11 MiB of original image data combined. Video, audio, PDF, and other file references are rejected.

The only generation parameter is `aspectRatio`. Its values are `auto` (default), `1:1`, `16:9`, `9:16`, `4:3`, `3:4`, `3:2`, and `2:3`. APIMart chooses the pixel dimensions and delivers one WebP per request.

## APIMart additions for Muse Video and Kling 4.0 long image

Muse Video requires a prompt and supports text only or 1–9 ordered reference images, up to 11 MiB in original total size, with no video, audio, or PDF references. Auto omits the aspect-ratio field. One or two images remain ordinary references, not explicit video frames. Actual output dimensions follow the delivered asset.

Kling 4.0 long image supports the ecommerce product-page workflow only. Connect one to three product images to a prompt node. Each task produces one tall PNG; `resolution` selects its width tier (default 1K) and `length` (default medium) influences height. Webpage mode and reference roles are not supported. Enable these models explicitly and confirm that they appear in `list_models`.

### PixVerse V7 on APIMart

Enable PixVerse V7 through APIMart before using it. Use text-to-video with a prompt, first-frame with exactly one image, or reference-to-video (Fusion) with up to 30 JPEG/PNG/WebP images, five MP4/MOV videos, and five MP3/M4A/WAV/AAC audio clips. Cite references in their connected order using @Image1, @Video1, and @Audio1. Each clip must be at least three seconds; the video and audio totals are each limited to 30 seconds. Audio-only Fusion and first-frame allow an empty prompt; other modes require one. To use one image as a visual guide rather than the opening frame, select Fusion explicitly. First-frame inherits its aspect ratio. The optional output audio switch is independent of audio input.
