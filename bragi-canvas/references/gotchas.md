# Bragi Canvas — gotchas & edge cases

The things that will silently break if you don't know them.

## Canvas notes changed

A stale or missing version can block a write even on a shared connection. Call `get_canvas_notes` for the exact target, apply the new guidance and pass its current version. Never clear notes to bypass this check. After a timeout, check whether an append already landed. Keep user directions and access limits in force.

Notes live in vault plugin data. Copies and exports omit them. Renames while Bragi is running move them. Offline moves and cross-device conflicts need manual reconciliation.

## Partial moves and resizes

Before 1.70.2, passing only some of `x`, `y`, `width` and `height` to a geometry-only `update_node` call could make a canvas appear blank. If the version is unknown, use `update_nodes_batch({ canvasPath, updates: [{ id, height: 480 }] })`.

If a canvas already appears blank, check the saved nodes and files before making more edits. When their positions and dimensions are valid and work is saved, reopen the affected canvas to rebuild its view. Avoid repeating a generation just because its result is out of sight.

## BreezeBlue reference-audio candidates

- Require `breeze-tts-2-multilingual` in `list_models` before using this workflow. New catalog models remain disabled until explicitly enabled and connected.
- Keep the description upstream and the spoken script in the target node. Both have a 3–500-character limit; shorten a long script deliberately rather than silently truncating it.
- `preview_count` accepts 1–3, not 1–10. The latter is the provider's optional guidance strength, which this workflow does not expose.
- BreezeBlue returns encoded preview audio directly. Temporary voice IDs are not saved or used for later TTS. Local audio files remain usable as video references without saving a formal voice.
- One synchronous request may produce several file nodes. Inspect all downstream nodes after its placeholder disappears. An empty async task queue does not mean this synchronous generation has completed.
- Do not automatically retry a failed or interrupted synchronous generation: it may already have consumed preview credits.

---

## 1. Arrow direction is load-bearing

Only edges with `toEnd: "arrow"` *and no reverse arrow* count as upstream input. This is the #1 source of "why is my reference image not being used?"

| Edge style | Counts as upstream? |
|-----------|---------------------|
| `fromSide → toSide` with `toEnd: "arrow"` | ✅ yes |
| `toEnd: "none"` (undirected line) | ❌ no |
| Bidirectional (both ends arrowed) | ❌ no |

When calling `connect_nodes`, leave `toEnd` at its default (`"arrow"`) unless you explicitly want a decorative line.

In 1.74.0 and later, the × on a media thumbnail disconnects one incoming arrow. The file and source node remain. A repeated connection keeps the thumbnail visible until the last arrow is removed. After removal or undo, read `get_upstream` again before generating. Numbered labels can change while the written prompt stays the same.

---

## 2. `generate` returns placeholder IDs, not results

`generate` resolves immediately after creating the placeholder node(s). The real provider call runs in the background. You get `placeholderIds` back — use them to track what you just started.

- Types without an exposed task ID (direct images, text, and most audio): re-read the placeholder with `get_node(placeholderId)` after a short wait. When its type/content changes it's done. Red color + error text = failure. SV NewAPI image routes can poll the gateway internally for up to 10 minutes; they still do not appear in `list_pending_tasks`, so check the placeholder at measured intervals.
- Async types (APIMart images with a task ID, video and providers such as Mureka or Sonilo Music): use `list_pending_tasks` and `get_task_status(taskId)` after submission. When the task disappears from the queue, check the placeholder. These tasks persist across plugin restarts and reopen with the matching canvas. Sonilo `video-to-music` requires exactly one upstream video and sends it through Bragi Relay; `music` uses text alone.

SVRouter failures preserve the gateway's JSON error strings or plain-text response body. For failed `sv-seedance-2.5` task polls, and `sv-seedance-2.6` polls in plugin 1.72.0 and later, the placeholder error includes `error.code — error.message` when both are present, including any request ID in the message. Read and report those details when diagnosing a failed task; other video models keep their existing message-only presentation.

