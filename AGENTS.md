# Nix Spine

This repository installs Nix's agent server, one per person on their own VPS. To install, update or remove a server, follow [README.md](README.md).

- It is public. Never commit secrets, customer or personal data, host names, IP addresses, chat IDs or email addresses. Give security findings and infrastructure detail to the founder directly; keep them out of `its-nix/brain` too.
- Merged changes reach every server at its next update. Every change goes through a pull request with a green `verify` check. It does not need the founder's review.
- Prefer a native feature of T3 Code, GitHub or the harness over custom code.
- `AGENTS.md` is the only instruction file. Do not add a `CLAUDE.md`: it would hide this one from Claude Code.

## Verify

```bash
bash -n install/install.sh
```

`verify` also runs the installer twice on a clean Ubuntu machine and checks that T3 Code and every agent tool start.
