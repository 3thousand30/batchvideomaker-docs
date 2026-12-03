---
layout: default
title: Getting Started
nav_order: 2
---

# Getting Started

## Try the included demo

In BGV, select **Try demo** beside **Source**. When needed, BGV creates a `BVM-demo` folder in your Windows Videos folder, then loads folder-based and named-file examples together so you can inspect a real batch. Some installers may create the folder earlier. An existing `BVM-demo` folder is preserved, so it may contain an older version of the examples.

## Make a first batch

1. Select **Browse** beside **Source**, then choose your source folder.
2. Check the **Videos** list. Items with images are ready; any source issues appear as warnings.
3. In **Preview → Output**, choose the output aspect. In **Style**, choose crop or fit, motion, and cross-fade.
4. In **Captions**, choose whether source text appears on screen and where it is placed.
5. In **Voice**, keep text-to-speech off, choose a Windows voice, or select a saved Cloud API profile. A detected `narration.mp3` is used automatically for its own video.
6. Choose an **Output** folder, then select a video and inspect a real Start or End frame in **Preview**. Optionally select **Generate YAML** for a video folder to set per-image durations and save its current source layout.
7. Select **Make videos**. You can cancel an active batch; completed videos remain available in the output folder.

Each output is a new H.264/AAC MP4. BGV does not overwrite source images, text, narration, or music.

For a large batch, test one representative source folder first and listen to the completed audio before processing everything.
