---
name: automate
description: Create or manage Gravity phone alerts, webhooks and AI routines, or pass work between assistants on the same note. Use for future triggers, delivery problems and tagged handoffs in Gravity.
---

# Automate a Gravity list

For a recurring request, identify what should match and where the result should go. For a one-time lookup use `list_notes`. For a single handoff use the steps below.

## Set up a rule

“Alert my phone when a note gets the urgent: tag” maps to `create_automation` with these fields and a fresh UUID as `request_id`:

```json
{"tag":"urgent","destination":{"kind":"push"}}
```

The phone needs notifications enabled in Gravity. An existing match does not cause a notification at setup. The user's own edits do not send phone alerts.

For a topic anywhere use `hashtag`. For a marker immediately after an optional tag use `leading_hashtag`. Combine a tag with one of these fields to require both. Enable `include_edits` only for changes while a note continues to match.

For a webhook, use the HTTPS URL the user specifies. Use `include_note_text` only when the user wants the content sent there. To reuse a destination, get its ID from `list_automations` and pass `{"kind":"reuse","automation_id":"…"}` as the destination. Keep private URLs and tokens out of replies.

Report the filter, destination type and enabled state. An identical rule may already exist and still be paused. On a timeout retry a create, update or test with the same request ID and arguments.

## Inspect or change a rule

Use `list_automations` for the current ID, version and delivery status. Supply `automation_id` and `version` when changing it. Send only the changed fields to `update_automation`, such as `enabled` set to false for a pause. Use `delete_automation` for removal.

A requested `test_automation` sends a fictional event to the real destination. Check the result with `list_automations` using the returned event ID as `test_event_id` alongside the automation ID. A queued event is pending. For a requested retry, pass the current `last_delivery.retry_id` to `retry_automation_delivery` with the ID and version.

## Hand work back on the same note

Use the user's routing convention. For example, create a note with `add_note`, `tag` set to `research`, `text` set to `#garden Which plants tolerate shade?` and `return_tag` set to `me`. A tag records who should take the next turn. Starting another service automatically requires a configured trigger.

Before answering, `fetch` the note and check that it is active, still assigned to the intended recipient and still needs a reply. Check `metadata.return_tag`. Use `reply_to_note` with `note_id`, the current `revision`, a fresh UUID as `request_id` and the answer as `text`. Supply `to_tag` if the user specified another destination or the return tag is missing. This appends a byline and changes the tag together, which may trigger an automation. On conflict, read the note again before acting.
