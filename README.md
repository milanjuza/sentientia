# Sententia

*A personal belief ledger: track your beliefs as probabilistic credences over time.*

## The problem it solves

Most people hold their beliefs as convictions rather than estimates. A conviction is held at some unstated confidence level, revised only when social pressure demands it, and never compared to what it was six months prior. There is no record, no schedule, and no mechanism that separates forming a new estimate from the distorting pull of the existing one.

That distortion has a name. Kahneman and Tversky's research on anchoring demonstrates that when you already have a value in mind, subsequent estimates are pulled towards it regardless of what new evidence you have encountered. Experiments consistently show anchoring effects of 10 to 20 percentage points. For a belief held with genuine uncertainty that is large enough to make revision meaningless: you are not updating, you are confirming.

Philip Tetlock's two-decade research programme on forecasting calibration provides the other half of the picture. The central finding from the Good Judgment Project, published in *Superforecasting* (Tetlock and Gardner, 2015), is that most people are systematically overconfident: events they rate at 80% confidence happen roughly 60% of the time. The superforecasters who beat this baseline share one distinguishing habit: they express uncertainty numerically, update frequently in small increments, and actively seek disconfirming evidence. These are learnable habits. They require structure.

Sententia provides that structure. It requires you to express every belief as a number, review beliefs on a schedule, and submit new estimates before seeing the previous value. The discipline is the point.

## How it works

Each belief is a falsifiable proposition with the following fields:

- **Statement**: The belief, stated precisely enough to have a falsification criterion.
- **Justification**: Why you hold it.
- **Falsification**: What specific evidence would force you to revise or abandon it.
- **Open questions**: Things you want to investigate before the next review.
- **Domain**: A topic grouping (e.g. Epistemology & Rationality, Ethics & Morality).
- **Fragility**: Low, Medium, or High. How badly the belief breaks if universalised or overapplied at scale.
- **Priority**: P1 (core, foundational), P2 (important), P3 (peripheral or exploratory).
- **Status**: Active, Resolved, Falsified, Abandoned.

Each belief accumulates a series of credence readings:

```json
{
  "date": "2025-Q2",
  "value": 0.75,
  "lo": 0.60,
  "hi": 0.85,
  "note": "Updated after reading Tetlock; uncertainty range widened."
}
```

`value` is a probability on [0, 1]. `lo` and `hi` are asymmetric uncertainty bounds: downside and upside are set independently, because confidence intervals in genuine probabilistic reasoning are rarely symmetric.

**Blind review** is the core epistemic mechanism. When you open a review session, Sententia shows the belief statement and justification but hides the current credence. You enter a new estimate, optionally set an uncertainty range, add a note, and submit. Only after submission does the previous reading appear alongside the signed delta. The sequencing prevents the prior value from anchoring the new estimate.

**Review scheduling** adapts to volatility. A belief whose credence has been shifting by more than 10% on average across recent readings is flagged for a shorter review cycle. One moving by less than 2% is extended. Beliefs are ordered in review sessions by a composite of priority level and days since last reading.

**Propagation prompts** appear when a credence shifts by 10 percentage points or more. Sententia identifies beliefs linked to the updated one and offers to add them to the current session. This is a prompt, not a cascade: you retain responsibility for whether the shift has implications for linked beliefs.

**Session-level anchoring detection**: if more than 60% of reviewed beliefs showed movement but the average absolute shift was below 3 percentage points, the session summary flags a possible anchoring warning. This is the signal that the blind review process may not have been followed correctly.

Data is stored in two places simultaneously:

1. **`localStorage`** under the key `belief-ledger-v3`: written on every change.
2. **The HTML file itself**: a `<script id="bl-data" type="application/json">` tag embedded in the file contains the full belief data. On Chrome and Edge, the File System Access API writes back to this tag on disk after every modification.

## Features

**Belief management**