Tasks are removed from the queue the moment they finish. `get_task_status` returning `"not_found"` is not an error — it means "the queue no longer tracks this, look at the placeholder node."

---

## 3. Prompts live on the node, not in `generate`

There is no `prompt` argument on `generate`. The prompt is *read from the target node*:

- text node → `node.text`
- `.md` file node → the file's contents

MCP requires prompt text on the target or a connected text/Markdown node and otherwise throws `Node contains no prompt text`. In plugin 1.45.0, Kling 4.0 first-frame and first-last-frame permit empty text with their required images. Vidu Q4 Preview first-frame permits an empty text node with exactly one upstream image and no other media. Vidu image-ref still requires a prompt.

To set a prompt programmatically, `create_text_node` with the text you want, or `update_node({ id, text })`.

---

## 4. Upstream text is concatenated *before* the node's own text

Final prompt = `upstreamTextNodes.join("\n") + "\n" + node.text`. If both are present, they are joined. Use this to layer "system style" + "shot description":

```
upstream: a text node with "photorealistic, 35mm film grain, …"
  → arrow → 
target:   the shot text node with "a wolf in a snowstorm"
```

The model will receive both concatenated.

---

## 5. Check reference order before using numbered labels

Connect sources in the intended order. Bragi restores the order saved by dragging the media row, including image and audio positions from older canvases. Reorder the row in Canvas. MCP has no direct sort command.

In 1.68.0, `get_upstream.mediaRefs` shows one entry per file. For example, a video between two images gives `@img1`, `@vid1`, `@img2`. A change within one type can reassign its labels. Check the prompt after a move. The plugin keeps the original wording and expands explicit labels in the submitted copy. An out-of-range label can stop a run before submission.

Natural language works without labels. Prefer names and types over global positions such as “the second one” because providers can group files by type. Model support varies. Keep literal speech scripts and model-specific syntax such as Kling keyframe blocks intact.

Read `textRefs` for the separate text and Markdown order. The raw `prompts` list may show `__md__:<path>`. Generation resolves the full connected text in order before adding the local prompt.

---

## 6. Asset IDs for Seedance references

Seedance uses provider-specific Asset IDs (`asset-20260403175316-…`) for native image and audio references. You can bind them from MCP via `set_asset_id({ nodeId, provider, assetId })` on image or audio nodes. `provider` defaults to `tokenrouter` and can be `tokenrouter`, `byteplus`, or `bytedance`. When the active provider/model supports Seedance assets, the bound Asset ID is passed through as `asset://<id>` (no base64 inline payload).

If BytePlus AK+SK and a BytePlus Asset group ID are configured in settings, reference media without a BytePlus/Volcengine Asset ID can be routed through that explicit BytePlus asset library group. Bragi no longer creates BytePlus asset groups automatically; without a configured group ID, Seedance refs use temporary HTTPS URLs instead of BytePlus `asset://...`. If TokenRouter is active and both a TokenRouter key and Asset group ID are configured, ref images/audio/videos can be routed through that explicit TokenRouter ModelArk group and cached back on the source node. TokenRouter no longer creates or guesses a ModelArk group; without a configured group ID, Seedance refs use temporary HTTPS URLs instead of `asset://...`.

Token360 Seedance does not use the manual `set_asset_id` flow. Keep `set_asset_id` provider values to `tokenrouter`, `byteplus`, or `bytedance`. If a Token360 Asset group ID is configured in settings, Bragi automatically uploads image refs into that group, caches the returned `ta_...` ID on the source node as `bragiAssetIds.token360`, and sends `asset://ta_...` to Token360. If no group ID is configured, Token360 image/audio/video refs use temporary public HTTPS URLs.

---

## 7. `---SPLIT---` splits text output into multiple nodes

