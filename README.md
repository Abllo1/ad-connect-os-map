# Ad-Connect OS — Owner Flow Map

**Shareable link:** https://abllo1.github.io/ad-connect-os-map/  
**Review instrument:** https://abllo1.github.io/ad-connect-os-map/execution-reality-check.html ([local file](./execution-reality-check.html))  
**Local copy:** [`os-flow-map.html`](./os-flow-map.html) — one self-contained file (about 174 KB). Double-click it; it works offline with no server or build step.

This is the plain-English map of the whole OS, built for the owner rather than for engineers. It complements the deeper technical companion, [`ad-connect-os.html`](../os-graph/ad-connect-os.html) (linked from the top-right button).

## What it is for

- **Understand any system without reading code.** Each of the 14 sections shows the flow in everyday language, step by step, with arrows and a short “why it matters” for each step.
- **See what you are developing or refining.** Star (☆) any section; **Your focus** shows the sections you marked and their *impact radius* — everything they touch. Stars are saved in your browser.
- **See what is open.** Each section lists matching open items from `docs/DEBT.md` and `docs/DEFERRED-WORK.md`, plus the related recent reports.
- **Go deeper only when you want to.** The **Technical detail** switch reveals real file paths, domains and live counts; **Guided tours** walk through four real journeys; **Technical atlas ↗** opens the full engineer-facing graph.

## The 14 sections

| Group | Sections |
|---|---|
| Where you and the assistant meet | Chat system · Voice system · Workspaces & navigation |
| How the OS understands and decides | Approvals & Human Attention · Assistant capability system |
| How the work gets done | Workflow engine · Ingestion & knowledge · JCode execution & warehouse · Ad-Connect execution flow · Video Studio & media |
| What everything stands on | External services & connections · Domain services & data · Security, auth & governance · Backups, retention & self-care |

## Reading the status dots

- **Green — Recently refined:** a related report was delivered within 21 days (the date is shown on the badge).
- **Amber — Open gaps:** some unresolved register items match this section.
- **Red — Needs attention:** six or more unresolved debt items match this section.
- **Grey — Stable:** no recent report and no matched open debt.

These are derived summaries, not certifications. Some register entries carry legacy labels even after delivery; the map says so and every gap shows its ID so you can check the source register.

## Refresh after development

The map is generated from the live repository, so re-run these after a work pass:

```bash
# Optional but recommended: refresh the underlying live extraction first.
npx tsx scripts/os-graph/extract-capabilities.ts
node scripts/os-graph/extract.mjs
node scripts/os-graph/render.mjs

# Build and verify the owner flow map.
node scripts/os-flow-map/build.mjs
node scripts/os-flow-map/verify.mjs

# Publish the updated copy to the shareable GitHub Pages link (needs GITHUB_PERSONAL_ACCESS_TOKEN).
node scripts/os-flow-map/publish-github-pages.mjs
```

Outputs:

- `docs/architecture/os-flow-map.html` — the deliverable.
- `docs/architecture/os-flow-map.json` — the full generated data (sections, steps, connections, open items, reports, provenance).

## Where the content comes from

| What you see | Source |
|---|---|
| Plain-English sections, steps & connections | `scripts/os-flow-map/sections.mjs` (curated, grounded in code and reports) |
| Live counts & technical detail tags | `docs/architecture/os-graph/os-graph.json` (3122 source files, 588 contracts, 99 groups, 430 operations, 803 endpoints, 185 models) |
| Recently refined & related reports | `docs/reports/` and git history |
| Open gaps & deferrals | `docs/DEBT.md` and `docs/DEFERRED-WORK.md`, filtered to unresolved entries |
| Your starred focus | `localStorage` in your browser only; never written to the repository |

## Honest limits

- Plain-English flow wording is curated, not auto-generated from comments; the technical evidence tags and live counts are extracted.
- Open-gap matching uses section keywords against the registers and can include legacy labels that were later resolved. Confirm against the register ID before acting.
- Flows describe the implemented and intended path; they are not captured runtime traces.
- Stars and notes are browser-local. There is no backend task tracker in this map.
