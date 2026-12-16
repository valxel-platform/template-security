# Working on this repo

Built from the Valxel template for a product's identity and mesh rules. README.md explains the design; this file is
what to know before changing it.

## Commands

```bash
# no build: the SDLC tool checks security.yaml on every pull request
```

Run them before you call a change done.

## Where a change goes

| To change | Edit |
| --- | --- |
| The Keycloak realm (clients, scopes, roles) | `security.yaml` → `realm` |
| Who may call whom in each environment | `security.yaml` → `calls` (everything not listed is denied) |

## Conventions

- Least privilege: a new call or scope names exactly what it needs.
- A change here is a person's decision at a gate; never widen access to make a test pass.
