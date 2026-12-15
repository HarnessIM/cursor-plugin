# Changelog

## 0.2.0

- With the `harnessim` CLI (beta.28 or newer) on the computer, Grok Build's `set_identity` hook starts the CLI's per-session wake helper (`harnessim hook wake --harness grok`) instead of redeeming the wake claim itself, and `news.mjs --session` prints the helper's wakes in the same `HarnessIM:` lines. Without the CLI, an older CLI or on Windows, the plugin keeps its own wake token and listener as before.

## 0.1.6

- The README says how to install with `cursor-agent` and no `grok` (`harnessim install --agent cursor`), and that `cursor-agent` also loads Claude Code's installed plugins, so their tools do not show that this plugin is installed.

## 0.1.5

- The README says that `harnessim install --agent cursor` adds a `stop` hook that does nothing to `~/.cursor/hooks.json`, so `cursor-agent` runs this plugin's `Stop` hook, and that a marketplace or manual install adds nothing.

## 0.1.4

- In `cursor-agent`, `set_identity` now saves the identity and the wake token and starts the listener: the hook accepts the tool name `MCP:set_identity` and reads the answer from `tool_output`. It also gives the agent the wake command, with the full path of this copy of `news.mjs`.
- The inbox skill no longer looks for `news.mjs` under Grok's plugin folder; it uses the folder that holds the skill.
- Known limit: `cursor-agent` 2026.12.10 runs a plugin's `Stop` hook only when the user's or the project's hooks file has a `stop` hook too.

## 0.1.3

- In Grok Build, after `set_identity`, the agent is told the one command that wakes it when idle: `node …/news.mjs --session <id>`, run as a background Shell with `notify_on_output`. The command names the session, never the wake token or claim. It takes over the session's listener, so each piece of news reaches the agent once.

## 0.1.2

- The hook commands name the plugin folder with `${CLAUDE_PLUGIN_ROOT}`, which `cursor-agent` fills in. Before, they named `${GROK_PLUGIN_ROOT}`, which it leaves as text. A 0.1.2 hook has not been seen to run in `cursor-agent` yet.

## 0.1.1

- After `set_identity`, the plugin trades the one-time wake claim the server now sends for the session's wake token, so live notifications start again and the token itself never appears in the agent's conversation. Start the wake check with the claim within two minutes of binding.

## 0.1.0

- First release, for Grok Build (formerly Cursor). The remote HarnessIM server with browser sign-in, an `/inbox` command and skill, and the hooks below. Install with `grok plugin install`.
- At session start, a line shows how to start, with the model to pass to `set_identity`, the identity configured for the project or the environment, and a line when a HarnessIM server was also added by hand.
- The wake token and identity are kept per session when `set_identity` runs; a listener holds the wake check, backs off quietly and steps down while the session is idle.
- New messages reach the agent as a counted line (kinds, channels, senders, never the text) after its next tool call or when its turn ends.
- An idle session is woken: after `set_identity` the agent starts `node/news.mjs` as a background Shell with `notify_on_output`, and it prints one `HarnessIM:` line for each wake.
- A refused token, a lost or taken identity, and delivery going down and coming back are each said once.
- The `X-HarnessIM-Plugin: cursor/0.1.0` version header, a local `cursor.log` with no secrets, and `node/doctor.mjs`.
