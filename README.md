# Arabic Gaming Reel Builder

Build vertical gaming videos with Arabic voiceover, word-by-word captions, stacked gameplay clips, animated logos, and normalized audio. Python prepares assets and caption timing, Remotion renders the video, and FFmpeg mixes audio and creates the final MP4.

## Setup

Install Python 3.11 or newer, Node.js with npm, and FFmpeg. Make sure `ffmpeg` and `ffprobe` are on your PATH, then install dependencies:

```powershell
python -m pip install -r requirements.txt
npm ci --prefix code
```

The first transcription downloads the faster-whisper `large-v3` model and runs on the CPU. Model downloads and optional asset downloads require internet access.


### ElevenLabs voiceovers in every workflow

You can generate narration from your script using your own ElevenLabs voice in
manual layouts (including game series), AI scripts and saved series, imported
JSON briefs, Reference Styles, and existing projects.

1. Create your voice clone in ElevenLabs. Open **ElevenLabs voice settings** in
   Studio's sidebar and save your ElevenLabs API key. Enable Text to Speech,
   Voices: Read, and Models: Read. The key is protected with Windows DPAPI and is
   never sent to the browser or included in project files.
2. Load your account's voices and available narration models, then save a default
   voice and model. Saving or refreshing settings does not generate paid audio.
3. Choose **Generate with ElevenLabs** when creating a project, or change
   **Voiceover source** in any project's **Voice & script** panel. Select the voice,
   model and supported delivery settings there. The script character count and
   model request limit are shown before generation.
4. Use **Generate voiceover** to save an MP3 and listen in the existing audio
   player, or **Generate voiceover & build** to continue through the normal video
   pipeline. Reference Styles generates audio before analyzing and planning the
   new scenes. Imported briefs prepare their supplied asset links before rendering.
5. AI-generated scripts still need your approval. With ElevenLabs selected, the
   approved AI/series workflow or imported-brief preparation can generate the
   selected voiceover and build automatically once assets are ready.

Speech generation consumes your ElevenLabs account's allowance. MP3 output uses
44.1 kHz / 128 kbps, compatible with Starter. The model list comes from ElevenLabs;
realtime-only WebSocket models are excluded. Narration models use their reported
per-request limits. Delivery controls follow model support; speed is unavailable
for Eleven v3 and v4. Longer scripts must use a model with a sufficient
limit or be shortened. No script text is rewritten for speech generation.

Matching generated audio is reused when script, voice and delivery settings are
unchanged. Retrying a video render does not regenerate speech. **Generate again**
explicitly requests another version and consumes allowance again. Failed downloads
or invalid audio leave the current voiceover intact. Generated takes and prior MP3s
are kept in `voiceover-history/`; only validated audio replaces `voiceover.mp3`.
The normal caption alignment and renderer use that saved MP3. Cancelling stops the
local generation/build process, but a request already accepted by ElevenLabs may
still consume allowance. There are no automatic paid HTTP retries.

Provider settings are in `output/voice/elevenlabs.json`; project choices and audio
provenance are in `voiceover.json`. Voice cloning and subscription management stay
in ElevenLabs. The integration can be configured after you subscribe; no account
or API key is bundled with Video Turbo.

