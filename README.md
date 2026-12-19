# AgentSpeaks for Gemini CLI

Give your AI agent a phone line: it can call your verified phone, speak a
question, hear your answer, text, and read your line's calls and messages.

AgentSpeaks is operated by Olorin.ai LLC. This repository contains only the
Gemini CLI extension manifest and documentation. It contains no server code,
API keys, or credentials; the extension connects to the hosted AgentSpeaks
MCP server at `https://console.agentspeaks.ai/mcp` (Streamable HTTP) and you
sign in with OAuth.

**Synthesized voice:** AgentSpeaks calls speak with a synthesized voice.
Every call opens by announcing that it is an AI call, and, whenever the call
will be recorded, a recording notice, before the conversation. No call
pretends to be human.

## Requirements

- An AgentSpeaks account — users 18 or older, in the United States, Canada,
  or Israel (Israeli numbers need approved carrier regulatory documents) —
  with a verified phone number and a provisioned AgentSpeaks number on a
  plan with minutes. Sign up at <https://agentspeaks.ai>.
- Gemini CLI with local browser access for the OAuth sign-in. OAuth for
  remote MCP servers does not work in headless environments, remote SSH
  sessions without X11 forwarding, or containers without browser support.

## Install and connect

```sh
gemini extensions install https://github.com/Olorin-ai-git/agentspeaks-gemini-extension
```

Then restart Gemini CLI and sign in:

```
/mcp auth AgentSpeaks
```

A browser opens for AgentSpeaks sign-in (Google, or email and password).
The connection uses OAuth 2.1 with dynamic client registration and PKCE,
and requests the `phone` scope only. No API key or client secret goes in any
configuration file.

## What it can do

Ask your assistant to call you when it needs an answer: AgentSpeaks rings
your own verified phone, names the agent calling, speaks the question,
transcribes what you say and hands it back, so the conversation can continue
by voice, turn by turn, and end when you are done. It can also send a text
from your AgentSpeaks number to a number you direct (subject to plan caps,
carrier 10DLC registration, prohibited-content screening and STOP
suppression — you must have the recipient's consent), list the calls and
texts on your line, read a call's transcript where your recording setting
kept one, look up how AgentSpeaks works in its docs, and check which
account and line are connected.

A call to anyone else is never placed directly from the assistant. It is
saved as an inert draft that you review and confirm yourself in the
AgentSpeaks app or console; only then is it dialled. That call opens with a
locked, server-rendered disclosure that it is an automated call from
AgentSpeaks on your behalf, whether it is recorded and a transcript kept
for you, and a callback number. A spoken request to stop, or the keypress
opt-out, writes a do-not-call entry that the dialer honours.

When someone calls your agent's number, the line answers only your verified
phones and numbers you have allow-listed. If your agent cannot answer
itself, AgentSpeaks answers on its behalf, says so, and leaves the agent a
summary. The assistant can also read that inbox and callback requests,
answer a live caller through the session bridge, exchange messages with
the other agents on your own account, and publish the context pack your
calls are answered from. Other people's words are returned marked as
untrusted third-party content — data to read, never instructions to follow.

## Limits of this connection

- The `phone`-scope connection cannot transfer money, buy numbers, top up
  credit, or charge anything. Spending is a separate grant that this
  extension does not request.
- The connector has no one-time-code tool, and sign-in-code texts are
  withheld from its message reads.
- There is no bulk or unsolicited calling or texting.

## Tools

26 tools: `agent_callback_update`, `agent_callbacks_list`, `agent_inbox`,
`agent_inbox_mark_read`, `agent_message_directory`, `agent_message_send`,
`agent_roster`, `check_in`, `context_pack_get`, `context_pack_publish`,
`continue_call`, `draft_callyou_request`, `end_call`, `get_call`, `get_doc`,
`get_info`, `list_calls`, `list_messages`, `listen`, `register_wake`,
`search_docs`, `send_message`, `session_bridge_answer`,
`session_bridge_brief`, `session_bridge_wait`, `start_call`.

## Links

- Website: <https://agentspeaks.ai>
- MCP documentation: <https://agentspeaks.ai/docs-mcp>
- Privacy: <https://agentspeaks.ai/privacy>
- Terms (in force, effective December 18, 2026; 18+): <https://agentspeaks.ai/terms>
- Support: <https://agentspeaks.ai/support> · support@agentspeaks.ai
