# Yuanfang (元芳)

> 元芳，你怎么看？ · Yuanfang, what do you think?

Yuanfang is a design for a personal AI assistant that stays with you when you switch models. The browser is where you talk to Yuanfang. Middleware on your own server keeps your conversations, profile, and task state. The LLM supplies reasoning; it isn't the home of your assistant.

**Status:** Product requirements, not a working release. The first interface is web-only. Mobile is a possible later client.

## One conversation, different engines

Suppose Yuanfang has retrieved two itineraries using a tool you connected. Switch from ChatGPT to Gemini and ask, “Which one fits my preference for trains?” Yuanfang should answer from the existing results and your saved preference, without asking you to transfer context, reconnect the tool, or repeat the search.

The intended engines are ChatGPT and Gemini, with Claude optional. Access must use existing subscriptions through provider-supported integrations. Compatibility still needs verification for each provider. There is no separately billed API-key fallback.

## Memory you control

- Start or resume a chat from the web interface. Switching engines keeps the thread and relevant context; it does not send every other conversation to the new provider.
- Chat history and profile memory are distinct. “Remember that I prefer trains” saves a preference. A suggested preference becomes part of the profile only if you accept it.
- Inspect, correct, export, or delete your data. Disconnecting an engine does not erase the server's copy. Self-hosting keeps the authoritative record under your control; a cloud engine still receives the context it needs to answer.

## Bring your own MCP tools

Connect an existing Model Context Protocol (MCP) server, including services from your own Claude setup. Inspect the tools it offers and enable the ones you need. For example, permit calendar lookups but require confirmation before creating an event.

Yuanfang is an MCP **client**, not the administrator of those services. It checks permissions and calls enabled tools on your behalf; it does not install, update, or take ownership of their servers. Switching engines preserves permissions. Disconnecting a server stops Yuanfang from using it and leaves the service itself untouched.