For text generation only. If the model output contains a line consisting of exactly `---SPLIT---`, Bragi splits the output at those markers and creates one text node per chunk, each connected back to the source prompt. Leverage this for batch creative work — "write 5 shots, separate with ---SPLIT---".

---

## 8. Text multimodal inputs are provider-specific

Bragi validates upstream image / PDF / video / audio refs against a model × provider capability matrix before generation. Use `list_models({ type: "text" })` and read `supportedInputs` / `unsupportedInputs` for the active provider.

| Provider | Image | PDF | Video | Audio |
|----------|-------|-----|-------|-------|
| OpenAI / APIMart GPT | yes | yes | no | no |
| Anthropic / Bedrock Claude | yes | yes (≤32 MB) | no | no |
| xAI Grok | yes | yes | no | no |
| Google Gemini | yes | yes | yes | yes |
| DashScope Qwen 3.6 Plus | yes | yes | yes (no audio track) | yes |
| TokenRouter | slug-dependent | slug-dependent | slug-dependent | slug-dependent |

Gemini and DashScope upload large or non-inline refs through Bragi Relay. Claude PDFs over 32 MB fail before the API call. OpenAI, Claude, xAI, and APIMart do **not** accept upstream video/audio for text — connect video frames as images manually if you need a workaround.

---

## 9. Video mode defaults from MCP are dumber than the UI's

The Obsidian bottom bar picks a mode based on connected files. MCP uses the first mode from `list_models` for most models and infers from connected files for models such as Vidu Q4 Preview, MAGI-2, and Wand Vega. Pass `mode` explicitly when choosing how to use a reference.

---

## 9b. `list_models` is provider-scoped; modes and params differ by provider

The same model can expose different modes and params depending on its active provider. `list_models` already returns the provider-effective set: a provider may offer a subset of modes (MuleRouter `wan-2.7` is `first-frame` only) and may narrow or hide params (MuleRouter `wan-2.7` hides `ratio`, uses lowercase resolutions). Read modes and params from the model's `list_models` entry. For a connected alternate, call `list_models({ provider })` first and pass the same `provider` to `generate`. If the provider fails, surface that error before considering a separate request.

---

## 9c. MCP rejects unsupported modes before the provider

If you pass a `mode` the active provider does not offer, `generate` throws `Mode "<mode>" is not supported by <provider> for <modelId>. Supported modes: …` before any provider call. This is an MCP-level guard, not an upstream error — fix the `mode` to one listed in `list_models`.

---

## 9d. Kling 3.0 Omni video edit supports ordinary reference images

For `kling-3.0-omni`, `video-edit` requires exactly one upstream base video, but it may also receive upstream images as ordinary references. These images are not first/last frames: native Kling sends them in `image_list`, while APIMart sends them in `image_urls`. Bragi adds missing `<<<image_N>>>` prompt references automatically. Native Kling allows up to 4 reference images when a video is present.

---

## 9e. Seedance 2.5 editing and extension depend on prompt intent

Volcengine and BytePlus classify `seedance-2.5` reference tasks after they enter the queue. `video-edit` must use explicit editing language (for example add/remove/replace/change), `ratio: "adaptive"`, and `duration: "-1"`. `video-extend` must use explicit extension language (extend/continue), and also requires `ratio: "adaptive"`. If the prompt intent and selected mode disagree, the provider may return the asynchronous `InvalidParameter.TaskTypeConstraint` error even though task creation initially succeeded.

---

## 9f. Grok Video modes differ between xAI and gateway providers

With xAI active, `grok-video` is aggregated: Grok Imagine Video 1.5 handles text-to-video, first-frame, and image-ref, while the official legacy `grok-imagine-video` handles video-edit and video-extend because xAI rejects those operations on 1.5. fal.ai and SVRouter keep the four legacy modes and reject `video-edit` before any request. For xAI, first-frame requires exactly one upstream image, image-ref accepts 1–7 images and no 1080p, and video-edit/video-extend each require exactly one upstream video. Edit ignores duration, ratio, and resolution; extension accepts only a 2–10 second duration. Read the xAI-effective `optionsByMode` from `list_models` instead of reusing the fal.ai/SVRouter duration options.

