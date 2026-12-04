# Country grid assessment · data tool prototype

**Status: Ember Labs prototype.** Values are calculated from the data collected for this tool, with the use of AI and with human review. No thresholds or scores have been set.

An interactive page assessing the state of the electricity grid in five pilot countries (Germany, Poland, South Korea, Indonesia, Pakistan). It's based on this definition of success: *the grid is succeeding when it can accommodate changes on the supply and demand sides of the power system in a timely manner to provide clean, abundant, reliable and affordable electricity for all.*

For each grid assessment indicator, the page shows a constraint metric, a possible driver and a future risk, plus country characteristics for context. There are no thresholds or scores yet.

**Made by:** Lizzie (Elisabeth), Ember
**Working data:** [Data for Ember labs – Prototype](https://docs.google.com/spreadsheets/d/18a1xHsJFrN5e3Xi6wmOivFK9hhTKeItXXRVsuoiiHHU) (Google Sheet)

## What's in this repo

| Path | What it is |
| --- | --- |
| `index.html` | The tool: one self-contained page, with the data built in |
| `analytics.js` | Ember Labs usage tracking (Umami: cookieless, no personal data) |

## How the data gets into the page

The page doesn't read the Google Sheet. It holds a **snapshot** of the workbook's data in one block inside `index.html` (`window.GGAF`), along with the text for each chart. Editing the sheet doesn't change the page: after the workbook changes, Lizzie rebuilds the page.

The page also calculates its own ratios from the workbook, e.g. queue ÷ installed capacity, transformer capacity ÷ peak, and congestion cost ÷ grid investment. Each chart has a "How this is calculated" note and, for most charts, a "How to interpret this data" note. Where a country has no data for an indicator, the page says "Data not reported".

The workbook itself isn't kept in this repo.

## Workbook tabs used

The page uses tabs 1–5, 7–11, 13, 15–28, 31 and 33. Tab 12 (demand queue) and tab 14 (SAIDI/SAIFI) aren't in the workbook; tabs 29 and 32 point to tabs 26 and 27.

**Not used yet:**

| Tab | Contents |
| --- | --- |
| 35 | Plan delivery rate: share of planned grid build delivered |
| 30 | Projected transformer capacity |
| 34 | Projected average hourly load |
| 6 | Demand growth in national plans, indexed (the page uses tabs 25 and 31 for plan demand) |

**Live address:** https://ember-labs-org.github.io/CountryGridAssessment_Labs/

## Ember Labs version

The page follows Rey Dizon's Ember Labs design system (`ember-labs-branding` skill, v1). Lizzie's colours and type already followed it; the Labs pass changed:

- **Removed what the Labs page provides:** the top bar with the Ember Labs logo, the header (Prototype badge, title, subtitle) and the footer.
- **Type scale:** card and panel headings 22px (H6), introduction 20px, headline numbers 40px.
- **Colour roles:** the definition of success in the introduction is white, not yellow (yellow is for numbers, controls and short labels).
- **Controls:** Labs drop-downs (yellow chevron, navy option list), secondary buttons for Expand all / Collapse all and the jump links, and a yellow plus/minus on the method panels.
- **Tidy-up:** removed leftover light-theme lines from an earlier template.

All changes are in one block at the end of the stylesheet, so the original styles stay readable. The pass didn't change any data.

**Later updates from Lizzie (Dec 2026)** were carried over onto this version: rewritten chart notes, updated data, and the method section renamed "About this tool". The consumption per capita interpretation was removed after review.

**Open design question:** line charts mark every point (filled = actual, hollow = projected). Rey's chart guidance is no per-point markers by default; projections are already shown as dashed lines on a shaded band. Kept for now: Lizzie's decision.
