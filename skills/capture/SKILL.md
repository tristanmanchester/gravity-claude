---
name: capture
description: Save an idea, checklist, picture or voice memo to Gravity, or update an existing Gravity note. Use when the user asks to capture, append, transcribe or edit something in Gravity.
---

# Capture a thought

Save what the user asked to keep. Preserve their wording unless they asked for a summary. For “save the decisions from this chat”, extract the decisions and any agreed owners or dates. Leave out the rest of the conversation. The first line becomes the title.

- Use `add_note` for a new thought. Put related checklist items together using Markdown lines like `- [ ] Call the vet`.
- A prefix such as `todo:` sets the tag. If choosing a tag, reuse the user's spelling from `list_tags`. Supply it once, in the text or as the tag field.
- Use a fresh UUID as `request_id` for each new capture. Retry an interrupted request with the same ID and arguments.

## Change an existing note

Find it with `search` and read it with `fetch`. If several plausible matches remain, distinguish them by title or date before editing. Preserve the tag and image markers. Pass the current `metadata.revision` as `revision`.

To add a paragraph, use `append_to_note` with a fresh `request_id`. To tick off milk, use `edit_note` with `old_text` equal to `- [ ] milk` and `new_text` equal to `- [x] milk`. Include surrounding lines if necessary to make the match unique. On conflict, fetch again and check whether the change already landed. Editing keeps the note in place.

## Pictures and recordings

Use `upload_image` for each picture. Pass its returned ID in `image_ids` when saving or appending. For inline placement, also include the returned marker at the intended position.

Use `add_voice_note` to save a recording as spoken. For a transcript alone or a cleaned-up summary, use `transcribe_audio` and save only if requested. Supply exactly one of `audio_url` (HTTPS), `audio_base64` (up to 2 MB) or `upload_id`. For larger files up to 100 MB, use `upload_audio`, PUT the recording to its one-time upload URL and pass its ID. Use a fresh request ID for each transcription and reuse it on retry.

Report what changed and link to the returned note when available.
