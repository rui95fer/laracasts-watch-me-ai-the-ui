# Watch Me AI the UI — Laracasts

## Episode 1 — The First Try

- **You don't need a perfect plan upfront** — a rough verbal prompt is enough to start; the AI will ask clarifying questions and fill in the gaps.
  > *e.g. "We have an existing team dashboard that needs a design refresh. Here are the mockups. Analyse them, ask me questions, and prepare a migration plan."*

- **AI is a planning partner** — it will surface blind spots you wouldn't have thought of on your own.
  > *e.g. The AI asked: "Can the manager select multiple series at once in the assignment wizard?" — a detail the developer hadn't considered yet.*

- **AI agents are increasingly autonomous** — sub-agents for codebase exploration spun up automatically, without being asked.
  > *e.g. Without being told, the AI fired up 3 agents to explore the codebase before writing its implementation plan.*

- **Expect ~80% on the first pass** — structure and logic land well; polish comes through iteration.
  > *e.g. The dashboard structure, modals, and assignment flow all worked after the first build — but grid widths, old assets, and visual details still needed fixing.*

- **Always design empty/zero states** — what the UI looks like with no data is often forgotten but always important.
  > *e.g. What should the dashboard show when a team has no experience points yet, or no activity at all? Design that screen explicitly.*

---

## Episode 2 — Tests Are Your Safety Net

- **New UI flows must be tested** — dialogs, invitations, and multi-step flows are easy to break and need browser-specific tests to catch regressions.
  > *e.g. The invite flow and assignment wizard both had no tests after the first build, which is exactly why the cliffhanger bug from Episode 1 went undetected.*

- **Use the PEST `@` shorthand** — `@selector` expands to a full `data-test` attribute, cleaner and less error-prone than writing it out manually.
  ```php
  // ❌ Verbose
  $browser->click('[data-test="entire-team-checkbox"]');

  // ✅ Shorthand
  $browser->click('@entire-team-checkbox');
  ```

- **Always use data attribute selectors** — selecting by button label is brittle; if two buttons share a label, the test breaks and AI wastes time in a loop.
  ```php
  // ❌ Brittle — breaks if another "Save" button exists on the page
  $browser->press('Save');

  // ✅ Reliable
  $browser->click('@save-assignment-button');
  ```

- **Tag tests for filtering** — use PEST groups to label related tests so you can run only what's relevant.
  ```php
  pest()->group('team-dashboard');

  // Run only tagged tests:
  // php artisan test --group=team-dashboard --parallel
  ```

- **Capture AI lessons into a skill file** — after a feature, have AI extract what it learned into a reusable skill so it doesn't repeat the same mistakes next time.
  > *e.g. "Scan our conversation and extract any lessons you learned into a PEST browser testing skill." The AI then documented selector rules, keyboard input handling, and more — ready for the next session.*

---

## Episode 3 — The Screenshot Approach

- **Seed realistic demo data before reviewing design** — without real data, you can't properly evaluate the UI. Create a seeder and a demo login shortcut to make iteration faster.
  > *e.g. A `/team/demo` endpoint that auto-authenticates and redirects to the dashboard — no manual login needed during development.*

- **Give AI a definition of done** — always tell the AI what "finished" looks like, otherwise it will stop too early.
  > *e.g. "Your goal is to reach near pixel-perfect precision. You are not done until the implementation matches the screenshot."*

- **Let AI validate visually with Chrome** — if AI can't see its own output, it can't judge how close it is. Tell it to open the browser and compare.
  > *e.g. "Open up Google Chrome to validate your changes and confirm they match the screenshot provided."*
  ```bash
  # Start Claude Code with Chrome support
  claude --chrome
  ```

- **The zoom-in technique** — when the overall design is close but details are off, zoom into one component at a time, screenshot it, and ask AI to extract and apply its exact styles.
  > *e.g. "Analyse this screenshot of the member card. Identify borders, font size, color, background, margin, and padding — then apply them to the current implementation."*

- **Design with AI is a 3-step process** — don't expect a one-shot result; it's always a loop.
  > 1. Start the conversion from the full design screenshot.
  > 2. Introduce Chrome so AI can validate its own work visually.
  > 3. Zoom in section by section and iterate until each component matches.