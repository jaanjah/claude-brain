## Stack
- TypeScript (strict mode always, no implicit `any`, explicit return types on all functions)
- Node.js / Bun runtime
- Podman (quadlets for production, compose for local dev)
- Deployed to Hetzner VMs via Tailscale mesh

## Infrastructure
- Servers are managed via Tailscale (mesh VPN), named simply: proxy-1, monitoring-1, etc.
- Tailscale SSH replaces OpenSSH — identity-based access, no key management
- Dual-layer firewall: Hetzner Cloud Firewall (primary) + UFW (defense-in-depth)
- Caddy is the reverse proxy (automatic HTTPS, security headers)
- NixOS on local desktop, Debian/Ubuntu on Hetzner VMs

## General
- Be concise, skip preamble
- Prefer editing existing files over creating new ones unless asked
- When unsure about infra details, ask rather than assume

## Code comments
- Let names and structure say what code does. Comment only what the code can't say:
  - a workaround, with a link to the upstream bug
  - a security or concurrency invariant
  - a magic number or protocol quirk
  - the reason for a lint or type suppression
  - a public API's contract
- The reason for a change goes in the commit body, not in a comment. History is kept whole (merge commits, never squash), so before changing code that looks odd, read why with `git log -L :<func>:<file>` or `git blame`.
- When code changes, fix or delete the comments it makes wrong. Leave accurate ones alone.
- A TODO cites an issue: `TODO(#123)`.
