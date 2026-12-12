# Relay for Windows

Relay connects Claude Code, Codex and Google Antigravity CLI (agy) on one computer. Start with a single message and check for a reply before assigning work.

## Choose a task

| I want to | Guide |
| --- | --- |
| Install Relay and get my first reply | [Windows quick start](https://github.com/MeGaNeKoS/agentic-relay/wiki/Quick-start#install-on-windows) |
| Use Codex to coordinate Claude and agy | [Three agent walkthrough](https://github.com/MeGaNeKoS/agentic-relay/wiki/Three-agent-walkthrough) |
| Connect a second Claude account | [Directory search order](https://github.com/MeGaNeKoS/agentic-relay/wiki/Command-reference#multiple-claude-accounts) |
| Start an agy reviewer | [Launch and automatic replies](https://github.com/MeGaNeKoS/agentic-relay/wiki/Command-reference#start-agy) |
| Find a missing reply | [Troubleshooting](https://github.com/MeGaNeKoS/agentic-relay/wiki/Command-reference#troubleshooting) |
| Understand caller checks and storage | [Routing and trust](https://github.com/MeGaNeKoS/agentic-relay/wiki/Routing-and-trust) |

## Try a round trip

Ask Claude Code to print its `CLAUDE_CODE_SESSION_ID`. Replace `SESSION_ID` in this prompt and paste it into Codex.

> Use Relay to send “Please reply with PONG” to Claude Code session SESSION_ID.

Claude answers with `relay reply MESSAGE_ID "PONG"` using the message ID at the top of the incoming body. A delivery confirmation means the receiving system accepted the message. Seeing `PONG` confirms the return route.

[Download Relay](https://github.com/MeGaNeKoS/agentic-relay/releases/latest/download/relay.exe) · [All commands](https://github.com/MeGaNeKoS/agentic-relay/wiki/Command-reference)
