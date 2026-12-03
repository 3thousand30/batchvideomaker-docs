---
layout: default
title: Output and Safety
nav_order: 5
---

# Output and Safety

Choose a separate output folder before making a batch. Rendering writes a new H.264/AAC MP4 for every ready source item without modifying the source images, caption files, MP3 files, or manifests. The optional **Generate YAML** action creates a new `video.yaml` in the selected video folder and does not replace an existing manifest.

Use the real frame preview to check aspect ratio, crop/fit, motion, and captions before rendering. A per-video aspect selection changes only that output for the current session; it does not change the original source folder.

During a batch, the action button becomes **Cancel** with a progress indicator. Cancellation stops after the current frame boundary. Videos that finished before cancellation stay in the output folder; incomplete outputs are removed.

When the batch is complete, use **Open output folder** to inspect the results. The activity log records completed videos, skipped items, warnings, and individual failures.
