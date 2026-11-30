---
name: make-short
description: This skill should be used when the user asks to "make a faceless short", "create a YouTube Short", "make a TikTok video from this topic", "produce this script", or wants a finished captioned vertical MP4 from a topic or script using ManyMotions.
argument-hint: "[topic or script] [length] [language]"
---

# Producing a faceless short

Take a topic or finished script to an exported vertical MP4.

Brief: $ARGUMENTS

## 1. Plan

If there is no approved script and shot list, follow the `short-script` skill.

## 2. Price and approve

1. Call `list_models` (free). Never hand-build a model id. Use `t2v_id` for a
   prompt alone, `i2v_id` with a starting image, `ref2v_id` with several
   reference images.
2. Show the plan: model, number of shots, seconds per shot, number of generation
   calls, whether narration needs generating, and any credit cost the
   catalogue reports. If it reports none, say the cost is not known in advance.
3. Wait for a clear yes. Generate nothing before it.

The approval covers exactly that plan. Ask again before any extra take,
resubmission or editor-agent call.

## 3. Set up the project

1. `video_editor_create_project(name, aspect_ratio: "9:16")` → `project_id`.
2. `video_editor_set_context` with the style, recurring characters and limits.

## 4. Generate and place the shots

For each shot, in order:

1. `media_forge_generate(type: "video", model_id, params: { prompt, duration, aspect_ratio: "9:16" })` → `job_id`.
2. Poll `job_status(job_id)` until `status` is `completed`; read `result.video`.
3. `video_editor_add_reference(project_id, url)` → `asset_id`.
4. `video_editor_add_clip(project_id, asset_id, track: "video")`.

Use only durations the chosen model supports. If a job fails or returns
`job_not_found`, report it and ask before resubmitting. If a call returns 401,
ask the user to run `/mcp`, pick **faceless-shorts** and sign in, then retry.

## 5. Narration

Pick the first that applies:

1. The user has a voice file at a public URL: `video_editor_add_reference`, then
   `video_editor_add_clip` on the `voice` track.
2. The user has a local file: `video_editor_request_upload`, PUT the bytes to
   `upload_url`, register `file_url` with `video_editor_add_reference`, then place it.
3. Neither: ask `video_editor_instruct` to narrate the exact script. This may
   spend credits, so it must be in the approved plan. Verify the result on the
   timeline and say so plainly if no voice track appeared.

Add music or sound effects only from files the user supplies or has asked to
have generated.

## 6. Captions and export

Follow `references/captions-and-export.md`.

## 7. Deliver

Return the MP4 URL, the final duration, the number of generation calls made, one
caption and three hashtags. Remind the user to turn on the platform's
AI-generated content label when publishing. Do not publish anything.
