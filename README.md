# Custom CMS — Go

Go content services and APIs: templ, HTMX, sqlc, pgx, and one static binary.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Format](https://img.shields.io/badge/format-SKILL.md-blue)
![Language](https://img.shields.io/badge/language-English%20%2F%20فارسی-blue)
![Updated](https://img.shields.io/badge/updated-December%202026-purple)
![Pack](https://img.shields.io/badge/pack-product--cms--skills-orange)

> **در یک نگاه:** CMS اختصاصی گو: templ، HTMX، sqlc، pgx و API با کارایی بالا.

## Why this exists

Go is excellent for the content runtime and poor for “I need an admin panel by Friday”. There is no WordPress, Craft, or Payload equivalent in Go: no mature editor, media library, revisions UI, or plugin ecosystem. You will build the admin, and the admin is usually 60–70% of the project.

## When to use it

- A content API or headless backend in Go with a separate frontend (Next.js, Astro, mobile).
- An internal admin/tool where Go is the house language and the screens are bounded.
- A high-throughput content service, webhook receiver, or multi-tenant API.
- A single-binary, low-memory deployment on a VPS or in Docker.
- Auditing an existing Go CMS/API for auth, SQL safety, uploads, or tenancy.
- Productizing a vertical content service for agencies or technical buyers.

## What it covers

- Non-negotiables
- Stack and version baseline
- Architecture and folder structure
- Content modeling
- Auth and authorization
- Security checklist
- Performance
- Persian / RTL and i18n
- Deployment and operations
- Admin panel / editor UX
- Build vs buy
- Marketplace / productization notes
- Common pitfalls

## How an agent uses it

This is an operating procedure, not a checklist dump. Given a real project, the agent will:

1. Ask the intake questions it cannot infer from the repository.
2. Propose architecture and a file tree before writing files.
3. Build in slices, with lint and tests after each slice.
4. Finish against the definition of done below and report what is still open.

## Definition of done

- [ ] Content model documented: tables, fields, relations, validation, lifecycle, owners.
- [ ] Roles/permissions mapped to real people; two-tenant tests pass for read, update, delete.
- [ ] Every mutation authorizes, validates, and rejects unknown fields; mass-assignment tests pass.
- [ ] Admin on a separate host, 2FA enforced, login/reset rate-limited, no signup.
- [ ] Sessions: `__Host-`, HttpOnly/Secure/SameSite, hash at rest, rotation, revocation.
- [ ] CSRF/Origin checks on forms and HTMX; JSON API uses a token/header.
- [ ] Uploads: body cap, MIME sniff, re-encode, private bucket, presign conditions, finalize check.
- [ ] Rich text sanitized or structured; CSP and XSS tests pass.
- [ ] Tenant scoping proven by tests; RLS or repository guard; cache/object keys prefixed.
- [ ] Indexes and keyset pagination on every list; no N+1 on top pages.
- [ ] Migrations run as a job; backup/restore and rollback tested.
- [ ] Health/readiness endpoints and server timeouts verified under load.
- [ ] Persian/RTL verified with real content; Shamsi dates and numbers correct.
- [ ] Admin UX: revisions, preview, schedule, media alt text, publish checklist.
- [ ] `go test -race`, `go vet`, `staticcheck`, `govulncheck`, and a clean build pass in CI.
- [ ] Docs and packaging: install, env, admin/editor guide, upgrade, backup, demo, license.

## Install

```bash
# Shared agent skills directory
git clone https://github.com/navidamirnejat-design/custom-cms-go.git ~/.agents/skills/custom-cms-go

# Claude Code
git clone https://github.com/navidamirnejat-design/custom-cms-go.git ~/.claude/skills/custom-cms-go
```

Start a new session so the skill is discovered. To update later:

```bash
git -C ~/.agents/skills/custom-cms-go pull
```

## Use it

Ask naturally — the skill description contains Persian and English triggers:

- یک API محتوایی با Go و sqlc بساز
- پنل ادمین Go با templ و HTMX پیاده کن
- امنیت و SQL این سرویس Go را بررسی کن

Or name it explicitly: *"Use the `custom-cms-go` skill on this project."*

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | The skill itself — this is what the agent loads |
| `CHANGELOG.md` | Version history and behavior changes |
| `LICENSE` | MIT |

## Related skills

- [`custom-cms-rust`](https://github.com/navidamirnejat-design/custom-cms-rust) — Custom CMS — Rust
- [`custom-cms-php-laravel`](https://github.com/navidamirnejat-design/custom-cms-php-laravel) — Custom CMS — PHP / Laravel

Part of the [`product-cms-skills`](https://github.com/navidamirnejat-design/product-cms-skills) pack.

## License

MIT © 2026 [Navid Amirnejat](https://github.com/navidamirnejat-design)
