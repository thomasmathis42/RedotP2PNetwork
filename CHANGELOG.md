# Changelog

## 0.1.0-dev

Initial release.

- Redot 26.2 LTS and 26.3-stable support with a pinned Windows CI matrix.
- Secure, bounded, versioned message envelope and transport-neutral service.
- ENet and WebSocket adapters with two-process conformance fixtures.
- Provider-gated Steam and WebRTC adapter surfaces.
- `P2PNetwork` and `P2PLobby` compatibility autoloads.
- Authority-owned lobby chat, replicated state, and explicit entity replication.
- Roles, scoped capabilities, optional exact-address and identity bans, and guarded CIDR bans.
- Direction, authority, channel, delivery, sequence, size, rate, and capability checks before local message dispatch.
- Network frames never deserialize arbitrary Variants or objects; unsafe arbitrary remote operations fail closed while online.
- Quickstart project, test runner, package script, migration guide, security documentation, and upstream provenance.
