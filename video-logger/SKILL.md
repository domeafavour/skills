---
name: video-logger
description: Generate timecoded story-beat log lines from a video. Use when given raw footage and asked to find the story, log moments.
disable-model-invocation: true
---

Stop working when no video files provided.

Extract the frame sheets from the video, analyze them, and write log lines following [LINE](./references/LINE.md) for commentary video editing.

Once complete, save them to a `LOG` file:

```plaintext
<CWD>/<defaults-to-video-file-name-if-not-provided>_LOG.md
```
