# Project Operating Instructions (`AGENTS.md`)
> **Scope:** Repo-specific facts only (inherits universal workflow from global `AGENTS.md` — never duplicate it here).

## 1. Run & Recover (Quickstart for Humans & Low-Quota Models)
* **Build Plugin Bundle (`main.js`):** `npm run build` *(runs `tsc -noEmit -skipLibCheck && node esbuild.config.mjs production`)*
* **Watch / Dev Mode:** `npm run dev`
* **Lint (`eslint` + Obsidian rules):** `npm run lint`
* **If Broken:** Run `npm run build`, `npm run lint`, and `python scripts/validate-repo.py`; check Section 5 traps and `docs/DECISIONS_AND_TRAPS.md` before changing code.

## 2. Repository Identity & Stack
* **Project Name:** Plugin Manager Sidebar (`plugin-manager-sidebar`)
* **Verification Mode:** `[GitHub-First (Remote Configured)]` — `https://github.com/Mostakim2005/plugin-manager-sidebar`, authoritative runners `.github/workflows/ci.yml` and `.github/workflows/lint.yml`
* **Runtime / Language:** Node.js 18+, TypeScript 5.8 (`strict`, `noUncheckedIndexedAccess`)
* **Framework / Host:** Obsidian Plugin API (`minAppVersion: 1.1.0`, desktop and mobile `isDesktopOnly: false`), bundled to CommonJS `main.js` via `esbuild`
* **Target OS / Build Output:** Cross-platform Obsidian plugin (`main.js`, `manifest.json`, `styles.css`)
* **Shared Libraries & Local Ports:** None (in-process Obsidian plugin)
* **Integrates With:** Obsidian `app.plugins`, `app.internalPlugins`, `app.setting`, and `app.commands`

## 3. Verification & Build Commands
* **Format & Lint:** `npm run lint`
* **Static Type Check & Build:** `npm run build` (`tsc -noEmit -skipLibCheck && node esbuild.config.mjs production`)
* **Structure & Hygiene:** `python scripts/validate-repo.py`

## 4. Repository Layout
* `src/main.ts` — Lifecycle, host adapters, plugin actions, view refresh, group editor
* `src/views/` — `plugin-manager-view.ts` (`PluginManagerView`) and pure `plugin-filter.ts`
* `src/services/` — `host-bridge.ts` (`HostBridge`) and `update-service.ts` (`UpdateService`)
* `src/modals/` — `group-modal.ts`, `manifest-edit-modal.ts`, `confirm-modal.ts`, `app-update-modal.ts`
* `src/utils/` — `settings.ts` (v7 migration), `workspace.ts` (`SidebarController`), `format.ts`, `obsidian-internals.ts`
* `src/settings-tab.ts`, `src/types.ts` — Settings tab and inventory contracts
* `scripts/` — `validate-repo.py` and `report-ci-failure.py` (shared Agents Framework CI helpers)
* `docs/` — `PRODUCT.md` (Intent), `DECISIONS_AND_TRAPS.md` (Choices & Traps), `ARCHITECTURE.md` (Execution), `VISUAL_LOG.md`

## 5. Critical Trap Warnings (1-Line Pointers)
*(Full rationale and `file :: symbol` anchors live in `docs/DECISIONS_AND_TRAPS.md`.)*
* **Self-Disable Guard:** Never disable or uninstall the plugin itself; keep locked toggle and mutation guards intact.
* **Exclusive Mutation Lock:** Run bulk plugin mutations through `exclusive()` to prevent interleaved state corruption.
* **Non-Destructive Manifest Overrides:** Never overwrite official/core `manifest.json`; write overrides to the overrides table.
* **Serialized Settings Writes & Prototype Safety:** Serialize `saveData` via `saveChain` and block `__proto__` / `constructor` override keys.
* **Optional Host Internals:** Guard private `app.plugins` / `app.internalPlugins` APIs defensively.