---

## 9f. MiniMax-H3 frame and reference inputs are mutually exclusive

For `minimax-h3`, `first-frame` requires exactly one ordered image and `first-last-frame` requires exactly two. Neither mode may include reference video or audio. Use `image-ref` for images with optional audio, or `video-ref` for video with optional image/audio references. Pika also accepts audio-only input through `video-ref`; APIMart rejects audio-only input. Every MiniMax-H3 prompt is required. APIMart caps prompts at 7000 characters.

## APIMart image recovery

From 1.76.2 every APIMart image request that returns a task ID uses the saved queue. The ten-minute window starts at acceptance. An immediate image skips the queue. For a legacy Muse Image 300-second timeout with a task ID, right-click the failed node and choose **Resume checking**. If an old error has no task ID, check the APIMart task log before considering another paid request.

## APIMart Midjourney results and parameters

Select a version from the active provider's `list_models` entry. Niji 8 and V9 require APIMart. V9 only accepts Fast for Imagine; HD and Thinking can be combined, and both may increase cost. Draft is not supported in V9. When an older canvas selection points at a version not offered by the active provider, the generator displays that provider's default version. An explicit unsupported MCP version returns an error before submission.

APIMart structured fields take precedence over matching prompt flags. Use the Bragi count control for multiple requests. Each Imagine request can return several image candidates. From 1.76.1 the accepted task appears in `list_pending_tasks` with `outputType: "image"`. Checks pause after ten minutes. Reopen the original canvas and use **Resume checking**. For a 600-second timeout saved by an older version, right-click that failed node and choose **Resume checking**. If checking or downloading fails, use the APIMart task ID in the error to check the existing job before submitting another request. APIMart's hosted result links are available for 72 hours.

## BytePlus Seedream 5.5 and Seed Audio 1.5

Enable each model explicitly in Bragi and activate it in the Singapore ModelArk account. `InvalidEndpointOrModel.NotFound` can mean the model is unavailable to the current account. Check model access before resubmitting. Seed Audio 1.5 is synchronous, so it does not appear in `list_pending_tasks`. A failed download can leave some tracks saved. Inspect outgoing file nodes before submitting another billable request. From plugin 1.50.0, the toolbar shortcut requests three stem categories. Check the files and any partial-result notice, since a category can be missing. Seedream 5.5 requires PNG for a transparent background.

Through SVRouter (plugin 1.52.0+), Seed Audio 1.5 runs as a gateway task that the plugin polls inside the generation, so it still clears its placeholder instead of appearing in `list_pending_tasks`. Dubbing can take several minutes. A failure reads `Seed Audio 1.5: code — message`. `gateway_restarted` means a gateway deploy interrupted the job and the gateway refunded it, so you can submit it again. Closing Obsidian instead only stops local polling. The gateway can still complete and charge for that task, so do not treat closing the app as a cancellation or automatically submit a duplicate.

## 9g. Seedream 5.0 Pro / Flash limits

`seedream-5.0-pro` and `seedream-5.0-flash` accept at most 10 upstream image refs. An 11th ref fails with `Seedream: InvalidParameter — ... number of reference images cannot exceed 10`. They output one image per run at 1K / 1.5K / 2K, and there is no sequential image set. Only Pro accepts `optimizeMode: "fast"`. A placeholder that fails with `Seedream: ModelNotOpen — Your account ... has not activated the model ...` has a valid key, but the model is not activated for that account in the Volcengine or BytePlus Ark console. Ask the user to activate it there, or switch the model's provider in settings.

---

## MAGI-2 media connections