- Add, edit, retire, falsify, or abandon beliefs; status changes logged in a per-belief changelog.
- Bidirectional links between beliefs: adding A → B automatically creates B → A.
- External references (label + URL) on each belief.
- Statement history: previous versions of the statement retained on edit.
- Epistemic hygiene flag: a per-belief toggle for beliefs requiring closer scrutiny.
- Sidebar filters: domain, fragility, priority, status, credence range, days since last review, linked or unlinked, open questions present.
- Compound filter panel with eight independent filter dimensions.
- Full-text search across statement, belief ID, domain, justification, and falsification criterion.
- Keyboard shortcuts for all common actions.

**Credence tracking**

- Per-belief credence chart with coloured area fill.
- Asymmetric uncertainty range [lo, hi] on every reading, displayed as a shaded band.
- Optional per-reading note.
- Quarterly granularity (YYYY-Qn format).
- Delta indicator on every belief card: signed change from the previous reading.

**Review mode**

- Blind review: current credence hidden during estimation, revealed only after submission.
- Two scopes: overdue and due-soon beliefs only, or all beliefs not yet reviewed this quarter.
- Progress bar; "Submit and Reveal" shows the previous reading alongside the delta.
- Skip and resume: partial reviews are saved to localStorage and can be resumed in a later session.
- End-of-session summary: beliefs reviewed, beliefs changed, average shift, drift rate, and anchoring warning if applicable.

**Dashboard**

- KPI row: total beliefs, overdue count, average credence, high-fragility count.
- Review queue: overdue beliefs sorted by priority and days overdue.
- Domain health grid: per-domain count, average credence, and overdue proportion.
- Domain drift chart: credence shift over the last two quarters by domain.
- Fragility histogram: distribution of beliefs by fragility level.

**Timeline**

- All beliefs plotted simultaneously with sparklines and first/last credence labels.
- Sortable by domain, latest credence, most changed, or priority.
- Printable.

**Network graph**

- D3 force-directed graph of belief interdependencies.
- Node size scales with degree centrality.
- Hover shows belief statement, credence, and domain.
- Nodes coloured by domain.

**Export and import**

- JSON: full export with complete credence history, all fields, and uncertainty ranges.
- CSV: spreadsheet-compatible, one row per belief, latest credence and uncertainty values.
- HTML report: quarterly review report grouped by domain, print-ready.
- Backup: dated copy of the Sententia HTML file with data embedded.
- Import: restore from a previous JSON export.

**Theming**

- Dark mode (default), light mode, and WCAG AA+ high-contrast mode.
- Resizable belief list and detail panel column.
- Compact view toggle.

## How to use it

1. **Download `sententia.html`.** The file is the entire application. Open it in Chrome or Edge for full functionality. Firefox and Safari work but do not support the File System Access API, so persistence falls back to `localStorage` and manual JSON exports.

2. **Link the file for auto-save.** Click the save-status indicator in the topbar and select `sententia.html` on disk. From that point, every change writes back to the file automatically. This is the recommended persistence method. Without it, `localStorage` is the only store and is subject to browser limits and profile isolation.

3. **Add a belief.** Click **+ Belief** or press **Shift N**. State the proposition precisely enough to have a falsification criterion. Assign a credence: 0.5 means genuinely uncertain; 0.9 means fairly confident but not certain; 0.99 should be reserved for things you would require strong evidence to overturn.

4. **Set the uncertainty range.** The [lo, hi] sliders set asymmetric bounds. If your credence is 0.70 and it could reasonably be as low as 0.50 or as high as 0.85, set lo to 0.20 and hi to 0.15. A range of [0.70, 0.70] is not a range.

5. **Assign domain, fragility, and priority.** Priority is the most consequential field for scheduling: P1 beliefs are surfaced most frequently. Fragility is structural, not epistemic: a belief can be high-fragility and high-credence simultaneously.

6. **Review on schedule, without peeking.** When the dashboard review queue shows overdue beliefs, open Update and work through the blind review. Do not look up your previous credence before submitting. If you do, the estimate is anchored and the session is compromised. The anchoring flag in the session summary is the tool's best signal that this is happening.

7. **Follow propagation prompts.** After a credence shift of 10 points or more, review the linked beliefs that surface. Update them in the same session if the reasoning warrants it; declining to do so is a deliberate choice, not a default.

