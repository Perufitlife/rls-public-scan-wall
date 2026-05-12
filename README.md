# RLS Public Scan Wall

A static HTML page showing anonymized findings from public Supabase project scans run with
[`supabase-security`](https://github.com/Perufitlife/supabase-security-skill) using the
`--discover` flag.

**Purpose:** distribution magnet, not a paid product. The goal is to give people something
visual and scary so they (a) run the scanner on their own project, or (b) book a paid
audit at [rls-audit-friday](https://perufitlife.github.io/rls-audit-friday/).

## What it shows

- A stats counter row (total scans, % critical, exposed rows sum, avg severity).
- A table of 15-20 anonymized findings with: anonymized project URL (first 5 chars + `***`),
  number of tables exposed, highest severity, sample column names visible, confirmed-leak flag,
  date scanned.
- Two CTAs: free scanner (npm package) and paid audit ($99 / 24h).

## Data policy

**v1 (this version):** the table data is **synthetic-but-plausible**. No real customer
Supabase project URLs have been published. This is for demo purposes so people understand
the shape of the output before we wire up real public findings.

**v2 (future):** when we surface real public scan results, project IDs will ALWAYS be
anonymized to first 5 chars + `***`. We will never publish the full project ID, even if it
is technically public, because the point of this wall is education / lead-gen, not doxxing.

Other rules:
- No tables of actual leaked data (we show column names only, never row content).
- No screenshots that include identifiable strings.
- Anyone who emails [renzomacar@gmail.com](mailto:renzomacar@gmail.com) with a project ID
  to be removed gets it removed within 24h, no questions.

## Local preview

```sh
# from this folder
python3 -m http.server 8080
# open http://localhost:8080
```

No build step. No dependencies. Just `index.html` + Tailwind CDN.

## Deployment

This repo is published via **GitHub Pages** at the repo root.

```sh
gh repo create Perufitlife/rls-public-scan-wall --public --source=. --remote=origin --push
gh api -X POST /repos/Perufitlife/rls-public-scan-wall/pages \
  -f source[branch]=main -f source[path]=/
```

Live URL: <https://perufitlife.github.io/rls-public-scan-wall/>

## Related

- Scanner: <https://github.com/Perufitlife/supabase-security-skill>
- Paid audit: <https://perufitlife.github.io/rls-audit-friday/>
- npm: `npm i -g supabase-security`

---

Built by Renzo &middot; [github.com/Perufitlife](https://github.com/Perufitlife)