MAGI-2 reads the target and connected text nodes. Text-to-video requires a prompt and no media. In builds with frame and reference modes, frame generation uses the visible order of the connected images. Reference-to-video accepts up to 10 images, 5 MP4/MOV videos, and 5 WAV/MP3 audio clips, including audio alone. Higgsfield requires each video or audio clip to run 2–30 seconds, with 30 seconds total per modality. Bragi relays local files to temporary HTTPS URLs. PDF references are unsupported. Higgsfield runs one MAGI-2 generation at a time per account by default, so an accepted request may wait in the provider queue. Bragi checks a MAGI-2 task for up to 45 minutes per checking window. If checking pauses, **Resume checking** starts a new 45-minute window for the saved task.

When the active provider is Sand AI, MAGI-2 supports only text-to-video and general image-reference video. Both require prompt text. Connect one to ten images as general references, not first or last frames; video, audio and PDF reference files are not supported on this route. Resume checks on the existing task rather than submitting again.

MachGen exposes the existing `magi-2` model and the distinct `magi-2.5` model. Use `provider: "machgen"` only when advertised. MAGI-2 supports 540p, 720p, and 1080p; MAGI-2.5 supports 1080p. Duration is 4–30 seconds or Smart (`-1`) at 1080p. The ratio includes Adaptive; 540p/720p adaptive requires an image. At lower resolutions, prompt text is required in every mode. At 1080p, only first-frame and first-last-frame may omit the prompt. Reference-to-video requires a prompt and at least one reference; limits are 10 images/5 videos/5 audio for MAGI-2 and 50/10/10 for MAGI-2.5. Both accept MP4/MOV videos and WAV/MP3 audio, each 2–30 seconds; MAGI-2 additionally limits each modality to 30 seconds total. Starting in 1.82.1, MachGen MAGI-2.5 automatically scales reference images above 16 million pixels per image before upload, preserving the aspect ratio and original vault file. MAGI-2 and other providers are unchanged. Use the existing reference citations and resume checks on the same task if interrupted.


---

## 10. `batchCount` caps at 4

`generate({ batchCount: 10 })` is silently clamped to 4.

---

## 11. Target the intended canvas

Use `list_open_canvases` for open boards and `list_canvases` for previously seen paths. With plugin 1.63.1 or later, `open_canvas` leaves the current tab in place even when Obsidian focuses new tabs by default. On 1.63.0, prefer already open boards to avoid changing tabs. If background tabs are unavailable, have the user open the intended board, then confirm its exact path and bind it. Never retry against an unrelated active board. `bind_canvas` needs an initialized session. A shared connection can also share its binding. Always send the top-level `canvasPath` on parallel calls, including task checks.

Wait for each open or bind to finish before dependent calls. Writes to one board run in sequence. A series of calls is not atomic. If another editor changes a node, re-read it before updating. Pass `expectedText` to guard a text edit and wait if the node is being edited. Keep the board open until results land.

Inline reviews use the vault's local plugin data, not the media, canvas file or exported package. Live Obsidian renames move the review records; copies start empty. Rebind by exact path. Offline moves, path reuse and cross-device sync conflicts are not reconciled. A missing node is not a reason to match by coordinates, filename or caption. Deletion markers and retry receipts survive until the board is deleted. The temporary identity adapter groups stateless requests together and gives each initialized session its own public ID, which can change on reconnect. Do not count online clients as commenters or use names to infer permissions.

---

## 12. Output files land in `_bragi/assets`

Generated files go to the vault-level `_bragi/assets/` directory. The file node's `file` property is a vault-relative path such as `_bragi/assets/img_<timestamp>.png`. If you need the filesystem path, combine with the vault root (not exposed via MCP — you'd have to ask the user).

---

## 13. Localhost + optional bearer token auth

The MCP server binds to `127.0.0.1`. Host must be a loopback address with the configured port. Requests without Origin work for local CLI clients; a present Origin must exactly match the server, and `Origin: null` is rejected. CORS is returned only for that matching origin. POST requests must use `application/json`, with at most 64 MiB and a 30-second body-read timeout. If the user sets `MCP access token` in plugin settings, every request must carry `Authorization: Bearer <token>` (401 otherwise). If the token is blank, any local process can connect — treat canvas contents accordingly.

