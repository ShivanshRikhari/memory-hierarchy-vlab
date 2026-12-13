# EEM713 Virtual Lab — Memory Hierarchy & Average Access Time

## Project
A self-contained HTML/CSS/JavaScript virtual lab for Problem 12 of the EEM713 Computer Architecture Additional Assignment. It lets a learner configure a 2–4 level memory hierarchy, calculate hierarchical and simultaneous effective access time, estimate capacity-weighted average cost per bit, sweep the first-level hit ratio, inspect a graph, and step through the per-level probability/contribution trace.

## Files
- `index.html` — launch page / complete application.
- `memory_hierarchy_lab.html` — identical named copy of the application source.
- `Three_Test_Cases_Verification.xlsx` — separate hand-calculation verification for 2-, 3-, and 4-level cases, with detailed level-by-level contributions.
- `Project_Report.pdf` — 5-page project report.
- `vercel.json` — static deployment configuration.

## Run locally
1. Extract the ZIP (or open the project folder).
2. Double-click `index.html` to open it in a modern browser. No package installation or build step is required.
3. Select 2, 3, or 4 levels, enter capacity, access time, cost per bit, and hit ratio, then select **Calculate results**.
4. Use the hit-ratio slider and the step trace controls to explore the results.

Optional local server (from this directory):
```bash
python -m http.server 8000
```
Then open `http://localhost:8000`.

## Model and assumptions
- Hit ratios for levels before the final fallback level are conditional on reaching that level.
- The last configured level is treated as the fallback and its hit ratio is fixed at 1.
- Access times are converted to nanoseconds internally. Capacity inputs are converted to bits for the weighted cost calculation.
- Hierarchical EAT: `sum(P(reach level i) * access_time_i)`.
- Simultaneous EAT in this lab: `sum(P(first hit at level i) * access_time_i)`.
- Average cost per bit: `sum(capacity_bits_i * cost_per_bit_i) / sum(capacity_bits_i)`.
- The cost figure is a capacity-weighted average across the configured levels, not a replacement for a hardware procurement quote.

## Verification
Open `Three_Test_Cases_Verification.xlsx`. The summary tab reports the expected values; the three detail tabs show reach probability, first-hit probability, hierarchical contribution, simultaneous contribution, and the weighted cost inputs. The test cases cover two, three, and four levels.

## Deploy to Vercel
This is a static site. Sign in to Vercel, choose **Add New → Project**, import the folder/repository containing `index.html` (or upload/deploy the project using the Vercel CLI), keep the framework preset as **Other**, leave the build command empty, and set the output directory to `.`. Deploy. Vercel will issue the public `*.vercel.app` URL.

CLI alternative (after installing and authenticating Vercel CLI):
```bash
vercel login
vercel --prod
```
The active hosted URL must be copied from the successful Vercel deployment output/dashboard. No hosted URL is embedded in this package because a deployment must be performed in the owner's Vercel account.

## Browser compatibility
Use a recent version of Chrome, Edge, Firefox, or Safari. The application uses standard browser JavaScript and the HTML canvas API for its graph.
