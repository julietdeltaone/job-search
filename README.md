# Job search (retired 2026-12-02)

This tracker moved into the Command Center. Live data is now in the Command Center Data sheet (tabs: Job Leads, Jobs, Job Model). This repo is kept as read-only history. Do not add leads or jobs here.

# Job Search Tracker

Static dashboard. `index.html` reads `data/jobs.json` and shows monthly application progress, status counts, and each job.

## Data format

`data/jobs.json` holds `goal.monthlyApplications`, `minPay`, and a `jobs` list. Each job has:

- `id`: unique slug
- `company`, `role`, `pay`, `payMin` (number, annual)
- `link`: apply URL
- `dateFound`, `dateApplied`: `YYYY-MM-DD` (`dateApplied` empty until applied)
- `status`: one of `Found`, `Drafting`, `Applied`, `Interview`, `Offer`, `Rejected`, `Passed`
- `contact`, `fit` (`High`, `Medium`, `Low`), `notes`

The monthly counter counts jobs with an applied-type status and a `dateApplied` in that month.

## Publish

GitHub Pages: Settings, Pages, deploy from branch `main`, folder `/ (root)`. No build step.


Optional fields used by the dashboard meters: `payMax` (top of the pay range, number) and `odds` (0 to 100, an estimate of the chance of an interview).

Optional per-job fields for the detail panel: `breakdown` (list of {factor, weight, score, note}; odds is the weighted sum), `helps`, `hurts`, `next`.
