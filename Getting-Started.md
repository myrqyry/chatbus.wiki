# Getting started

1. Choose the entry point for the intended environment. The browser entry point is for public, read-only chat; Node-hosted connectors support additional provider paths.
2. For a browser integration, pin a source revision or use a matching browser build; avoid relying on an unspecified rolling artifact for a reproducible app.
3. Use createBrowserChatSource to connect an intended public Twitch/Kick room, attach event/state/error callbacks and load its emote catalog. See the minimal example in the public README.
4. Close the connection when the consumer is finished. Verify received messages and connection state separately from your renderer.

Continue to the [feature guide](https://github.com/myrqyry/chatbus/wiki/Feature-Guide), or check [troubleshooting](https://github.com/myrqyry/chatbus/wiki/Troubleshooting).

---

Documented against [public source 4069eea](https://github.com/myrqyry/chatbus/tree/4069eea9c7a4fb85bc6efafb8a2df323cfef68a0) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/chatbus/blob/main/README.md).
