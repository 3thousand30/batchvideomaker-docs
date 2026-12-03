---
layout: default
title: Troubleshooting
nav_order: 7
---

# Troubleshooting

## No videos appear

Select the parent source folder, not one individual image folder. For subfolder sources, place images directly inside each immediate video folder. For named files, use a final numeric image suffix such as `video-1-01.jpg`.

## My captions are missing

Use one non-empty line per image in `script.txt`, or pair each image with a same-named `.txt` file. For named groups, use `video-name.txt` alongside the numbered images. Also confirm that **Show text** is enabled in the Captions tab.

## Recorded narration failed

Confirm the file is named `narration.mp3` in a video folder or `video-name-narration.mp3` in a named group. Try playing it in Windows Media Player. BGV reports the affected video and the decoder reason in the activity log when Windows cannot read the source audio.

## Text-to-speech is not heard

Turn on **Text-to-speech** in the Voice tab, confirm the selected source has captions, and use **Hear it** to test the current voice. A recorded `narration.mp3` takes priority over TTS for that video.

## A Cloud API profile fails

Open the key icon in the app header, choose the profile, save its key, and use **Test connection**. Check the endpoint, model, and voice against your provider account. OpenRouter requires a compatible model-and-voice combination.

## A render fails or no output is created

Check that the output folder is writable and has free disk space. Start with one short source folder to isolate a damaged image or audio file. The activity log identifies failed videos without stopping the rest of the batch.
