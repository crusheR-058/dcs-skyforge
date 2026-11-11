# DCS Server (SkyForge) — agent notes

On-demand DCS World dedicated server on Windows EC2, started from Discord (`/dcs start`)
and stopped when the last player leaves. **This repo is public.**

- Every account ID, IP, instance ID, volume ID, domain, guild ID and password in the repo
  must stay a documentation placeholder (see the table at the top of README.md). Never
  commit a real value, even in docs or tests.
- Layout: `infra/` (Terraform), `bot/` (Discord Lambda: `handler.py`, `build.ps1`),
  `server/` (PowerShell run on the Windows host), `web/` (portal), `docs/`.
- `server/*.ps1` runs on Windows PowerShell 5.1 on the server; keep it compatible.
- `terraform.tfvars` is private; only `terraform.tfvars.example` is committed.
