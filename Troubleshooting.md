# Troubleshooting

- No events: inspect connection lifecycle, room identity, transport availability and explicit provider authorization.
- Kick browser fails: check public descriptor age, access and validation; do not substitute a secret token into a public bundle.
- YouTube quotas or auth errors: the official browser path stops; verify the restricted key, selected live video and polling constraints.
- Emotes missing: examine catalog precedence, provider-specific entitlement state and asset fallback.
- Reproducibility: pin the package revision. The README's development commands are pnpm typecheck and pnpm test; live-provider behavior must be checked separately.

When reporting a problem, include version, platform, OBS/browser version if relevant, the feature used, and reproducible steps. Redact account identifiers, tokens, private file paths and signed URLs from logs.

[Report an issue](https://github.com/myrqyry/chatbus/issues)

---

Documented against [public source 4069eea](https://github.com/myrqyry/chatbus/tree/4069eea9c7a4fb85bc6efafb8a2df323cfef68a0) (checked 2026-12-12). For current build requirements, consult the [repository README](https://github.com/myrqyry/chatbus/blob/main/README.md).
