# local-project (DEPRECATED)

A Grok skill. The session that runs it becomes a local project coordinator: it keeps a store on disk and delegates the work to background subagents.

## Install

Copy this folder to `~/.grok/skills/local-project`, or to `$GROK_HOME/skills/local-project` when that variable is set.

Turn on subagent messaging before the session that will coordinate. The skill stops before a spawn or a steer when `SendToAgent` and `send_subagent_message` are both missing. In `config.toml`:

```toml
[features]
active_agent_messages = true
```

Start a new session after that change. The flag does not apply to a session that is already open.

Invoke it with `/local-project`.
