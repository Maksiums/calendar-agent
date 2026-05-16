# Architecture Notes

## Working Style

Use a lightweight ports-and-adapters architecture with DDD-lite vocabulary.

The goal is not to create layers for their own sake. The goal is to keep calendar behavior testable and independent from volatile integrations: Telegram, Google Calendar, local LLMs, and future storage choices.

## V1 Workflow

```text
User message
  -> parse event draft
  -> apply deterministic defaults and validation
  -> store pending action
  -> ask for confirmation
  -> create Google Calendar event after confirmation
```

## Initial Domain Vocabulary

- `EventDraft`: proposed event details before creation.
- `PendingAction`: a user-confirmable action, such as creating an event.
- `Confirmation`: the user's approval, edit request, or cancellation.
- `CalendarEvent`: an event that exists in a calendar provider.
- `DurationPolicy`: deterministic rules for missing durations.
- `ConflictWarning`: deterministic warning about overlapping calendar events.

## Initial Ports

- `IntentParser`: turns an incoming message into a structured event draft.
- `Calendar`: reads calendar context and creates events.
- `PendingActionStore`: stores drafts awaiting confirmation.
- `Notifier`: sends proposal, confirmation, and error messages.
- `Clock`: provides current time for deterministic tests.

## Initial Adapters

- CLI adapter for local testing.
- Telegram adapter for phone use.
- Google Calendar adapter for writes and conflict checks.
- Rule-based parser first, local LLM parser later.
- File or SQLite pending-action store, depending on how much state v1 needs.

## Safety Defaults

- Require confirmation before every calendar write.
- Default timezone: `Europe/Warsaw`.
- Default duration when missing: 60 minutes.
- If a default duration overlaps an existing event, warn before confirmation.
- Keep Telegram access allowlisted to one user at first.

## DDD Boundary

Use domain language where it clarifies the calendar workflow. Avoid heavy DDD ceremony until the model proves it needs it.

The application core should not depend on Telegram callback shapes, Google event JSON, OAuth token files, or local LLM request formats. Adapters translate those external details into the app's vocabulary.
