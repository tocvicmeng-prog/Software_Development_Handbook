# Software Development Handbook

*A methodology for building solid software — from first principles to ship — at any project size, by humans and AI agents together.*

**Author & copyright:** © 2026 **Tocvic Meng**. Released under the **[MIT License](LICENSE)** — you are free to use, adapt, and share it; attribution is appreciated.

---

## Who this is for, and why

This handbook is written for **fresh coders who want to build a relatively complex project** — the moment when ad-hoc habits stop scaling and *method* starts to matter. That is exactly the right time to read it.

It distills **hard-won experience from real, completed projects** into a reusable development process — the principles, the build loop, the quality gates, and the discipline that keep a growing codebase correct, economical, and trustworthy. The goal is simple: let you **learn from lessons already paid for**, instead of rediscovering each one the expensive way.

It is **methodology-centric** (process and principles, not any one language or framework), it **scales** from a weekend script to a governed, safety-critical build, and it is written to pass its own **takeover test** — a newcomer should be able to pick up a project, and this method, from the documents alone.

## Read it

| Format | File |
|---|---|
| Markdown (source of truth) | [`Software_Development_Handbook.md`](Software_Development_Handbook.md) |
| PDF (print / offline) | [`Software_Development_Handbook.pdf`](Software_Development_Handbook.pdf) |
| HTML (self-contained, clickable contents) | [`Software_Development_Handbook.html`](Software_Development_Handbook.html) |

**New here?** Start with **Part 0 — Orientation**; it ends with *"Your first work-node, end to end"* — a single worked pass through the whole method before any theory.

## What's in the repo

| Path | Purpose |
|---|---|
| `Software_Development_Handbook.md` / `.pdf` / `.html` | the Handbook — 30 chapters across 9 parts |
| `templates/` | copy-paste artifacts to start a project: Constitution, ADR, node spec, gate log, node handoff, milestone handover, cross-document audit, dashboard |
| `CHANGELOG.md` | the living-document version history (SemVer) |
| `_working/` | provenance + the stylesheets used to render the PDF/HTML |

## How to use it

1. **Set the rigor dial** (Handbook §0.3) for your project's size and failure cost — *Solo / Small / Large-Critical*. Every chapter tells you what to turn on at each weight, so the method never becomes ceremony.
2. **Copy the templates** you need from `templates/`.
3. **Run the per-node loop** (Part III): *build → gates → independent audit → record → commit → next.*

## A living document

This handbook is meant to grow. It is versioned with SemVer (see [`CHANGELOG.md`](CHANGELOG.md)); after each project, a short retrospective adds what was learned. Suggestions, corrections, and improvements are welcome.

---

> © 2026 **Tocvic Meng** · MIT License · written so the next person — maybe you — can build something complex and hand it on.