---

## 14. Port changes need an Obsidian restart

Toggling `Enable MCP server` starts/stops the server live, but changing `MCP port` only takes effect after restarting Obsidian.

---

## 15. Errors you might see and what they mean

| Error | Cause |
|-------|-------|
| `No active canvas open in Obsidian` | No target or active canvas. Use an authorized board path. |
| `Node not found: <id>` | Wrong id, or the node was just deleted. |
| `Edge not found: <id>` | Wrong edgeId. |
| `Model not found: <id>` | `modelId` isn't in the hardcoded catalogue. Typo or wrong provider prefix. |
| `No configured provider for model <id>` | Model exists, but the user either hasn't set a provider key or hasn't connected that provider to this model in settings. |
| `Node contains no prompt text` | Target node empty, and no upstream text node either. |
| `Mode "…" is not supported by <provider> for <modelId>. Supported modes: …` | The mode isn't offered by the model's active provider. Use a mode from the model's `list_models` entry. |
| `Settings not available` | MCP server started without the settings callback — shouldn't happen in practice. |
| `Generation not available` | MCP started without the `runGeneration` callback — same, shouldn't happen. |


## DashScope voice-design previews

DashScope limits voice-design preview text to 200 characters for CosyVoice and 1,024 for Qwen. These limits apply to the preview used to create a voice, not to the final speech text or the upstream voice description.

Plugin 1.40.2 and later collapses whitespace and clips only that outgoing preview at Unicode code-point boundaries. It uses an English/Chinese character-count heuristic for the provider language hint; this is not general multilingual language detection. No hint is added when neither Latin letters nor Han characters are present. Older builds, including 1.40.1, do not include this fix; confirm the installed plugin version before relying on it.

## Task recovery and shared assets

Transient network errors and HTTP 408, 429, or 5xx retry status/download checks after 5, 10, 20, 40, then 60 seconds, respecting a longer valid Retry-After. Five unsuccessful automatic retries pause checking. A successful pending response resets the consecutive error count, but not the checking window (10 minutes for APIMart images, usually 15 for video and audio). The window starts when a task is accepted or manually resumed and persists across restarts; elapsed time while its canvas is closed still counts. Expiry pauses even an in-flight check. A late successful result can still be saved and applied.

Retry countdowns and paused tasks stop the generating animation. Paused tasks show a large pause icon. Open **Checking details** using the information button in the top toolbar or the exclamation-mark button beside the bottom model pill to read the reason. Failed placeholders offer **Error details** in both locations. The circular arrow after the details button has the tooltip **Resume checking**; the placeholder menu and command palette also offer resume. Credentials, unknown responses and local storage errors pause immediately. Resume opens a fresh checking window for the same task ID and never resubmits generation. Do not call `generate` to recover it. `status: "pending"` in MCP means retained, not necessarily actively checking; inspect `state` and `lastError`.

SVRouter video placeholders show input preparation, reference upload/registration, waiting for reference approval, video submission, provider waiting, download and save stages. A reference-registration HTTP 502 means video submission has not started. Reference reads and gateway requests time out after 60 seconds, relay uploads after three minutes, and reference approval has a five-minute polling budget (plus an in-flight request). Video submission times out after 90 seconds without automatically replaying the POST; acceptance is uncertain in that case, so check with the provider before submitting again. Shared status requests time out after two minutes; SVRouter video downloads after three minutes. A timeout cannot cancel Obsidian's underlying HTTP operation. Pre-submission reference failures have no queued video task to resume.

TokenHub's connection test checks the Singapore model catalog. A Wand Vega model can be absent from that list and still accept generation. Bragi checks an accepted task by ID and saves the downloaded MP4 to the vault. Result URLs expire after 12 hours. Use **Resume checking** for an accepted task that pauses. If submission was uncertain and returned no usable ID, check TokenHub before sending another generation.

