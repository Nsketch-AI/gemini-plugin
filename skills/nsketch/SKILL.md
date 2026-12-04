---
name: nsketch
description: >
  Make images, video, voice and edits with Nsketch AI. Use when the user asks
  for an image, a video clip, an animation of a picture, a voiceover, a
  lipsync, a character swap in a video, an upscale or a background removal.
---

Use the Nsketch MCP tools. Each tool describes its own inputs; this is how they fit together.

## Pick the tool

- Image from a prompt, or an edit of an image: `generate_image`
- Video from a prompt, or from an image: `generate_video`
- A named template or effect: `list_templates`, then `use_template`
- Swap or replace a person in an existing video: `quote_keshin`, then `generate_keshin` once the user accepts the price
- Speech: `generate_voice`. A voice from a sample: `clone_voice`
- Talking photo or dubbed video: `lipsync`
- Copy the motion of one video onto a character: `motion_transfer`
- Sharper or larger image: `upscale_image`. Cut out the subject: `remove_background`

Call `list_models` when the user names a model you do not know, or asks what is available.

## Files

A public https link to an image or video can be passed as it is. For a file on disk, call `upload_media` first and pass the link it returns.

## Waiting for the result

Image, video and motion jobs return a `request_id`. Poll `get_generation_status` with it, and with the model and endpoint the first call returned, until the job is done. Video takes minutes. Then give the user the result link.

## Credits

Every generation spends the user's Nsketch credits. `get_credits` shows the balance. Say the cost before a job that is expensive for its kind, such as a long video at high resolution.
