# Agent log

Add a dated entry each time you work with your AI coding agent, with the newest entry at the bottom. Each entry records what you asked the agent, what it produced, and what you checked or changed. Paste your key prompts in exactly as you typed them. Include at least one time the agent got something wrong, and how you caught it.

Copy this outline for each entry:

```markdown
## YYYY-MM-DD: What you worked on

- **Asked:** "Paste your prompt here."
- **Agent produced:** What it made or changed.
- **Checked or changed:** How you checked it, and what you fixed.
```
## 2026-11-10: Adding city median sale prices

- **Asked:** "Read AGENT.md and docs/data_description_sheet.md first. Then replace the placeholder index.html with a page that shows the median sale price for each city, computed from data/college_town_sales.csv. Leave out sales under $10,000 and state that rule on the page."
- **Agent produced:** Replaced the placeholder with a plain HTML page that loads `data/college_town_home_sales.csv`, excludes sales under $10,000, computes each city's median in the browser, and displays the results in an accessible table.
- **Checked or changed:** The agent initially looked for the requested `AGENT.md` and `college_town_sales.csv` names and got no matching files; the repository listing caught that mismatch, so `AGENTS.md` and the documented `college_town_home_sales.csv` were used instead. Computed the city medians independently from the CSV to verify the page's source and filtering rule.

## 2026-12-16: Adding the shared sales explorer

- **Asked:** "Implement all missing requirements:"
- **Agent produced:** Added shared city, year, bedroom, price, living-area and home-feature filters; a data-derived city map; comparison cards; shareable URL state; sortable/paginated results; theme toggle; and data/method notes while leaving Q1–Q10 and Insights calculations in place.
- **Checked or changed:** Compared the rendered Q1–Q10 answers before and after the change; checked map selection, combined filters, slider/input synchronization, Unknown basement counts, sorting, pagination, and URL restoration in a browser. Tested at phone, tablet and desktop widths. The first mobile check only looked for page-level overflow and missed internally scrollable charts/tables; direct element measurements and a screenshot exposed this, so charts and tables were adapted to fit without horizontal scrolling.

## 2026-12-16: Three-round dashboard design refinement

- **Asked:** "First, inspect the existing website and code. Identify what already meets the design requirements and what needs improvement. Then improve the existing design rather than rebuilding the website from scratch."
- **Agent produced:** Completed three separately committed design rounds: established open-source Nimbus typography and a semantic light/dark palette with Q1/Q7/Q8 city highlights; refined responsive control layout, focus states and CSS table sort indicators; added labeled chart axes, themed chart tooltips and a clear no-results message. Preserved the existing Q1–Q10 calculations, filters, map, comparisons, URL state, Insights and citation.
- **Checked or changed:** Compared all Q1–Q10 answer text with the pre-design baseline; tested desktop, tablet and mobile widths, light and dark themes, chart label bounds and overlaps, themed chart tooltips, no-results filters, keyboard focus, sort direction, map selection, city comparisons and shared-URL restoration. Confirmed the source CSV was unchanged and the browser console had no errors.
