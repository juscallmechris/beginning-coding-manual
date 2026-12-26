# Daily publishing contract

GitHub Pages serves the root of main as a static site. The browser reads CURRICULUM.md and the canonical chapter Markdown directly, so publishing requires no separate HTML conversion or duplicate lesson text. The original beginning-coding-manual.md is a preserved snapshot, not an independently updated manuscript.

1. Read CURRICULUM.md, PROGRESS.md, CHANGELOG.md and existing chapters before editing.
2. Complete exactly the next unfinished chapter (one per run), retaining all earlier material.
3. Create chapters/NN-slug.md, where NN is two-digit chapter number and slug is lowercase title with non-alphanumeric runs replaced by hyphens (trim leading/trailing hyphens). Example: chapters/02-how-computers-understand-instructions.md.
4. Use ordinary Markdown: headings, lists, tables, fenced html/css/javascript/text blocks, and exercise headings followed by **Solution:** on its own line or followed by the answer (the website renders revealable solutions). Include runnable examples, expected output, accessible examples, common mistakes, cross-references and references.
5. Add assets/quiz-NN.json with an array of objects {"q":"question","a":["choice A","choice B"],"correct":0,"why":"explanation"}. correct is the zero-based answer index. Add meaningful exercises, optional example HTML files, and preserve the initial quiz.
6. Only once chapter and quiz are ready, change the matching checklist line from - [ ] to - [x] in CURRICULUM.md. Update PROGRESS.md, README.md if necessary and CHANGELOG.md. Add a chapter-linked glossary as needed.
7. Commit all changes to main (or open a PR if branch protection requires it). Verify the commit and files. If Pages is enabled, check the public site after deployment; distinguish commit success from live deployment. Do not claim a site is live without evidence.
8. If write or deployment fails, report it and deliver the installment here; do not silently skip or duplicate a chapter.
9. To enable hosting: GitHub repository Settings → Pages → Build and deployment → Deploy from a branch → main → / (root) → Save. .nojekyll allows raw Markdown files to be served.
10. Local preview: from repo root, run python3 -m http.server 8000 and open http://localhost:8000. Browser-only progress/theme data is stored in localStorage; not synced between devices. Playground scripts run in a restricted sandbox and network access is intentionally blocked.