API contracts: [voices](https://elevenlabs.io/docs/api-reference/voices/search),
[models](https://elevenlabs.io/docs/api-reference/models/list),
[speech](https://elevenlabs.io/docs/api-reference/text-to-speech/convert).

Verify the integration without an ElevenLabs account:

```powershell
python -m unittest -v test_voice_generation test_video_studio test_ai_generation test_reference_styles
```

## Prepare a video project

Pass the same `--project` folder to both scripts. You can also keep using the `PROJECT_DIR` defaults at the top of the scripts.

```text
your-video-project/
  voiceover.mp3          # Also accepts voiceover.wav, M4A, FLAC, AAC, OGG and "voice over"
  gta_background.mp4    # May instead live beside build_video.py
  script.txt            # Optional exact caption spelling, in spoken order
  music.mp3             # Optional background music
  config.json           # Optional style settings and game names
  games.txt             # Optional gameplay download list
  games/
    01_GameName/
      top.mp4
      bottom.mp4
      logo.png          # Optional; other image formats are supported
```

The checked-in `config.json` and `games.txt` are examples from existing projects. Adapt their folder names and game names to your video. Additional gameplay backgrounds and Lalezar font files may live in the project folder or beside the scripts. The builder downloads Lalezar if it is missing.

To download and trim gameplay using `games.txt`:

```powershell
python prepare_assets.py --project "G:\A Steady\Anti-vids\game 5"
```

Asset preparation checks existing `top.mp4` / `bottom.mp4` first. For missing
clips, it reuses local `raw_gameplay` footage or downloads only the required
sections around 25% and 60% of the source video. New clips are video-only H.264,
using the best available video format up to 1080p. Actual network savings depend
on the source stream and keyframe spacing. Failed or incomplete section downloads
retry up to three times with refreshed stream URLs. Completed sections are kept,
and partial files never become cache hits.

Clips are shared across projects through `output/gameplay_cache` beside
`prepare_assets.py`. Cache entries depend on the source video, section position,
duration, and encoding settings. This generated cache is excluded from Git.
Automatically generated clips have a local `.gameplay_manifest.json`. They are
refreshed when their URL, requested duration, position, or encoding settings
change. Existing clips without a manifest and manually replaced clips are kept.
Legacy untracked `raw_gameplay` footage is assumed to match its current URL;
remove it when changing that URL before its first managed preparation.

When a voiceover is present, asset preparation transcribes it once and uses the
same timing planner as the builder, including Arabic and multiword `spoken_names`.
The builder then reuses that transcription. Without a voiceover, preparation
falls back to 20-second clips. After adding the voiceover, generated clips are
adjusted to the recording: when a cached starter clip covers the required section,
Studio trims it locally and preserves the starter cache, avoiding a second gameplay
download. Longer sections, changed sources or missing/broken cache files can still
require downloading footage. A failed preparation exits with a nonzero status.

For IGDB logo downloads, provide `IGDB_CLIENT_ID` and `IGDB_CLIENT_SECRET` as environment variables. Keep credentials out of committed configuration files.

## Build

```powershell
python build_video.py --project "G:\A Steady\Anti-vids\game 5" --no-preview
```

If Chrome times out while starting, the build or preview retries once with
verbose browser diagnostics. Other render failures stop immediately. If both
startup attempts time out, the job reports the browser error in its log.

The final video is saved to `<PROJECT_DIR>/output/final.mp4`, with preview frames and caption data in the output folder. The caption timeline is generated at `code/src/timeline.json` before rendering. Media, generated timelines, downloaded fonts, and installed dependencies are excluded from Git.

Use `--force` to render again, `--retranscribe` to request fresh transcription,
and omit `--no-preview` to export JPEG previews every second. Transcription and
render manifests detect changed input files automatically. Existing caches
without validation metadata are rebuilt once. Render reuse includes the timeline,
React components, configuration effects, and synchronized asset signatures.
Media signatures use file size and modification time to avoid hashing large
videos; voiceover transcription uses the audio content hash.

Game blocks follow detected spoken names; missing starts are interpolated between
known starts. Short voiceovers keep all blocks within the recording duration.
Short gameplay and background videos loop to cover their blocks. Asset sync copies
only selected clips and logos, skips unchanged copies, and removes obsolete media
from the generated Remotion public folder. Original project media is preserved.

The complete voice/music mix is normalized in two passes to -14 LUFS with a
-1.5 dB true-peak target. Music loops if it is shorter than the video, with fades
at the start and end. Unchanged normalized mixes are cached.

When `script.txt` is present, captions align the supplied text directly to the voiceover using the installed Whisper model's audio attention. This includes words omitted by transcription, such as English game names in Arabic narration. The text must match what you actually said. Short recordings align in one pass; longer ones use transcription to locate bounded audio windows. The first window always starts at the beginning of the recording, even if transcription misses the opening speech. Several consecutive unplaced words stop the build with a clear error instead of producing guessed captions. Direct alignment is cached in `output/words_aligned.json` and refreshes when the audio, script, model or relevant timing inputs change. Without a script, captions use the transcription's word timestamps. `output/words.json` caches transcription and refreshes when the voiceover content changes. Scripts that cannot fit at least one frame per caption are rejected.

## Verify caption alignment

```powershell
python -m unittest -v test_caption_alignment.py
```

## Verify gameplay preparation

```powershell
python -m unittest -v test_prepare_assets.py
```

## Project settings

The optional `config.json` accepts `captions_in_game_blocks` (default `true`) and
`hook_caption_y`, `game_caption_y`, `cta_caption_y` positions as fractions of the
video height. For example, `0.72` means 72% down the frame. It also accepts
`hook_seconds` (default 3.5), `cta_seconds` (default 5), `end_padding_seconds`
(default 0), and `whisper_model` (default `large-v3`). Hook/CTA fallback durations
shrink for short recordings. Spoken game names take precedence over the fallback
hook duration. Use aliases matching the recorded words in each game's
`spoken_names` list.

## Verify the pipeline

```powershell
python -m unittest -v test_pipeline.py test_prepare_assets.py test_caption_alignment.py
```


## Local Video Turbo Studio

Double-click `start_studio.cmd`, or run:

```powershell
python video_studio.py
```

The studio opens at `http://127.0.0.1:8765`. Keep the launcher running while
editing/rendering. Opening the launcher again opens the existing studio and
leaves its active job running. Use `--port 8767` if another application occupies
that port, or `--no-browser` to start without opening a tab. The UI server uses Python's standard library;
rendering still uses the existing project requirements and Remotion installation.

Create a project, upload a voiceover, and paste the exact spoken script. Add
clips/screenshots and arrange your sections. New projects live under `projects/`
and are excluded from Git. Existing video folders alongside the engine appear
in the sidebar; **Open existing folder** can import another project. Opening a
folder only reads its assets; saving applies the editor settings to its config
and script. Unknown configuration settings are preserved. Local registry and
saved layout presets live under `output/` and are also excluded from Git.

The flexible editor handles any subject, with background-only, one-media,
stacked-media and title-card layouts. Mix layouts in one video, add labels,
choose contain/cover framing, adjust caption height, set clip offsets/zoom,
and optionally highlight an area with percentages of the media card. Save a
layout preset to reuse that arrangement in another project; media and start
cues are cleared in reusable presets. Showcase and comparison presets are
starting arrangements, not restrictions on video categories.

Sections can start at an explicit second or at a phrase in the spoken script.
Use one of those controls per section. The first section begins at zero, and
later sections must follow the recording order. Unspecified starts divide time
evenly between explicit anchors. A section ends when the next begins; the final
section runs to the end of the voiceover. Clips loop silently; the voiceover and
optional MP3 music supply the audio. A custom MP4 background replaces the main
background for that project, and the existing GTA/Roblox/Fortnite library remains
available. Missing secondary backgrounds fall back to the main background.

The Game series preset retains the existing game pipeline: add each game,
spoken-name aliases and a YouTube URL, or select uploaded MP4 top/bottom clips.
Logos are optional. Saving selected clips copies them into the corresponding
game folder. The UI runs preparation before building when YouTube sources are
present; its cache avoids unnecessary downloads.

The live layout preview illustrates the current section. **Render preview
frame** runs the actual caption alignment and renderer at your chosen second;
its first run can take time while the model loads. **Build video** saves the
project and runs the pipeline, shows stage/progress/logs, and provides playback
and download of the finished MP4. Editing is disabled during a job. Only one job
runs at a time because the existing renderer shares its generated assets and
timeline. **Cancel job** stops the job's process tree on Windows before a retry.
Do not run a separate CLI build concurrently with a studio job.

The same scripts still work directly with `--project`. Flexible projects store
sections in `config.json` instead of a fixed game list. For a still preview:

```powershell
python build_video.py --project "path/to/project" --preview-only --preview-at 3
```

Verify the studio and original pipeline:

```powershell
python -m unittest -v test_video_studio.py test_pipeline.py test_prepare_assets.py test_caption_alignment.py
```


## Automatic AI projects

**New video** defaults to **AI script & assets**, using **Google Gemini**.
OpenAI and Anthropic Claude are also available in the provider selector. Choose
**Manual layout** for the existing editor, or **Import JSON brief** to keep the
manual JSON workflow.

1. In the creation dialog, open **AI connection settings**, get an API key from
   the selected provider, paste it, and click **Save AI connection**. Model IDs
   can be changed if your account uses another compatible model. A message below
   the save button shows saving, success, or a save error. Saving stores the key
   locally; it does not verify the key or model with the provider. Saved keys are
   protected with Windows DPAPI for your Windows account; responses never return
   them to the browser. This uses the provider API and its quota or billing.
2. Enter a project name, game-series video idea and script language/dialect,
   then click **Create project**. The script has no fixed target length; the
   finished video follows the duration of your recorded voiceover.
3. Studio generates and saves the spoken script first. **No gameplay research,
   asset download or rendering starts before script approval.** Edit the script
   in **Voice & script**, and copy or download it for recording.
4. Click **Approve script & prepare assets**. Studio researches gameplay and
   optional logo sources, validates the JSON brief, saves `ai_brief.json`, and
   starts the existing asset preparer in the background. **Download JSON brief**
   exports the generated brief. Source availability is checked by preparation;
   AI-selected footage still needs your visual review for relevance.
5. Record and upload the voiceover while assets prepare. Uploading voiceover is
   allowed for that project during preparation; other project changes remain
   locked. Starter clips are prepared without reading the voiceover, avoiding
   a race with recording uploads. Final preparation uses the real recording to
   calculate clip lengths and caption timing.
6. When assets and voiceover are both ready, Studio automatically starts one
   video build. Review its finished MP4 and publish using the platform cards.
   Social publishing remains an explicit action.

Changing the approved script clears approval. Failed or interrupted AI steps
keep the project and script; use the visible retry action after resolving the
provider or source problem. Cancellation never automatically starts the next
step. Settings and workflow checkpoints are local, under `output/ai/` and each
project's `ai_workflow.json`; API keys are excluded from project exports.

To keep a repeatable format, choose **New series** in the creation dialog. Give
it a name such as **PC games** or **Mobile games**, choose its game platform and
default dialect, and paste your initial writing prompt into **Series
instructions**. You can paste a reference script too. Click **Save series**, or
create the first episode to save the settings automatically.

For later episodes, select that series and enter **Create one more episode** or
a specific topic in **This episode's idea**. Each series keeps its own
instructions, reference script and approved game history. Approving a script
saves it as the latest reference; successful asset research updates the game
list to the actual approved brief. Earlier game names and summaries of the ten
most recent approved episodes help the AI avoid repetition. You can inspect
recent episodes and edit the series instructions or reference in **Series
instructions & reference**. Changes apply to new episodes; retries use the
context saved when their project was created.

Choose **Standalone video (no series)** for a single video. It sends only that
video's idea and dialect and does not read or update series memory. Series are
saved locally in `output/ai/series.json`; the selected series context is sent
with script requests to the chosen provider. This is independent of ChatGPT
chat history and works with any of the supported providers.

Series are available before generating the first video. If **New series** is
disabled and Studio reports an older server version, close the running Studio
server and launch `start_studio.cmd` again to load the new backend. **Retry
loading series** checks the server again without clearing the video idea.
The launcher detects an older idle server and starts the updated Studio on the
next local port instead of reopening the old backend. Later launches reuse that
updated server. It leaves active generation or publishing jobs alone.

Provider implementations use the official [Gemini Interactions API](https://ai.google.dev/gemini-api/docs/interactions-overview),
[OpenAI Responses API](https://developers.openai.com/api/docs/guides/structured-outputs?api-mode=responses),
and [Claude Messages API](https://platform.claude.com/docs/en/build-with-claude/structured-outputs).

## Project library actions

Open the three-dot menu beside a project in the left sidebar. **Edit project**
opens its workspace and lets you rename it without discarding unsaved edits.
**Delete project** shows a confirmation and removes the entry from the library.
Projects stored directly in Studio's `projects/` folder are moved to the
recoverable `output/deleted_projects/<project-id>/` folder. Projects opened from
other folders keep their original files. Removed entries stay removed after
restart and automatic discovery; **Open existing folder** can add an external
folder again. Rename and delete are blocked while a build, preparation or upload
is running.

## Optional AI brief import

Both workflows remain available. **New video ? Manual layout** opens the manual editor for any
subject. **Import JSON brief** creates a separate Game series project from a JSON
brief; it never replaces the project currently open. Every imported field can
be edited with the same manual controls, and uploaded media takes priority.

1. Click **Import JSON brief**, then **Copy AI prompt**. Replace the idea and games
   before sending the prompt to your AI. The prompt asks the AI to
   browse and verify gameplay sources, keep asset metadata outside the spoken
   script, and use null when a direct logo image is unavailable.
2. Paste its JSON or choose a local `.json` file. **Check brief** validates the
   structure, names, aliases and URL formats and shows a review before creation.
3. Click **Create project**. Your spoken script and game list are saved, and
   **Prepare assets** is available in **Voice & script**, including on older imports.
4. Click **Prepare assets** to prepare gameplay and logos while you record. No
   voiceover or provider API key is needed for this step. You can upload your
   voiceover while preparation runs; other editing is locked during the job.
5. Studio starts one video build automatically when both assets and voiceover
   are ready, regardless of which finishes first. **Build video** remains available
   for manual builds, including preparing assets as part of a build. The recorded
   words must match the imported script for accurate captions. Editing the script
   or game sources requires fresh preparation before automatic building.

The standard import format is:

```json
{
  "project_name": "My next game video",
  "script": "Exact narration, including opening and closing",
  "games": [
    {
      "exact_name": "Game title",
      "spoken_names": ["Game name exactly as written in the narration"],
      "youtube_gameplay_url": "A complete, verified YouTube video URL",
      "logo_image_url": null
    }
  ]
}
```

Add one entry per game, in narration order. The studio's copied AI prompt uses
these field names. `logo_image_url` may contain a direct image URL or `null`.
The original shorter fields (`name`, `gameplay_url`, and `logo_url`) remain
supported, and the manual editor remains available. If both names for a field
are supplied, their values must match; conflicting names or links are rejected.

Replace the example gameplay placeholder with a real video URL. JSON code
fences are accepted. Only the `script` field supplies narration; additional
metadata is ignored. This import currently automates game-series metadata;
other subjects continue to use the flexible manual section editor.

Review checks the JSON and URL formats locally. During preparation, new
uncached gameplay sources from a brief are checked for availability using
metadata before any footage download starts. Availability cannot guarantee
that the footage shows the right game: use the review's **View gameplay** links
to inspect it. Existing clips and cached sources retain the original reuse
behavior. Downloading still extracts only the required gameplay sections.

`logo_image_url` accepts a direct PNG/JPG/WEBP (or other Pillow-readable raster image)
link from a public website. Preparation validates the actual image and converts
it to PNG. An invalid, unavailable or oversized logo produces a warning and
continues the video; upload a logo or correct its URL to replace it. Logos are
cached by URL, changed URLs refresh generated logos, and manual images are
preserved. Direct logo links need no IGDB credentials. The game editor also has
an image URL field for manually entered projects. Backgrounds, caption styling,
preview/build and command-line workflows remain available.

Verify the import alongside the studio and pipeline:

```powershell
python -m unittest -v test_ai_brief.py test_video_studio.py test_pipeline.py test_prepare_assets.py test_caption_alignment.py
```


## Publishing finished videos

Open a completed project and click **Publish video** beside the download button.
The panel previews `output/final.mp4` and saves a title, caption, hashtags and
posting options for that project. Metadata defaults to the project name and
script. The editor and command-line build workflow remain available.

| Destination | Available workflow |
| --- | --- |
| YouTube | Direct MP4 upload after Google app setup and channel connection; private, unlisted or public visibility. |
| Instagram Professional | Direct local MP4 publishing through the professional account linked to your Facebook Page. Existing Instagram Login connections can still publish from public HTTPS video links. Assisted upload is also available. |
| TikTok | Download the MP4, copy the caption, open TikTok's uploader and finish posting there. |
| Facebook Page | Direct local MP4 upload and confirmed Reel publishing after connecting a Page access token; no public video URL is required. |
| Facebook personal profile | Download the MP4, copy the caption, open Facebook's Reel creator and finish posting there. |

For a direct upload, open the platform card and click **Review & upload**.
The review controls appear inside that card with its posting details selected.
Watch the preview, check the review box, then click **Upload to YouTube**,
**Publish Instagram Reel** or **Publish Facebook Page Reel** in the card.
Each click starts one upload, and its progress appears in that platform card.
To start several destinations together, use **Publish to multiple platforms**:
select connected YouTube, Instagram and/or Facebook Page accounts, review the
posting details and settings shown for each, check the review box, then click
**Publish selected platforms**. The selection is validated before any upload
starts. Each platform uploads independently; one failure does not stop the
others. You can also start another platform while an upload is running.
Account changes and video editing stay locked until all uploads finish.
TikTok and Facebook profiles continue to use the assisted upload controls.
Switching destinations or changing posting options or the finished file clears
the review. A completed upload of the same file to the same platform
is blocked to prevent duplicate posts. Facebook Page uploads track the connected
Page ID, so publishing the same video to a different Page is allowed.

Progress and publishing history appear in the panel. Keep the Studio process
running until the upload finishes; closing the panel is fine. YouTube recovers
transient connection failures by querying the existing upload session. Uploads
use 1 MiB chunks; status queries retry network failures and transient server
errors up to five times before reporting a safe error reason. A Studio
restart marks an unfinished attempt as interrupted. After an interrupted or
uncertain attempt, check the platform before retrying, since a remote upload
may have succeeded even when its response was lost. If the video appears in
YouTube Studio, paste its video link into **Check existing upload** in the job
panel. This makes read-only API checks and updates the local history only after
YouTube confirms processing is complete and the channel, title and file size
match. While YouTube is still processing, it asks you to wait rather than marking
the attempt successful. It never uploads another copy.

Facebook Page and local Instagram uploads automatically retry interrupted
transfers up to three attempts, waiting one and then two seconds before retrying.
A retry starts a new upload session before publication; progress shows the retry
number. If the finished file changes, the retry stops for a new review. Expired
tokens, permission errors and TLS certificate failures do not trigger retries.

If the connection drops after the publish request, Studio checks the existing
video/container up to three times using reads only. Confirmed publication marks
the job complete. An unconfirmed publish remains blocked from creating a new
copy. **Check existing upload** also retries interrupted status reads. When a
failed transfer is safe to restart, posting history offers **Retry upload**;
this opens the review controls before another upload starts. Retry counts and
publication checkpoints remain saved after a Studio restart.

Assisted uploads have **Copy caption**, **Open uploader** and **Mark published**
controls. Marking a post only records its optional post link in local history;
it does not upload anything. When posting inside Instagram, you can use your
existing **Share to Facebook** option. Instagram API publishing does not
guarantee that this native sharing setting applies.

### Connect YouTube

1. Create/select a project in [Google Cloud Console](https://console.cloud.google.com/).
   Enable **YouTube Data API v3** and configure the OAuth consent screen. If the
   app is in testing, add your Google account as a test user.
2. Create an OAuth client with application type **Desktop app**. Copy its client
   ID and client secret into **Account setup > YouTube**, then save.
3. Click **Connect channel**, select your Google account/channel and grant the
   requested upload/read permissions. Google returns to the local Studio
   callback displayed in the panel, and the connected channel name appears.
4. Try a **Private** upload first and inspect it in YouTube Studio before
   uploading publicly. Upload completion does not mean YouTube has finished
   processing the video.

The connection uses the installed-app loopback callback, OAuth state and PKCE.
Saved refresh tokens renew access where available. Google app testing status,
permissions and quota can require reconnecting or completing further Google
setup. See [Google's installed-app OAuth guide](https://developers.google.com/identity/protocols/oauth2/native-app)
and [YouTube upload documentation](https://developers.google.com/youtube/v3/docs/videos/insert).

### Connect Instagram

Your Instagram account must be **Professional** (Business or Creator). For
local MP4 uploads, link it to the Facebook Page you connected in Studio.

1. Enable Instagram access through **Facebook Login for Business** in your
   Meta app and authorize your professional Instagram account.
2. When generating the Facebook token, include `instagram_basic`,
   `instagram_content_publish`, and `pages_read_engagement`, in addition to
   the permissions needed for Facebook Page publishing. Adding permissions
   requires generating a fresh token; an existing token does not gain them.
3. Reconnect the Facebook Page with the updated token in **Account setup**.
4. In the Instagram card, click **Connect from Facebook Page**. Studio reads
   the linked account and its publishing eligibility before saving the connection.

After this one-time setup, Studio sends each finished MP4 directly to Meta.
The public video URL field is hidden. Review the local video, caption, hashtags,
and feed-sharing setting, then click **Publish Instagram Reel**. The Facebook
Page token remains protected in the local credential vault; Instagram references
that connection so refreshing the Page token also updates local Instagram access.

Studio saves the media container before transferring the file and records the
publish attempt before submitting it. If publication is uncertain, use
**Check existing upload** in posting history. This sends only a status request
and prevents a duplicate publish. Reconnect the original account to check its
previous uploads. **Also show this Reel on my Instagram feed** controls the
Instagram feed; it does not publish another copy to Facebook.

The setup panel also retains **Alternative: Instagram Login with a hosted
video**. This uses `instagram_business_basic` and
`instagram_business_content_publish`, an Instagram access token or OAuth
connection, and a public HTTPS URL for the finished MP4. Existing connections
continue to use that method until you connect through the Facebook Page.
Studio does not publicly host your video. Assisted download/copy/open Instagram
publishing remains available.

See [Meta's official local Instagram upload sample](https://github.com/fbsamples/reels_publishing_apis/tree/main/insta_reels_publishing_api_sample)
for the container/upload/publish flow, and [Meta's content publishing guide](https://developers.facebook.com/docs/instagram-platform/content-publishing/)
for account roles, permissions, and app review requirements.

### Connect a Facebook Page

Facebook Page publishing uses a **Page access token** issued by your Meta app.
The Instagram token cannot authorize publishing to a Facebook Page. Your
Facebook personal profile remains available through assisted upload.

1. In [Meta apps](https://developers.facebook.com/apps/), add the **Manage
   everything on your Page** use case. If your current Instagram app cannot
   add that use case, create a separate app for Page publishing.
2. Open [Graph API Explorer](https://developers.facebook.com/tools/explorer/)
   and select the Page publishing app. Authorize your Facebook account with
   `pages_show_list`, `pages_read_engagement` and `pages_manage_posts`, granting
   access to the Page you want to connect. For a Page in a business portfolio,
   also request `business_management` to list its Pages. Generate a new user
   token after adding permissions and authorize the intended business and Page.
   Your account needs permission to create content on that Page. During app
   development, use an account with the appropriate app role; publishing for
   other users may require App Review.
3. Extend the **User Access Token before requesting the Page token**. Open
   [Meta Access Token Debugger](https://developers.facebook.com/tools/debug/accesstoken/),
   inspect the User token, and select **Extend Access Token** if available.
   Otherwise follow [Meta's long-lived token exchange guide](https://developers.facebook.com/docs/facebook-login/guides/access-tokens/get-long-lived/).
   Copy the resulting long-lived User token back into Graph API Explorer.
4. With that **long-lived User token**, run
   `GET me/accounts?fields=id,name,access_token,tasks` and copy the
   **access_token for the intended Page** from the response. Check this Page
   token in the debugger before saving it. A Page token obtained from a
   temporary User token can expire within hours. Studio validates and stores
   pasted tokens; it does not extend temporary Meta tokens.
5. In Studio, open a completed project > **Publish video** > **Facebook Page**
   > **Connect Page / account setup**. Paste the Page token and click **Connect
   Page**. Studio detects its numeric Page ID and displays the Page name. The
   optional Page ID field checks that the token belongs to that exact Page.
6. Select **Facebook Page Reel**, confirm the displayed Page and posting
   details, review the final video, then click **Publish Facebook Page Reel**.
   Studio streams the local MP4 directly to Meta and waits for the publishing
   phase to complete before recording success. No Cloudflare link is needed.

Studio stores the video ID before requesting publication. If the finish response
is lost or Studio restarts, it blocks another upload of the same file to that
Page until the existing attempt is checked. Click **Check existing upload** on
its history entry: this only reads the video's status and checks Page ownership.
A confirmed published Reel updates history; ongoing processing asks you to wait.
A confirmed failed upload permits a new reviewed attempt. Upload and publication
requests are not repeated after a publish may have reached Meta. A confirmed
success remains successful if the later permalink lookup fails; a link using the confirmed video ID is shown.

Page tokens derived from long-lived User tokens have no fixed expiration date,
but Meta can still invalidate their access. Reconnect in account setup when
required. Instagram linked to the same Page automatically reuses the replacement
Page token; it does not need a separate reconnect unless the linked account or
Page changes.
See [Meta's Page Reel publishing sample](https://github.com/fbsamples/reels_publishing_apis/tree/main/fb_reels_publishing_api_sample)
for the upload protocol and required Page permissions.

### Local storage and verification

Publishing drafts, history, job state and account connections live in
`output/publishing/`, which is excluded from Git. On Windows, app secrets and
account tokens are protected with DPAPI for the Windows user that connected
them. On other systems, the credential file uses restricted local file
permissions. The browser receives account names and connection status, never
stored tokens or app secrets. Disconnect removes the saved account connection.

The publishing checks simulate provider responses and use temporary projects;
they do not upload to real accounts:

```powershell
python -m unittest -v test_publishing.py test_facebook_publishing.py
```

## Studio themes and platform posting details

The workspace uses a warm ivory, charcoal and yellow light theme and a matching
dark theme. Use the theme switch in the top bar; your choice is remembered on
this browser. The project overview shows real voiceover, script, section and
media counts. Section cards expand individually to keep the editor focused.

In **Publish video**, the first card contains shared title, description and
hashtags. Every platform inherits these values. Open a platform card and edit
a field to customize only that field for that destination. Other fields keep
following the shared details. **Use shared** clears a field override; **Reset
all to shared** clears that platform's overrides. Save posting details to keep
the shared text and all overrides with the project.

YouTube, Instagram and Facebook Page direct uploads use the selected card's
resolved posting details. Caption counts include hashtags and show the existing
YouTube and Instagram limits. Assisted-upload caption copying and local posting
history also use the relevant platform card. Review the selected destination
and its final text before starting an upload.

The interface uses locally bundled Source Sans 3 and IBM Plex Sans Arabic fonts. Font
licenses are included under `studio/ui-fonts/`.

If Facebook rejects a Page token with code 190, Studio marks the connection as
**Reconnect required** and stops further uploads with that token. **Check
connection** performs only a Page identity read. Generate a fresh **Page access
token** in Meta Graph API Explorer, paste it into the Facebook Page account
setup, and select **Connect Page**. After reconnecting, review the destination
and posting details again before uploading. If a failed upload already has a
remote video ID and may have reached publishing, check that existing upload
in posting history before creating another copy.

Facebook Page connection also accepts a User token with access to the intended
Page. If Meta identifies the token as a User token, Studio reads the managed
Pages, matches the entered Page ID, and validates the returned Page token before
saving. Multiple Pages require an explicit Page ID; Studio never selects another
Page when the intended one is unavailable. Connection errors include Meta's
field or permission explanation with tokens and provider URLs redacted.


## Views dashboard

Open **Analytics** in the Studio top bar to see saved views for videos published
through Video Turbo to YouTube, Instagram and Facebook Pages. Select a video
and choose **7 days** or **30 days** to inspect its growth. The chart appears
after four saved samples; the recorded-count table is available from the first
sample. Combined views sum reported platform counts, including repeat viewers
across platforms; each card shows how many posts have available data.

**Refresh views** reads statistics without uploading or modifying a post.
Studio also refreshes every 15 minutes while its process runs. Refreshes run in
the background and remain available during video builds and platform uploads.
Manual refreshes have a one-minute cooldown. Saved counts and history live in
`output/analytics.sqlite3`, excluded from Git. History starts at the first
successful refresh; Studio cannot reconstruct earlier daily view counts.

YouTube reuses the connected channel's access and refresh tokens. Linked
Instagram accounts need `instagram_manage_insights` and
`pages_read_engagement` on the Facebook connection; Instagram Login needs
`instagram_business_manage_insights`. Facebook Page statistics require Page
read access (`pages_read_engagement`); Insights access additionally uses
`read_insights`. If access expires or permissions are missing, the dashboard
shows an account setup link and retains the last successful count. Reconnect
with the required access in **Publishing > Account setup**, then refresh views.
TikTok and personal Facebook profile uploads are outside this first version.

Analytics tests use simulated provider responses and temporary storage:

```powershell
python -m unittest -v test_analytics.py
```

## Google Flow with your Google AI subscription

In **Create from Reference**, choose **Google Flow — use my subscription**.
This is an assisted handoff: Video Turbo does not sign into Google, automate
Flow, or call a Google generation API. Generate your images and videos in Flow
using the allowance shown in your own Google account.

1. Start with your exact spoken script, or choose **Develop my idea into a script**.
   Add a reference up to three minutes long, optional subject images, and style
   priorities. Select your local Codex or Antigravity analysis provider and model.
2. For an idea, click **Analyze reference & draft script**, edit the draft, and
   click **Approve & use this script**. No speech is generated before approval.
3. Upload your recording or select an ElevenLabs voice, then click
   **Prepare Flow storyboard**. The storyboard follows the actual recording
   and includes shared visual direction, image prompts, motion prompts, and lengths.
4. Use **Open Google Flow**, create each scene image, and animate it with
   **Frames to Video**. Reuse subject references for continuity. Choose vertical
   9:16 and at least the suggested generation length. Review and download your
   chosen takes. **Download production pack** saves all prompts as Markdown.
5. Import each take into its matching scene, preview it, and adjust the trim
   point. Clips must contain playable video long enough to cover the scene.
   A failed import leaves the previous take intact.
6. Click **Build final video** after every scene has a clip. The renderer adds
   narration, captions and optional background music. Flow audio is muted;
   shots fill the vertical frame with cuts or brief fades through black.
   Landscape clips are cropped. Short generated clips are never looped.

Changing the script, recording or reference requires a fresh storyboard.
Repeating preparation with unchanged inputs reuses the storyboard and clips.
Copied prompts are self-contained: local analysis files and narration are omitted,
and motion cues use clip-relative time. Existing storyboards receive these export
fixes when reopened; a new analysis request is not required.
Generated clips do not invalidate analysis. Old takes remain in the media
library; previous storyboard/assignment pairs are kept in
`reference/flow-history/`. The current storyboard is in `reference/flow-plan.json`.
Existing Video Turbo animation projects keep their normal workflow.

Verify without generating paid media:

```powershell
python -m unittest -v test_flow_workflow test_reference_styles test_video_studio test_voice_generation
```

## Multiple videos in production

Studio can produce several projects at once. **Video production** shows every
running, queued, completed, or failed job with its own progress and cancel button.
**Videos at once** defaults to **2** and can be set from **1 to 4**. Additional
videos wait in order and start automatically as production slots become free.

You can open, edit, or create another project while a video runs. The project
currently being produced stays protected from edits until its job finishes or is
cancelled. Cancelling one video does not stop other videos. Queued videos can be
removed without starting them. After a Studio restart, interrupted jobs remain
listed and can be retried from their projects.

Each video has separate subprocesses, logs, public assets, and a renderer timeline
snapshot. Render snapshots live under the renderer's ignored `.studio-renders/`
folder, and copied public assets live under each project's `output/remotion-public`.
When generating several episodes from the same Antigravity conversation, script
generation waits for that series' previous script so episode numbers stay unique;
footage preparation, narration, and rendering can overlap with other videos.

## Automatic JSON briefs from Antigravity

Choose **New episode from Antigravity** in Studio, or choose **Automatically from
Antigravity** inside **Import JSON brief**. The conversation ID is prefilled with
`35260050-98b3-43e5-a228-fa54cd1da0e9` and can be changed.

- **Generate the next new episode** is the default. **Generate & build new
  episode** writes a fresh script, finds gameplay and available logos, generates
  narration with the saved default ElevenLabs voice/model, aligns captions,
  and renders the final MP4. Save your default voice in **Voice settings** first.
- **Script instructions** are rules Antigravity must follow when it writes the
  narration, such as its length, opening, language or ending. Where they differ
  from earlier episodes, the instructions win. They are remembered and filled in
  for your next episodes until you change or clear them, and a retry reuses the
  instructions it started with. Changing them produces a new script.
- Leave **Preferences for the new episode** empty to continue the series
  automatically. Optional preferences can choose a theme or games to cover.
- **Generate script only** creates a new editable episode without building it.
- Select **Fetch the latest saved brief** explicitly to import an existing episode.

Studio remembers generated episodes for this conversation, continues the episode
numbering, and rejects a reused script before narration or rendering. Retrying a
saved generation step reuses its generated brief rather than creating another
episode. If Antigravity cannot return direct gameplay links, Studio searches
YouTube for matching uploaded videos and fills those links before validation.
The script draft is saved first, so a failed lookup can retry without another
model call. A draft is regenerated if another project has since taken its episode
number. Optional logos do not block generation.

Desktop conversations are read from the current Windows user's local
`.gemini/antigravity/brain/<conversation-id>/.system_generated/logs/transcript.jsonl`.
Fetching an existing brief needs no model call. Only completed assistant responses
are eligible; invalid latest briefs stop the workflow rather than silently using
an older episode. CLI conversations use `agy --conversation <id>` with the
existing local sign-in. New episodes for desktop conversations use their
saved user/assistant history and previously generated Studio episodes as context for a new CLI conversation; they do not
append messages to the desktop conversation. No API key is needed for the
Antigravity connection.

Progress, cancellation and retry use the existing Studio job controls. Briefs
and narration settings are saved per project, so failures can be retried without
creating another project. Manual JSON paste/file import remains available.

## Style Library: save styles once, mix them in new videos

Open **Style library** in the sidebar to keep reusable styles for **Video Turbo
animation**. Choose the AI under **AI for style analysis** (Claude, Codex /
ChatGPT or Antigravity / Gemini) and its model, then open **Add a style**: give
it a name, a reference video up to three minutes long and up to six optional
screenshots, and click **Add & analyze style**. The analysis runs once as a
production job. It looks at the style only: no script, scenes or rendering.

Each style card shows its palette and a breakdown in six categories:

| Category | Saved values |
| --- | --- |
| Colors | background, gradient end, text, accent, secondary text, contrast background |
| Fonts | serif / sans / display heading font, italic |
| Motion | entrance, floating distance and cycle, shadow, corner roundness |
| Transitions | fade / lift / blur, plus cut / wipe / settle between scenes |
| Captions | phrase or word-by-word, caption height |
| Layouts | preferred scene compositions, backdrops, image treatment, text position, highlight style, motifs, decorative lines and grid |

**Edit** changes any value. **Analyze again** uses the provider and model
selected at the top of the library. **Save style to library** on an analyzed
Reference Styles project copies its style without a new AI request.

To use styles, open **Create from Reference**. When saved styles exist, the dialog
starts on **Video Turbo animation**. Pick one or two styles, then the voiceover
source, AI provider and model, and your script. With two styles, each category
can use **Style A**, **Style B** or **AI mix**. Categories set to A or B are copied
exactly after the AI answers, so the AI cannot change them. AI mix categories are
blended during scene planning. Layout preferences guide the scene plan; the
compositions still have to fit your script and media. Leave the picker empty to
upload a one-off reference video as before. Google Flow projects are unchanged.

Projects keep a copy of their chosen styles. **Analyze & plan scenes** picks up
later edits to those styles; deleting a library style does not break a project.
Styles live in `output/reference_styles/library/` and are excluded from Git;
deleted styles are moved to `output/reference_styles/deleted/`.

### Recreate a video's idea with your style and voice

In **Create from Reference** → **Video Turbo animation**, pick one or two saved
styles, then set **Start with** to **Recreate a video's idea**. Upload the source
video or paste its YouTube link (up to 10 minutes), choose the script language
(default Egyptian Arabic) and optionally a target length in seconds; empty keeps
the source's length. Then click **Create project** and **Analyze source & draft script**.

1. Studio downloads a YouTube source at up to 480p with audio, samples its frames
   and transcribes its speech with the installed Whisper model, in its own language.
2. The selected AI writes a **Source idea** breakdown (hook, main points in order with
   what the source shows for each, and ending) and a new script in your language, in
   its own words. It is told not to copy sentences or invent facts, and lists
   anything you should check before recording.
3. Edit the draft and click **Approve & use this script**. Nothing is recorded,
   generated or rendered before approval. **Draft the script again** requests a new draft.
4. Upload your recording or generate it with ElevenLabs, then **Analyze & plan scenes**.
   Scenes follow the source's points in order with your saved styles. The source's
   footage, music, branding and wording are not reused.

Source files and the cached transcript live in the project's `reference/source/`.
Replacing the source video requires a fresh draft. Check that you have the right to
adapt a video's idea before publishing.

```powershell
python -m unittest -v test_recreate
```

### Claude draws each scene

Built-in templates (text, phone, checklist, number, photo cards…) are fast but
look similar from scene to scene. For **Video Turbo animation** projects with the
**Claude** provider, choose **Scene visuals → Claude draws each scene** in the
creation dialog or in the project's Reference panel. **Analyze & plan scenes** then:

1. Plans the scenes as before (timing, headings, details and real images). Saved-style
   plans now include frames of each style and, for recreated videos, of the source,
   and Claude looks for official logos and screenshots of named tools and products.
   Broken image links are skipped instead of stopping the build.
2. Claude writes one animation (a Remotion component) per scene, four scenes per
   request, while viewing the style and source frames. Scenes may import only
   `react`, `remotion` and the small kit in `code/src/custom/kit.ts`. Code that uses
   the network, storage, timers, randomness, the clock or the page is rejected.
3. Every scene is test-rendered. Failures go back to Claude with the error, up to two
   times. Claude then reviews the rendered middle frames once and fixes layout problems;
   a review change that breaks a scene is discarded.
4. Any scene that still fails keeps its built-in template, so the build never breaks.
   The panel shows how many scenes Claude drew and with which model.

**Draw scenes again with Claude** redraws from the saved plan without a new analysis.
Switching back to **Built-in templates** keeps Claude's files but renders templates.
Drawing takes several minutes and uses your Claude plan's usage. Scenes live in the
project's `custom-scenes/` folder; test frames are in `custom-scenes/frames/`.

```powershell
python -m unittest -v test_custom_scenes
```

### Claude as an AI provider

Claude appears in the provider lists for Reference Styles and the Style Library.
It uses the Claude Code CLI with your **claude.ai subscription sign-in**, found
on PATH, at `~/.local/bin/claude.exe`, or inside the Claude Code VS Code extension.
Run `claude auth login` once if needed. API-key logins and other API providers are
refused, and API key variables are removed from its environment. Requests run in
restricted mode with only the Read, WebSearch and WebFetch tools: no shell, no file
edits, no personal settings, hooks or MCP servers, and no saved sessions. The
model list offers **Opus**, **Sonnet** and **Haiku** (each the newest of its family)
or your Claude default. Requests count toward your plan's usage limits.

```powershell
python -m unittest -v test_style_library test_reference_styles
```

## Reference Styles with local Antigravity or Codex

For built-in animation, select **Video Turbo animation** under **Video creation**.

Choose **Create from Reference** in the sidebar, then select **AI provider** and
its model in the creation dialog. Both Codex / ChatGPT and Antigravity / Gemini
are available there, with a **Check connection** action. Each model dropdown loads
live choices from the selected local client: Codex uses `model/list` through its
app server, and Antigravity uses `agy models`. Only Gemini choices are shown for
Antigravity, and Codex models that explicitly lack image input are excluded for
reference analysis. **Refresh models** reloads the list after a sign-in or model
availability change. Saved choices are retained when switching providers; an
unavailable saved model is clearly marked and requires a new selection. Loading
or failed model discovery keeps analysis disabled until a valid choice is ready. Give the project a name and add
its exact spoken script, a reference video, your recorded voiceover, and optional
images or clips. The reference can be MP4, MOV, WebM or MKV, up to three minutes.
Uploaded assets are preferred; your selected AI can research missing public image and
YouTube sources.

In the project, choose **Analyze & plan scenes** to inspect and edit the result,
or **Analyze & build video** to run the whole production workflow. Existing
**Render preview frame**, **Build video**, download and publishing controls work
with the prepared scenes. Publishing still requires its normal explicit action.

The Antigravity option uses the official CLI (`agy`) on the same computer.
It does not use the API key or model selected for **AI script & assets**. The
initial model is `gemini-4-hydrogen-medium`; **Local AI connection** lets
you choose another available Gemini slug, set the CLI executable path, and check
the connection. Run `agy models` to list your account's available models. If
Google retires the saved model, requests switch to an offered model with the same
effort level (such as `-medium`) and the log names it.

Install the official CLI from [Google's Antigravity documentation](https://antigravity.google/docs/getting-started?tab=cli)
if necessary, then launch `agy` interactively once to sign in. The app discovers
`agy` on PATH, the standard Windows `%LOCALAPPDATA%/agy/bin/agy.exe` location,
or a project-local `output/tools/antigravity/agy.exe`. An explicit configured
executable takes priority. The desktop launcher is not a replacement for the CLI.
The integration uses [headless mode](https://antigravity.google/docs/cli/headless),
your local Antigravity sign-in, stdin prompts and structured JSON output. No
blanket tool-permission bypass is used. Gemini requests use your Antigravity
account's availability and quota. The connection is local; Gemini inference is
hosted, and reference frames, script and asset content read by the agent are
sent to the model.

Choose **Codex / ChatGPT sign-in** in **Analysis provider** to use Codex instead.
Video Turbo discovers the local `codex` executable on PATH or in the installed
Codex IDE extension; an explicit CLI path can also be entered. It uses
[`codex exec`](https://learn.chatgpt.com/docs/non-interactive-mode) with a read-only
sandbox, live search, attached reference sheets and image assets, and the same
structured scene-plan schema. Context is passed through stdin. The default
Codex model field is blank, which preserves the model configured in your local
Codex settings; an explicit model ID can be selected. Provider model/path
preferences are saved separately, so switching does not discard the other setup.

Codex must be [signed in with ChatGPT](https://learn.chatgpt.com/docs/auth), as
confirmed by `codex login status`. If needed, run `codex login` and finish the
browser sign-in. This provider does not read, copy or require an API key and does
not silently switch an existing API-key login to another authentication method.
It starts a separate local Codex request using the cached sign-in; it does not
control the open desktop conversation or inherit its chat history. Account access
and usage limits apply. Reference content read by the model is processed by the
selected provider's hosted service. The saved style profile records which provider
and model selection produced it, together with run/thread metadata.

Reference image downloads accept photographs up to 64 megapixels and 12 MB,
then preserve orientation/transparency and resize them to a maximum edge of
2560 pixels. Logo downloads retain their separate 16-megapixel limit. If asset
preparation fails after analysis, retrying the same inputs reuses the saved AI
plan and downloaded assets. Changing the script, voiceover, reference, uploaded
assets, style instructions, provider, or model requires a new plan.

New Reference Styles analyses use the directed compositions with moving depth
layers: grids drift slowly, curves change shape, and orbits and light shapes move
on one continuous clock. Scene handoffs overlap for up to 0.4 seconds without
shortening the video or moving narration/caption timestamps. Existing prepared
plans keep their renderer version until a new analysis is explicitly requested;
this update does not regenerate existing exports.

Captions keep English spelling and capitalization from the original script,
including terms inside Arabic sentences. Consecutive English words are grouped
left-to-right so names such as `Juice Jacking` and `Data Blocker` stay in order.
The director is also instructed to preserve those terms in on-screen headings.

The production responsibilities are:

- FFmpeg samples the reference at up to three frames per second, with a maximum
  of 120 timestamped frames. The selected AI views the resulting contact sheets.
- Whisper aligns your exact script with the recording. The selected AI uses those word
  timestamps to adapt scene starts to your narration.
- The selected AI returns a palette, typography category, shadows, floating motion,
  entrance/transition behavior, caption treatment, timestamped visual observations,
  asset sources, and a new scene plan. The spoken script stays unchanged.
- Python validates the data, fetches public images or YouTube sections when
  selected, and writes editable sections. Failed asset downloads stop preparation
  with a retryable error rather than silently dropping required media.
- Remotion renders floating objects, moving cards, two-asset collages and expressive
  typography using that profile. FFmpeg mixes the recording and optional project
  music and exports the finished MP4. Reference-style-only projects need no gameplay
  background.

This is an editable reconstruction using the supported scene compositions and
font families, not arbitrary generated animation code or a frame-exact clone.
The reference supplies style guidance; its footage and music are not reused.
Object cutouts work best with transparent PNG assets. Missing assets are researched
from public sources; this workflow does not include an image-generation service.
Check downloaded media for relevance before publishing.

The style profile and provenance are saved in `reference_style.json`; sampled
frames, model context and the raw plan are under `reference/`. Regular editor
sections and style settings live in `studio.json` and `config.json`. Script,
voiceover or reference changes require fresh analysis. Jobs use the existing
single-job queue and cancellation process, and interrupted analysis can be retried
without losing uploaded files. The normal AI, JSON-import and manual workflows
remain available.

Verify the integration:

```powershell
python -m unittest -v test_reference_styles test_video_studio test_ai_brief test_pipeline test_prepare_assets test_caption_alignment
node code/tests/reference-motion.cjs
```

### Reference scene direction and quality

New reference analyses use renderer version 3. The plan describes each scene's
background tone, fine-grid/orbit/spotlight backdrop, image presentation, emphasis
and transition, rather than applying one global card layout throughout.

Available compositions include floating objects, framed photos, layered collages,
typography, an original vector phone story, two-idea comparisons, key figures and
three-detail sequences. Supporting detail text comes from the scene plan. The
renderer does not invent statistics or reproduce a reference brand's interface.
The planner receives actual image dimensions, transparency and white-background
facts. White product photography can blend into a light stage, while transparent
cutouts and photographic cards have separate treatments.

The editor exposes the composition, scene background, backdrop, graphic theme,
image presentation and supporting details. Arabic emphasis highlights one phrase
inside the heading instead of repeating that phrase below it. New scene entrances
adapt to scene duration, keep headline text sharp, and preserve the full aligned
voiceover. Word captions use each scene's background contrast. Existing version 1
plans retain their original renderer until you analyze again.


### Flow finishing follows each reference

Each new Flow storyboard analyses its own reference and stores a finishing profile
in `flow_style.finishing`. This controls headline font family and movement,
heading placement and color, optional grids/overlays, depth motifs and strength,
transitions, caption presentation and sound accents. Captions remain independent
of the editorial display copy in each scene's `flow_text` object.

Serif display rendering uses a local/installed Bodoni font when available and
the bundled Amiri face otherwise; no proprietary font file is required in Git.

The lavender serif headlines, blur/slide entrances and large corner asterisks are
specific to the supplied reference for `first flow`. They are explicitly saved
on that project. They are never the fallback for a different reference. Without
an analysed finishing profile, decorative headings, depth shapes and sound cues
stay off. A reference can choose sans or mono type, simpler fades, arrows, orbits,
plain captions or cuts instead. Changed references discard prior-reference
finishing and headline overrides; reimporting clips for the same reference keeps
user edits.

Scene boundaries, recording length, clip trim points and word timestamps stay
fixed. An outgoing scene holds its last frame during any overlap, requiring no
extra clip footage. Set `"flow_finish": false` in project config to disable the
finishing pass. The Studio preview includes narration and selected sound cues;
the normal build mixes these with optional music before loudness normalization.

```powershell
python build_video.py --project "projects/first flow-e01081" --preview-only --preview-at 1.8
python -m unittest test_flow_finishing test_flow_workflow test_audio_finalization
node code/tests/flow-finish.cjs
```

## PC Tips & Tricks series

Use **PC Tips & Tricks** in Studio's sidebar to create numbered Shorts and Reels.
The entire series targets **Windows 10**. Each episode uses one practical tip, fast Egyptian Arabic narration, and the same
animated opening title with a different PC setup. The series rotates RGB gaming,
bright minimal, warm premium, futuristic, and cozy daylight setups. Wallpapers
and accessories vary for later parts. Part numbers are reserved when projects
are created, survive restarts, and are kept on retry; deleted episodes leave gaps.

Every new episode follows **numbered opening → visible problem → solution →
visible result**. The hook describes and demonstrates the symptom before any
settings instructions. Animated walkthroughs render it as a separate labeled
problem clip; real recordings must begin with that same demonstration.
When uploading footage, **What to record, in order** shows action-by-action
Egyptian Arabic instructions with exact menu labels, Windows 10 and
visible checkpoints. Capture the problem for 3–5 seconds, perform the solution,
then repeat the opening action and hold the successful result. Use Windows 10 for every shot.
**Copy recording steps** copies the guide; it is also saved as
recording-guide.txt beside the script and in the export package.
Older episodes show **Add problem opening & rebuild**. This preserves the
solution and part number, backs up the previous script, and prepares a new hook
and recording guide. Previous footage stays on disk; animation is regenerated,
and real footage needs a new upload containing the problem. Existing uploaded
narration must be re-recorded to include the new hook.

New plans, narration, recording instructions and tutorial visuals use Windows 10
only. Every step is checked against Windows 10 documentation. Saved episodes with
mixed-version instructions show **Update to Windows 10 & rebuild**. Continuing
re-researches the same technique, backs up the previous script and plan, and
regenerates its footage. Uploaded narration needs a new recording after conversion.
Existing Windows 10 animations show **Rebuild Windows 10 animation** when their
renderer is outdated. Previous media files stay on disk.


1. Open **Google first, fallback & recording session**. Scripts, animated scene
   plans, screen-action decisions and sampled-frame reviews try **Gemini through
   the signed-in Antigravity CLI first** (default `gemini-3.8-flash-high`).
   **ChatGPT through signed-in Codex** (default `gpt-6.1-sol`) is the fallback
   when Google is unavailable, reaches its limits, returns invalid data, or fails
   the candidate quality review. Each new step tries Google again.
   Setup images try Google's native image-generation tool, then ChatGPT's native
   tool, with artifact validation and visual review before accepting the image.
   **Check Google-first connection** makes a small request and reports which
   connection answered. Both executable paths and model IDs can be set here.
   Existing episodes and accepted assets are reused; changing the provider order
   does not regenerate them. Attempts and rejection reasons appear in the job log
   and `<project>/reference/pc-ai-routing.json`. Rejected structured candidates are
   retained in `reference/pc-last-candidate-<provider>.json`; Google's latest result
   and tool states are in `reference/antigravity-response.json`. Empty output after
   a blocked tool request is distinguished from non-JSON output.
   The existing **Google Flow** workflow prepares prompts and imports generated
   clips. There is currently no automatic Flow generation connection; PC setup
   generation continues through Google native images, then ChatGPT. Generated
   room imagery is separate from precise tutorial UI, which renders locally.
   No separately billed AI API is used. The clients retain their own credentials.
   API-key ChatGPT login is refused, API environment overrides are removed, and
   Antigravity with extra-credit spending enabled is refused. Studio does not
   purchase credits or enable overage. Included subscription limits apply.
2. Choose a **Video type** and click **Generate video**. Types include PC speed,
   shortcuts, useful Windows apps, file organization, common fixes, and **AI chooses**.
   No idea or project name is required. AI chooses a specific tip, researches it,
   writes the Egyptian Arabic script, then continues production. It checks the
   series topic history and stable technique IDs to avoid repeating previous tips;
   a duplicate is reselected once, then stopped if it repeats again. The chosen
   idea and script are saved, so continuing a project keeps the same episode.
   The script is saved in `script.txt`, with one narration line per tutorial step.
3. Choose **Tutorial visuals**: **Windows 10 animated walkthrough** or
   **Real Windows 10 screen recording**. New installations default to animation;
   existing saved recording preferences are preserved. The episode panel can
   switch a waiting episode too; click **Continue production** to apply the choice.
   **Series settings** saves the default for future episodes.
   Animated walkthroughs use Google-first routing to plan and review structured scenes,
   then render them locally with Remotion. Both the footage and tutorial labels
   identify them as illustrations, with Windows 10 shown. The simulation uses a left-aligned taskbar, square window
   frames, Segoe UI, classic context menus, and separate Settings, File Explorer,
   Clipboard, Notepad, Start, Task Manager and Control Panel layouts. Multi-window
   scenes show Notepad and Calculator overlapping, switching focus, snapping left/right,
   dismissing Snap Assist, and entering a verified addition. Animated idea selection
   checks these rendering capabilities before saving a script. Minimizing, restoring
   and closing windows are unsupported; illustrative app rows cannot prove resource
   savings. Animated performance episodes support a documented acrylic-transparency
   tip: open the same Start menu before and after turning off **Transparency effects**
   in Windows 10 **Personalization > Colors**. Start and the taskbar actually switch
   from translucent/blurred to solid backgrounds; no benchmark or measured resource
   savings are invented. Both endpoint views and the toggle are validated. Taskbar auto-hide
   tutorials move the cursor from the taskbar into the desktop, show the bar sliding
   away, then repeat with auto-hide off and hold the visible result for at least
   three seconds. The real Windows 10 Taskbar toggle and state continuity are validated. Script drafts get one bounded repair per provider after validation or
   quality rejection, followed by another independent review. An automatically
   chosen idea may be replaced within the selected video type when it cannot meet
   these requirements; a user-specified technique is preserved. Walkthrough plans
   require one entry per shot (including the opening problem) and get one bounded
   repair attempt per provider after validation or quality rejection. This mode
   never captures the desktop, uses its mouse, or runs AI-generated code.
   Scene plans and finished clips are cached for retries.
   For real footage, choose the dedicated recorder or upload your recording.
   Switching modes keeps the script, part number and narration; previous media
   stays on disk but is detached from the edit.
   **Production settings** are saved for later episodes. Narration defaults to
   your **ElevenLabs** default voice. Configure your default
   ElevenLabs voice and model once in Voice settings. You can instead choose to
   upload your narration or a real screen recording. To run
   automatically, launch Studio inside a **dedicated Windows 10 test session** with
   the required apps installed, then explicitly enable its recording runner.
   The runner controls that session's mouse and keyboard; it is not a remote VM
   provisioning service. It uses Pillow screenshots, Windows input APIs, and
   FFmpeg capture. AI response time is excluded from the action clips. Each
   step must produce a visible result before the runner accepts it; unsupported
   actions, blocked decisions, or unmet requirements stop the episode.
   Automatic ideas use built-in Windows apps to avoid installation, sign-in,
   administrator prompts and restart requirements.
4. Leave **Continue through production automatically** enabled in Production settings for production through
   export. Disable it to read/edit the script before starting asset generation.
   Missing recordings, narration, voice connection, or runner setup pause production with a
   specific next step. Uploading the missing recording or voiceover resumes it.
   **Series settings** in the episode panel opens the saved preferences and connections without
   creating another episode.
5. The existing audio alignment and normalization pipeline builds the video.
   Recorded steps are fitted to their narration windows, with the complete
   action and result retained. The intro ends when the first tutorial narration
   starts. Keep the numbered opening and the step-per-line structure when editing
   narration so shot cues remain aligned.
6. A model reviews sampled intro, problem and tutorial frames for visible layout/content issues.
   This review does not inspect every frame or assess audio pronunciation.
   Format checks and a successful review are required before Studio presents
   the episode as a completed export. Changed scripts, narration, media or saved
   scene settings invalidate the older completed export.

The project output contains `final.mp4` (1080 x 1920), `cover.jpg`,
`captions.srt`, `post-caption.txt`, and `sources.json`. The cover and post caption
are available from the episode panel; the existing video download and Publishing
workflow remain available after completion. Production does not automatically post.

Retries reuse saved scripts, setup images, verified recordings, matching
ElevenLabs takes, render caches, and successful reviews of an unchanged export.
There are no automatic paid API fallbacks. Eligible AI steps use your Google
subscription first, followed by ChatGPT. Candidate content is validated and
reviewed before acceptance. A failed final video review remains a failure: Studio
does not ask another reviewer merely to override a reported defect. If both
connections fail, progress is retained and production stops.
Optional ElevenLabs narration still uses your ElevenLabs account; uploading
your recording avoids that service.

Configuration and history: `output/pc_tips/settings.json` and
`output/pc_tips/series.json`. Episode state, plan, source links and review results
are in `<project>/pc_tips.json`. PC settings contain model IDs, executable paths and production preferences.
Authentication remains with the local Antigravity and Codex clients; Studio does not read, copy or export its credentials.

Offline verification (no provider requests or desktop control):

```powershell
python -m unittest -v test_pc_tips test_video_studio test_ai_generation
node code/tests/pc-tips.cjs
```

The browser/render check uses a separate validation server; start it with the
following command, then run the Node check from another terminal. It uses isolated
data under `output/pc-tips-review` and does not connect or publish accounts.

```powershell
python -c "from http.server import ThreadingHTTPServer; from pathlib import Path; from video_studio import Studio, Handler; p=Path('output/pc-tips-review'); s=ThreadingHTTPServer(('127.0.0.1',8772),Handler); s.studio=Studio(p/'ui-data',p/'ui-projects'); s.serve_forever()"
```

Subscription references: [Antigravity headless sign-in and permissions](https://antigravity.google/docs/cli/headless/),
[Google models and native image generation](https://antigravity.google/docs/models/),
[Google subscription benefits](https://support.google.com/googleone/answer/14534406?hl=en),
[ChatGPT sign-in](https://learn.chatgpt.com/docs/auth),
[native image generation](https://learn.chatgpt.com/docs/image-generation),
[subscription usage limits](https://learn.chatgpt.com/docs/pricing).
