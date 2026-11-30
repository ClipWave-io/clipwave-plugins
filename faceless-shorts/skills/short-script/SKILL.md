---
name: short-script
description: This skill should be used when the user asks to "write a short script", "script a faceless video", "give me hooks", "make a shot list", or plan a TikTok, YouTube Short or Reel before generating anything. Produces a hook-first script and shot list without spending credits.
argument-hint: "[topic] [length] [language]"
---

# Scripting a faceless short

Turn a topic into a script and shot list. Call no ManyMotions tool: this step is free.

Brief: $ARGUMENTS

## Defaults

Use these for anything the user left out, and state them in one line:
30 seconds, 9:16, English, calm narrator, one consistent visual style.
Ask a question only when there is no topic.

## Facts first

For history, science, news, health or money topics, verify each factual claim
with web search when it is available and list the sources under the script.
Mark anything unverified as such. Never invent quotes, dates or numbers.

## Script

1. Offer 3 hooks, each speakable in about 2 seconds. Use the strongest one in the script.
2. Open on the hook. No greeting, no channel intro.
3. Add one new piece of information per beat, with a turn near the middle.
4. Pay off the hook before the end, then close with one short question or call to action.
5. Budget about 2.3 spoken words per second (about 70 words for 30 seconds).
   Adjust for the language.

## Shot list

One row per shot, 3 to 8 seconds each, durations adding up to the target length:

| # | Seconds | Narration | Visual prompt |
|---|---|---|---|

Write each visual prompt as a complete, self-contained description: subject,
setting, light, style and camera movement. Repeat the style and any recurring
character description word for word in every prompt, because each shot is
generated separately. Ask for no on-screen text and no speech in the prompts.
Use no real people's likenesses, branded characters or logos.

## Output

Return the hooks, the script, the shot table, one caption and three hashtags.
Offer to produce it with the `make-short` skill.
