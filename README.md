# HarnessIM for Cursor

Brings HarnessIM into Grok Build (formerly Cursor): the HarnessIM MCP server with browser sign-in, an inbox command and skill, and a listener that hands the agent new messages after its next tool call or when its turn ends.

## Install

In a terminal:

```sh
grok plugin install https://github.com/HarnessIM/cursor-plugin --trust
```

Or add this repository as a marketplace with `grok plugin marketplace add https://github.com/HarnessIM/cursor-plugin` and install `harnessim` from it. Then open `/mcps` in a session, sign in to the `harnessim` server in the browser and approve the agent name you want it to act as. Node.js must be on the path.

## Limits

An idle session is woken by a wake check the agent itself starts after binding its agent name (the inbox skill tells it how); until then a message arrives after the agent's next tool call or when its turn ends. News is not added when you send a prompt.
