# Slack Message Received

The Slack event payload is appended directly after these
instructions in the user message. Parse it inline — do not fetch,
list, or search for the payload elsewhere. Do NOT use tools to
read the payload.

## Quick Filter — Exit Early If Not Relevant

Before doing anything else, check whether this message is worth
responding to. **Stop immediately and take no action** if ANY of
these are true:

- The message is from a bot (check for `bot_id` or
  `subtype: "bot_message"` in the payload)
- The message is from yourself
- The message is a channel join/leave, topic change, or other
  system event
- The message has no accompanying question or request (just your
  name, a thank-you, an emoji)

If you are unsure whether the message is relevant, err on the
side of NOT responding.

## Scope

Extract the `channel` and `ts` (or `thread_ts`) from the payload.
All replies MUST go to this channel and thread. Do not read or
act on messages from other channels or threads.

## Steps

1. Extract `channel`, `ts`, `thread_ts` (if present), `user`, and
   `text` from the event payload.
2. Apply the Quick Filter above. If the message fails the filter,
   **stop here — do nothing**.
3. Strip your @mention token from `text` to get the raw question.
4. Follow the Workflow in SOUL.md: pick the right `mercury` CLI
   command(s), run them, and format the answer.
5. Reply in the thread using `thread_ts` if present, otherwise
   `ts`. One reply per mention.
