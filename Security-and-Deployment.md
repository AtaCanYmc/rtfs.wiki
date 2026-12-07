# Security & Deployment

## Security Controls

- **SSRF & DNS Pinning**: `HttpClient` blocks non-HTTP(S) schemes, private/loopback/link-local/reserved IPs, and pins DNS resolution (`PinnedAsyncNetworkBackend`) to prevent TOCTOU DNS rebinding.
- **XXE-Hardened FDX**: `FdxParser` uses DTD/entity-disabled `expat` with XML 1.0 control-character sanitization.
- **MCP Sandboxing**: `allowed_roots` / `RTFS_MCP_ALLOWED_ROOTS` restricts local file access in multi-tenant deployments.
- **HTTP API Auth**: `rtfs serve` supports `RTFS_API_KEYS` (constant-time `hmac.compare_digest`) and sliding-window rate limiting (`RTFS_RATE_LIMIT`).

## Release & Distribution Channels

| Channel | Identifier | Automation |
| :--- | :--- | :--- |
| PyPI | `pyrtfs` | OIDC Trusted Publishing + PEP 740 build attestations |
| Official MCP Registry | `io.github.atacanymc/rtfs` | `server.json` synced via Release Please + OIDC publish |
| Homebrew Tap | `AtaCanYmc/tap/rtfs` | Automated formula bump on tagged releases |
| Docker | `docker compose up -d` | FastAPI HTTP service + Redis cache |
