# Product security

This product's identity and mesh rules, in `security.yaml`: its Keycloak realm (clients, scopes,
roles) and `calls`, who may call whom inside each environment. Everything not listed is denied.

- **Who changes it:** the Valxel SDLC proposes the calls an approved design adds (at G4), as a pull
  request here. People can edit it too. The product's security owners review every change.
- **What checks it:** `check` runs platform-security's checker at a pinned commit (a release's), so the spec
  can't declare what the platform forbids (long-lived tokens, wildcard redirects, the management
  port 8081).
- **What applies it:** on merge, the Valxel SDLC sets each component's allowed callers in
  OpenChoreo. Each environment gets them with the component's next release.

The rules themselves (mTLS STRICT, deny by default, one namespace per environment) are the
platform's: [platform-security](https://github.com/valxel-platform/platform-security) and the
agentic-sdlc `platform/openchoreo/` definitions.
