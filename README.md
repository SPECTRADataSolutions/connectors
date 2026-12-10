# Connectors

Alana's connectors to external systems. Each connector is a subdirectory with its own documentation, config example, and version.

## Structure

```
connectors/
├── hue/           # Philips Hue lights
├── linear/         # Linear project management
├── figma/         # Figma design
├── gbrain-local/   # Local brain/memory
├── github/         # GitHub (planned)
├── unifi/          # UniFi network (planned)
├── cloudflare/    # Cloudflare (planned)
├── tailscale/      # Tailscale (planned)
└── subscriptions/   # Subscriptions (planned)
```

## Rules

- **No secrets in this repo.** API keys, tokens, passwords live in environment variables.
- **Each connector documents:** what it does, access level, config needed.
- **Read-only by default.** Write access added only when needed and approved.

## Status

**Working:** Hue, Linear, Figma, gbrain-local  
**Planned:** GitHub, UniFi, Cloudflare, Tailscale, Subscriptions