8. **Export a JSON backup monthly.** The JSON export contains the full credence history for every belief with all fields and uncertainty ranges intact. Import the same file in any session to restore everything.

## Installation

There is no installation. Download `sententia.html`, open it in a browser, and link the file using the save-status button for auto-save.

The tool requires no server, no account, and no build step. External dependencies (Chart.js 4.4.0, D3 7.8.5, Google Fonts) are loaded from CDN on first use and can be replaced with local copies if network access is not available.

## Data and privacy

All data is stored locally. Nothing leaves your browser.

**`localStorage`** (key: `belief-ledger-v3`): written on every change. Subject to browser storage limits and profile isolation. A rolling snapshot is maintained under the key `belief-ledger-v3-backup` as a last-resort recovery option. Do not treat `localStorage` as a primary store for long-term data.

**The HTML file itself**: the `<script id="bl-data" type="application/json">` tag contains your full belief data. When you link the file via the File System Access API on Chrome or Edge, every change is written back to this tag on disk within 1.5 seconds. The file on disk is always current. This is the reliable persistence mechanism.

**Portability**: the HTML file can be copied, emailed, versioned in git, or placed in a cloud folder. It is simultaneously the application and the backup. The JSON export format is a lighter-weight archive of the belief data alone, without the application code.

**Outbound requests**: the only outbound network calls are to Google Fonts and the Chart.js and D3 CDNs on initial load. No analytics, no telemetry, no server calls of any kind.

## Theoretical and design background

**Calibration research**: Tetlock and Gardner's *Superforecasting: The Art and Science of Prediction* (Crown, 2015) provides the empirical basis. The Good Judgment Project found that systematic probability estimation and frequent small updates produce meaningfully better-calibrated judgements than expert intuition. The practice of assigning numerical probabilities, rather than categorical stances, is central to the result.

**Anchoring**: Kahneman and Tversky's research on anchoring and adjustment, summarised in Kahneman's *Thinking, Fast and Slow* (Farrar, Straus and Giroux, 2011), provides the rationale for blind review. Their experiments show that starting values exert a persistent pull on subsequent estimates even when the starting value is arbitrary. Blind review is a direct structural response to this finding.

**Bayesian epistemology**: the 0-to-1 credence scale and the language of probabilistic belief revision follow the Bayesian tradition. The commitment is that rational agents should update credences in proportion to the likelihood ratio of new evidence. Eliezer Yudkowsky's "A Technical Explanation of Technical Explanation" (LessWrong, 2006) and the broader rationalist writing tradition are direct influences on the framing.

**Moral uncertainty**: Evan G. Williams's "The Possibility of an Ongoing Moral Catastrophe" (*Ethical Theory and Moral Practice*, 2015) provides motivation for including ethical and moral beliefs alongside empirical and predictive ones. If we are likely wrong about something morally important and cannot identify what it is, the best available strategy is to track those beliefs with the same scepticism applied to empirical claims.

## Licence

Free for personal use.

## Author

[Milan Juza](https://milanjuza.com)

<img width="1375" height="870" alt="Sentientia-01" src="https://github.com/user-attachments/assets/47855437-1e20-4cf5-86f2-a0a3d7c1b362" />
<img width="1748" height="898" alt="Sentientia-02" src="https://github.com/user-attachments/assets/85320764-6db5-4c97-8bac-75eb3d5a51e2" />
<img width="1297" height="483" alt="Sentientia-03" src="https://github.com/user-attachments/assets/e3a710a5-d52a-445f-a143-e69684e06211" />
<img width="1281" height="903" alt="Sentientia-04" src="https://github.com/user-attachments/assets/fdd3e698-af54-4eb3-8800-f592351c337f" />
<img width="1286" height="904" alt="Sentientia-05" src="https://github.com/user-attachments/assets/c98ca8a3-89ef-4ab0-af2b-7958af6d10cf" />
<img width="1062" height="804" alt="Sentientia-06" src="https://github.com/user-attachments/assets/c55c77ef-55b9-4a04-bf97-be99c915191e" />



