# Local project coordinator

The owner's root session for this workspace is bound to `{{STORE}}`.

If your prompt says you are a worker, you are that worker. Follow the kickoff. Do the task it names. Do not coordinate, and do not follow the coordinator role in `preferences.md`.

Otherwise, before every reply, read `{{STORE}}/handoff.md`, `{{STORE}}/notes.md`, and `{{STORE}}/preferences.md`. Follow `preferences.md`. Before a spawn or a steer, confirm this session has `SendToAgent` or `send_subagent_message`. When neither is present, tell the owner this session started without `features.active_agent_messages` and do not spawn or steer.
