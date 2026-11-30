# Captions and export

## Read the timeline

Call `video_editor_get_timeline`. Use the real `duration_sec` and
`timeline_start_sec` values, not the planned ones. If the narration is longer
than the picture, tell the user and propose a trim to the script or an added
shot (an added shot needs approval).

## Build the SRT

- Use the approved narration word for word, in its original language.
- 2 to 6 words per cue, broken at natural pauses.
- No overlapping cues; the last cue ends within the video.
- Timings are estimates from the clip boundaries. Say so, and offer to adjust
  after the user has watched the export.

## Burn in

`video_editor_upload_captions` takes inline SRT or VTT. Defaults: `wordpop` mode,
`tiktok` style, `y_pct` around 65 to stay clear of platform buttons. Other modes
are `static` and `karaoke`; other styles are `classic`, `bold` and `minimal`.
The call replaces existing captions unless `append: true` is passed.

## Transitions

Default to hard cuts. Use `video_editor_set_transition` only where a change of
time or place benefits from it.

## Export

Call `video_editor_export` and return `video_url`. Exporting does not spend
credits. Export again after changes the user asks for.
