# Feature guide

### Direct browser connections
Twitch anonymous IRC and Kick public Pusher have delivered real messages from the Pages origin. Kick's public descriptor has freshness and validation limits; other origins need appropriate descriptor access or a trusted caller-provided loader. The static site is not a chat relay. Official YouTube browser polling needs a caller-owned, website- and API-restricted Data API key. Credentialed live browser delivery has not yet been verified against a real key.

### Manage several channels
Use createChatBus for explicit connection IDs and aggregate state. Supply platform-specific options rather than broadening authorization. Duplicate IDs are rejected. Close the bus to cancel pending setup and close active connections; it can be reused. Connectors retain their own reconnect policies.

### Display emotes and social events
Resolve native/third-party emote catalogs, retain message fragments and identity metadata, and follow the documented precedence and fallback rules. Optional live 7TV updates and name-paint metadata depend on the selected provider capabilities. Consumers decide how messages, badges and social events are rendered.

### Select additional transports deliberately
Public YouTube InnerTube and TikTok LIVE require Node-hosted paths. Optional authenticated Twitch and third-party event adapters require their own documented authorization. The managed local companion is an opt-in development path; a bundled native OBS installer is not established. Do not expose local credentials in client builds or treat replay fixtures as live-provider proof.

## Detailed references

- [README](https://github.com/myrqyry/chatbus/blob/4069eea9c7a4fb85bc6efafb8a2df323cfef68a0/README.md)
- [emote precedence and assets](https://github.com/myrqyry/chatbus/blob/4069eea9c7a4fb85bc6efafb8a2df323cfef68a0/docs/emote-precedence-and-assets.md)
- [local kick relay](https://github.com/myrqyry/chatbus/blob/4069eea9c7a4fb85bc6efafb8a2df323cfef68a0/docs/local-kick-relay.md)
- [youtube live chat](https://github.com/myrqyry/chatbus/blob/4069eea9c7a4fb85bc6efafb8a2df323cfef68a0/docs/youtube-live-chat.md)
- [twitch anonymous irc](https://github.com/myrqyry/chatbus/blob/4069eea9c7a4fb85bc6efafb8a2df323cfef68a0/docs/twitch-anonymous-irc.md)
- [twitch capabilities and replay](https://github.com/myrqyry/chatbus/blob/4069eea9c7a4fb85bc6efafb8a2df323cfef68a0/docs/twitch-capabilities-and-replay.md)
- [seventv name paints](https://github.com/myrqyry/chatbus/blob/4069eea9c7a4fb85bc6efafb8a2df323cfef68a0/docs/seventv-name-paints.md)
- [managed companion](https://github.com/myrqyry/chatbus/blob/4069eea9c7a4fb85bc6efafb8a2df323cfef68a0/docs/managed-companion.md)

---

Documented against [public source 4069eea](https://github.com/myrqyry/chatbus/tree/4069eea9c7a4fb85bc6efafb8a2df323cfef68a0) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/chatbus/blob/main/README.md).
