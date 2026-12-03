# Batch Generate Video documentation

Batch Generate Video turns prepared images, captions, and optional music into finished local MP4 videos. Choose one source folder: BGV automatically recognizes both supported layouts, even when they are mixed together. If you choose cloud narration, the narration text is sent to your selected provider.

## Try the installed demo

Select **Try demo** in the app to prepare and open the ready-to-run `BVM-demo` folder in your Windows Videos folder if it is not already present:

```text
Videos\BVM-demo\
  Folder in folder example\
  Folder with named files example\
```

In the app, select **Try demo** beside Source. It loads both examples so you can inspect the resulting videos in one batch. The first example has two video folders and their own small original music beds. The second has no music, so it demonstrates choosing a shared **Music library** in BGV.

## Folders inside

Every immediate subfolder becomes one video.

```text
My batch\
  video-1\
    01.jpg
    02.jpg
    script.txt
    music.mp3
  video-2\
    01.jpg
    02.jpg
    03.jpg
    script.txt
    music.mp3
    narration.mp3
```

`script.txt` supplies one non-empty line per image, in image order. Alternatively, pair each image with a same-named `.txt` file, such as `01.jpg` and `01.txt`. Add `narration.mp3` when you have a recorded voice-over for the whole video. It plays from the start and BGV extends the slide holds evenly if needed, so no spoken ending is cut off. `music.mp3` is the optional background bed; it can be present with or without narration.

If `narration.mp3` is present, BGV uses it instead of generated text-to-speech for that video. The `.txt` captions are still available for on-screen text. This lets one batch mix recorded narration, text-to-speech, and silent videos without extra modes.

### Use `video.yaml` for exact timing

Put `video.yaml` inside a video folder when the normal image-and-script convention is not enough. A manifest explicitly controls slide order, slide hold, aspect, music, and narration. This is especially useful for a narrated quote followed by a short silent end card.

```yaml
aspect: '9:16'
music: calm-bed.mp3
slides:
  - image: quote.png
    text: "[emotion=reflective][pace=slow]Your quote goes here."
    seconds: 7.5
  - image: end-card.png
    text: ""
    seconds: 1.5
```

The slide list is the exact playback order. An empty `text` value means no generated speech for that slide; background music or full-video recorded narration can still play. The example's delivery tags require a compatible TTS provider. The manifest overrides `script.txt` and the normal filename convention for that folder. See [Source Layouts](source-layouts) for the complete reference.

## Named files

To make several videos from files in the selected source folder, end image names with their slide number. Everything before the final number is the video name.

```text
My named batch\
  video-1-01.jpg
  video-1-02.jpg
  video-1.txt
  video-1-narration.mp3
  video-1-music.mp3
  video-2-01.jpg
  video-2-02.jpg
  video-2.txt
```

`video-1-01.jpg` and `video-1-02.jpg` become the video named `video-1`. `video-1.txt` supplies its captions, one non-empty line per slide. Add `video-1-narration.mp3` for its recorded voice-over and `video-1-music.mp3` for its background bed. You can also select **Music library** in BGV to use one track, rotate tracks, or assign one at random.

Both arrangements work in the same selected source. For example, a source can contain `client-a\` and `client-b\` video folders alongside `promo-01.jpg`, `promo-02.jpg`, and `promo.txt`; BGV lists all three videos together.

## Cloud narration (optional)

The **Voice** tab starts with local Windows narration. Select **Cloud API** to
use a bring-your-own-key provider instead. Choose **API settings** to add a
named narration profile, select its provider, enter a model and voice, save the
key, then use **Test connection** before rendering a batch.

Available presets are **ElevenLabs**, **OpenAI**, **OpenRouter**, and **Azure
Speech**, plus a custom OpenAI-compatible text-to-speech endpoint. OpenRouter's
voice and model must be a supported pair; its current catalog can change, so
confirm both in your OpenRouter account before a batch.

BGV stores API keys separately from profile settings using Windows DPAPI. Keys
are not shown after saving, logged, or included in exported source folders.
When cloud narration is enabled, the text of each caption/narration line is sent
to the provider you selected to generate its audio. Images, source folders, and
finished videos stay on your PC.

Recorded `narration.mp3` files never leave your PC and take priority over
text-to-speech for their own video.

## Before rendering

Use the real frame preview to check crop/fit, captions, motion, and cross-fades. Select a video in the list to set its output aspect without changing the source files. Finished videos are local H.264/AAC MP4 files in the output folder you choose.
