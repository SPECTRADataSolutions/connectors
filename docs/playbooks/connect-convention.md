# Connect Convention — the modern way to connect a connector

Every connector in this repo gets the same connect experience. You define it
once here; every connector inherits it. This is the "part of the connector"
that makes connecting feel modern instead of a scavenger hunt for API keys.

## The one command

```
trident connect <connector>
```

That's it. One command, guided, secure, validated. Same shape for Hue, Linear,
GitHub, ServiceNow — whatever the connector is.

## What the connect flow does

1. **Reads the connector's `connect.yaml`** — declares what the connector needs:
   which values are config (safe to store plainly), which are secrets, how each
   is obtained, and how to validate the connection once filled in.
2. **Resolves non-secret config first** — e.g. auto-discover the Hue bridge IP
   via mDNS, or prompt for a workspace name.
3. **Prompts for secrets via hidden input** — `getpass`, never echoed, never
   accepted as a CLI argument, never typed into chat.
4. **Stores the secret in the configured backend** — default `~/.hermes/.env`.
   Never in the repo, never in `config.yaml`, never committed to Git.
5. **Validates live** — runs the connector's validation probe (e.g. ping the
   bridge, list one light) and only prints "connected ✓" if it passes.
6. **Prints a read-back summary** — which backend, which keys, what passed.

## Backend is a config choice, not a code change

The connect flow is backend-agnostic. The default backend is `~/.hermes/.env`
(zero setup, single user). To move a whole team onto a managed secret store,
you change one line in `config.yaml`:

```yaml
secrets:
  backend: bitwarden     # or onepassword — the connect flow doesn't change
```

Supported backends today: `env` (default), `bitwarden`, `onepassword`.
All three are already wired in Hermes (`hermes secrets bitwarden`,
`hermes secrets onepassword`).

## The contract every connector must honour

- The connector's `connect.yaml` declares requirements; it never carries values.
- Secret values live only in the backend. The manifest and connect spec hold
  names and instructions, never the secret itself.
- Validation is mandatory. A connector is "connected" only after its probe
  passes — not merely because a key was entered.
- Secrets never enter: chat, argv, committed files, logs, or the manifest.

## Why this matters

Without a convention, every connector reinvents its own onboarding and some
people paste API keys into chat or commit them. With it, connecting is one
command, secrets stay out of the repo, and the experience is identical no
matter which god or which platform is doing the connecting.