Source canvas, source node and output directory are captured before generation. Tasks on unopened canvases remain stored while another canvas is open or settings change. Downloaded file paths are saved before canvas updates, so a failed save can resume without another generation. If the placeholder was deleted, the output stays in the asset directory and a notice explains its location.

**Tidy up generated files** copies assets and updates only the selected canvas. Original files remain available to other canvases and notes. A canvas backup is saved first; partial failures are reported. It does not delete old files across the vault.

HTTP 403 means an invalid Host or Origin, 415 requires JSON, 413 exceeds the body limit, and 408 means body upload timed out. HTTP 401 means the configured MCP token was missing or incorrect.

## Seedance draft identity and failures (plugin 1.44.0; SVRouter in 1.46.0)

A BytePlus or SVRouter draft is identified by the persisted `bragiSeedanceDraft` marker, not by its 480p resolution or filename. The marker records which provider created the draft. Importing a video file alone does not restore draft identity. Keep the original canvas node. The action appears while Seedance 2.5 is enabled and the provider that created the draft remains connected and configured. Finalization uses that draft provider and its original model ID.

BytePlus gives newly created draft task IDs a 14-day finalization window; older IDs may expire sooner. Switching the BytePlus account or endpoint can make an existing draft inaccessible. Bragi submits using the saved task/API model IDs and current provider configuration; it does not predict expiry or validate account ownership locally. Submission rejection produces the normal failed output node with the upstream error. It leaves the draft intact and does not fall back to a fresh generation. A final already in progress from the same node is not submitted twice. Accepted final tasks use the existing task recovery behavior; **Resume checking** continues that task without paying for a new submission.

SVRouter rejects a final whose draft has not succeeded (`draft_task_not_ready`), was not a draft (`draft_task_invalid`), or used a different model (`draft_task_model_mismatch`); expiry is still reported by BytePlus through the gateway. These appear in the normal failed output node.

## Vidu reference audio and image roles (plugin 1.45.0)

Vidu Q4 Preview supports only first-frame and image-ref. First-frame cannot combine audio with the frame. For image-ref, connect 1–15 images plus at most three MP3 files, each 3–12 seconds and at most 50 MB. Bragi rejects non-MP3 audio and oversized files locally; APIMart checks duration. A single image in image-ref is sent with an explicit reference role. Never assume it becomes the first frame. Reference order follows the visible image/audio chips. Keep `mode` explicit when you need this distinction.

## Kling 4.0 frame roles (plugin 1.45.0)

Select `keyframes` explicitly; three or more connected images otherwise infer a reference workflow. A malformed block, an unavailable image number, multiple last frames, a last frame before another entry, or more than eight intermediate frames fails before uploads and task submission. Bragi preserves a first-frame image reused as the final frame for loops. Changed image bindings also fail before submission: review thumbnails and bind the current numbers in the generator, or create a fresh prompt node.

The target prompt may be empty for Kling 4.0 `first-frame` / `first-last-frame`; other modes require prompt text, which may come from a connected text/Markdown node. Keyframes requires its structural block but descriptions can be blank. Do not require a first-frame image when extending an existing video: the source video supplies the starting point, and its one optional connected image is the target last frame. Reference audio is uploaded for Kling 4.0, rather than silently omitted.

## BeatAPI submission recovery (plugin 1.77.0+)

Before creating a task, Bragi saves the original request and its unique submission key locally. An uncertain response resumes using exactly that request and key, within the provider's 24-hour replay window. After acceptance, only the provider task ID is queried. Use **Resume checking** rather than Generate; an intentional new generation uses a new key. A changed connection or an expired replay window pauses recovery. Check the provider history before creating a replacement. The retained queue ID stays stable; `providerTaskId` appears in task tracking once the provider confirms the task.
