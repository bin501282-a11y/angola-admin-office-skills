---
name: meeting-minutes
description: Turn a meeting transcript or notes into factual minutes with decisions, risks, dependencies, and owned action items.
---

# Meeting Minutes

Use this skill for project meetings, training discussions, coordination meetings, and review sessions.

## Extraction rules

- Record only what the source supports. Use “not discussed” or “owner to confirm” when evidence is missing.
- Separate confirmed decisions, proposals, open questions, risks, and action items.
- An action item requires an owner, due date, expected output, and status. Do not mark it done without evidence.
- Preserve the meeting date, attendees or roles, agenda, and source reference.
- Remove private side conversations, credentials, and unrelated personal information from shared minutes.

## Structure

Use [templates/meeting-minutes.md](../../templates/meeting-minutes.md).

## Review

- Check every number and date against the source.
- Convert relative dates to absolute dates using the meeting date and stated timezone.
- Confirm that an action is assigned to a role or person, not an unnamed group.
- List dependencies and blockers separately from completed work.
- Send only to the approved audience after checking attachments and visible metadata.

