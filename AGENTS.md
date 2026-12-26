# Kings & Coffee live site (kingsandcoffee.com)

Shared rules: read ~/AI-RULES.md first.

Single-page scroll story served by GitHub Pages from `main` (`index.html`, `assets/`, `CNAME`).
No build step. Motion runs only under `prefers-reduced-motion: no-preference`.
Brand rules: `~/Developer/kingsandcoffee-scan-tool/AGENTS.md`. Never ship `graphify-out/` or secrets.

## Verify
- `python3 ~/Developer/project-toolkit/tools/ui_check.py .`
- `node ~/Developer/project-toolkit/tools/secret_scan.mjs .`
