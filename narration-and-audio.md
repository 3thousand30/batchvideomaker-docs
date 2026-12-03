---
layout: default
title: Narration and Audio
nav_order: 4
---

# Narration and Audio

## Recorded narration

Put `narration.mp3` in a video subfolder, or `video-name-narration.mp3` beside a named image group. BVM plays it as the complete voice-over from the beginning of that output. If it is longer than the normal slide timing, BVM extends the slide holds so the ending is not cut off.

A recorded voice-over takes priority over generated text-to-speech for its own video. Source `.txt` files can still be used as visible captions. This means the same batch can contain recorded narration, TTS narration, and silent videos.

If BVM cannot decode a detected narration file, that individual video is reported as failed with the file and decoder reason. Fix or replace the audio, then run the batch again.

## Text-to-speech

Turn on **Text-to-speech** in the **Voice** tab to read source caption text where no recorded narration is present. Windows voices run locally. Adjust the chosen voice and speed, then use **Hear it** before a large batch.

You can also configure a Cloud API profile through the key icon in the app header. BVM offers presets for ElevenLabs, OpenAI, OpenRouter, Azure Speech, and a compatible custom endpoint. You provide the key, model, voice, and endpoint details. Test a profile before a batch.

Cloud TTS sends the narration text, selected request settings, and API credentials to the provider you choose to create the audio. Images, output video, and normal source-folder data remain on your PC. API keys are protected with Windows DPAPI and are not shown in the app after saving.

## Music

Choose **Source files** to use the music inside each video source. Choose **Music library** to use a shared folder of tracks instead, then assign them randomly, in rotation, or as one track for every video. Turn on **Lower the music under narration** to duck the music during recorded or generated speech.
