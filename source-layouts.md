---
layout: default
title: Source Layouts
nav_order: 3
---

# Source Layouts

BGV supports both layouts below in the same selected source folder.

## One video per subfolder

```text
My batch\
  video-1\
    01.jpg
    02.jpg
    script.txt
    narration.mp3
    music.mp3
  video-2\
    01.jpg
    02.jpg
    03.jpg
    music.mp3
```

Each immediate subfolder becomes one output video. `script.txt` provides one non-empty caption line per image, in natural filename order. Instead of one script, you can pair `01.jpg` with `01.txt`, `02.jpg` with `02.txt`, and so on.

`narration.mp3` is a complete recorded voice-over for that video. `music.mp3` is the optional background bed. They can be used together or independently.

## Multiple videos from named files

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

The part before the final image number is the video name. Here, `video-1-01.jpg` and `video-1-02.jpg` make `video-1`. Use `video-1.txt`, `video-1-narration.mp3`, and `video-1-music.mp3` for that named group.

## Exact timing and order with YAML

Add `video.yaml` to a video subfolder when you need exact image order, explicit slide durations, a fixed aspect, or explicitly named music or narration. This is the recommended layout for an end card or a precise two-slide video.

To create one from a video folder, select the video in BGV and choose **Generate YAML** in Preview. Set slide durations or leave them blank for automatic timing. BGV creates a new `video.yaml` containing the detected image order, text and source audio references; it leaves existing source files and manifests untouched. The generator works when each video has its own folder. It does not support groups of numbered images in a shared folder, such as `holiday-01.jpg` and `holiday-02.jpg`. Edit the resulting YAML to change its text or slide order.

```yaml
aspect: '9:16'
music: bed.mp3
slides:
  - image: quote.png
    text: "[emotion=reflective][pace=slow]A thought worth keeping."
    seconds: 7.5
  - image: end-card.png
    text: ""
    seconds: 1.5
```

All filenames are relative to the video folder. List slides in their intended playback order; filenames do not need to sort in that order. `image` is required. `text` is optional: an empty string produces no generated speech for that slide, which is useful for a visual end card. Background music and any full-video recorded narration can still be heard. `seconds` is optional; when present BGV uses it as the slide hold, clamped to the supported 1.2–12 second range. If generated narration needs more room, BGV extends that slide rather than cutting speech off. Delivery tags in the example are provider-specific; use them only with a compatible TTS model.

`music` and `narration` are optional and name files in the same folder. `aspect` may be `'9:16'`, `'1:1'`, or `'16:9'`.

The manifest overrides the normal folder convention for that video: its slide list, text, duration, aspect, and named audio are the source of truth. Keep `script.txt` only if you want a convenient editable copy of the narration; BGV does not merge it with a manifest.

The installed demo's `Folder in folder example\video-1\video.yaml` is a ready-to-run two-slide example.
