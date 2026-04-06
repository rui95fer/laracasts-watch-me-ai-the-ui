# Watch Me AI the UI — Laracasts

## Episode 1 — The First Try

- **You don't need a perfect plan upfront** — a rough verbal prompt is enough to start; the AI will ask clarifying questions and fill in the gaps.
  > *e.g. "We have an existing team dashboard that needs a design refresh. Here are the mockups. Analyze them, ask me questions, and prepare a migration plan."*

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

- **New UI flows must be tested** — dialogs, invitations, and multistep flows are easy to break and need browser-specific tests to catch regressions.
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
  > *e.g. "Analyze this screenshot of the member card. Identify borders, font size, color, background, margin, and padding — then apply them to the current implementation."*

- **Design with AI is a 3-step process** — don't expect a one-shot result; it's always a loop.
  > 1. Start the conversion from the full design screenshot.
  > 2. Introduce Chrome so AI can validate its own work visually.
  > 3. Zoom in section by section and iterate until each component matches.

---

## Episode 4 — The Figma Link Approach

- **Image-based design has a ceiling** — AI can only estimate values from a screenshot. It can guess spacing and font sizes, but it doesn't *know* them.
  > *e.g. A gap that looks like 12px in an image might actually be 18px — AI will get it wrong every time without the real data.*

- **Figma MCP server unlocks exact design data** — image-based AI can only guess values; Figma gives Claude the real font sizes, weights, colors, spacing, and CSS variables. Requires a paid Figma plan.
  ```bash
  # Add the Figma MCP server to Claude Code
  claude mcp add figma

  # Install the implement-design skill
  npx skills add implement-design
  ```

- **Copy a link to the specific Figma node** — instead of describing what to fix, right-click a component in Figma → "Copy link to selection" and pass that URL directly to Claude. It becomes the source of truth.
  > *e.g. "Update the new assignment dialogue to closely match this Figma link. Consider the Figma link to be the source of truth."*

- **A skill and an MCP server are not the same thing** — the MCP server gives Claude access to the Figma data; the skill provides guidelines for how to use that data correctly. You need both.
  > *e.g. Without the MCP server, Claude can't fetch Figma data at all. Without the skill, it has the data but no guidelines on how to translate it into your codebase correctly.*

- **Even with Figma access, iteration is still required** — the Figma approach is significantly more accurate than image-based, but AI will still make mistakes. Always load the result in the browser and compare against the original design.
  > *e.g. After updating the assignment dialogue from the Figma link, the series title and line height were fixed — but alignment issues remained and needed another pass.*

---

## Episode 5 — How to Organize Upgrades

- **You don't need to fully understand a new release to adopt it** — paste the documentation into Claude, ask it to review and make a plan, and it will identify the most relevant features for your codebase.
  > *e.g. "Inertia v3 beta was just released. Review this documentation and make a plan for how we can best leverage its new features in the team dashboard."*

- **Let AI teach you during the upgrade** — as it builds the plan, it explains what each new feature does and why it applies. Don't skip over that — it's free learning.
  > *e.g. Claude explained `once` props, the `reloading` slot, and optimistic updates in context — making the concepts easier to grasp than reading the docs alone.*

- **Use `once` props for data that doesn't change between page loads** — avoid re-fetching static data on every partial reload.
  ```php
  // ✅ Data fetched once and reused across subsequent visits
  Inertia::once('recentlyReleased', fn () => $this->getRecentlyReleased());
  ```

- **Optimistic updates make the UI feel instant** — update the UI immediately, then sync with the server in the background. Roll back automatically if the request fails.
  > *e.g. Removing a team member updates the list right away without waiting for the server to confirm — if it fails, the member reappears automatically.*

- **Let AI flag what's not worth doing yet** — a good plan includes what to skip, not just what to implement.
  > *e.g. Claude recommended skipping nested deferred props ("adds refactoring churn for minimal benefit") and flagged instant visits as a future consideration due to added complexity.*