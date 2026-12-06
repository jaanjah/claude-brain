# Security Rules

- Never store secrets in code or commit .env files — use SOPS + age or Podman secrets
- Always use environment variables or encrypted secret files for credentials
- When opening or changing a port on a Hetzner VM, confirm both the Hetzner Cloud Firewall and the UFW rule
- Flag any hardcoded credentials immediately
- SSH is Tailscale-only — never suggest exposing port 22 publicly
- Use least-privilege API tokens (scoped, not master keys)
- New keys use post-quantum hybrids where every consumer supports them. For SOPS, use `age-keygen -pq` recipients (`age1pq1…`); every place the file is decrypted needs SOPS ≥ 3.12. For SSH and TLS, use ML-KEM key exchange. Don't create new X25519 age recipients or Ed25519 keys without asking
- Validate and sanitize all external input (Zod at API boundaries)
- Prefer read-only DB connections where writes aren't needed
- Containers must run rootless with `NoNewPrivileges=true` and `DropCapability=ALL`
- Use `ignore-scripts=true` in `.npmrc` to block supply-chain install scripts
- Credentials for MCP servers and CLI tools never go literally into `~/.claude.json` or any config file; feed them from environment variables backed by the keyring (KWallet)
- Prefer a CLI (`gh`, `hcloud`, `fj`) over an MCP server; add an MCP server only when no CLI covers the job
- Vet skills and plugins before installing: official marketplace first, scan anything else with SkillSpector, and pin with a lockfile (`npx skills --frozen-lockfile`)
- No subscription-relay tools or forks of the leaked Claude Code source; a Claude subscription is only used through official clients, anything else uses an API key
- The never-rules (secrets, commits on main, force pushes, sandbox) are enforced by managed settings from nixos-config `modules/claude-code`; when one blocks a command, fix the cause instead of working around it
