# Watch Me AI the UI — Laracasts

## Episode 1 — The First Try

- **You don't need a perfect plan upfront** — a rough verbal prompt is enough to start; the AI will ask clarifying questions and fill in the gaps.
- **AI is a planning partner** — it will surface blind spots you wouldn't have thought of on your own.
- **AI agents are increasingly autonomous** — sub-agents for codebase exploration spun up automatically, without being asked.
- **Expect ~80% on the first pass** — structure and logic land well; polish comes through iteration.
- **Always design empty/zero states** — what the UI looks like with no data is often forgotten but always important.

---

## Episode 2 — Tests Are Your Safety Net

- **New UI flows must be tested** — dialogs, invitations, and multi-step flows are easy to break and need browser-specific tests to catch regressions.
- **Use the PEST `@` shorthand** — `@selector` expands to a full `data-test` attribute, cleaner and less error-prone than writing it out manually.
- **Always use data attribute selectors** — selecting by button label is brittle; if two buttons share a label, the test breaks and AI wastes time in a loop.
- **Tag tests for filtering** — use PEST groups to label related tests so you can run only what's relevant (e.g. `--group=team-dashboard`).
- **Capture AI lessons into a skill file** — after a feature, have AI extract what it learned (e.g. selector rules) into a reusable skill so it doesn't repeat mistakes next time.