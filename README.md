# eJobs

A global job search and application tracker for students, recent graduates, and career advisers. Compare openings with a candidate’s preferences, tailor a résumé to a job description, and track each application from one workspace.

## What you can do

- **Find opportunities.** Filter jobs by country, sector, source, work arrangement, and employment type. The country selector covers 250 countries and territories. Actual listings depend on source availability.
- **Understand each match.** See which roles, skills, locations, and work preferences align. Review sponsorship restrictions when an employer states them.
- **Manage multiple candidates.** Keep each student’s base résumé, tailored drafts, and application history separate.
- **Prepare a résumé.** Upload PDF, DOCX, or TXT, paste text, or build a résumé from verified details. Choose a skills, experience, projects, or education emphasis when those sections are present. Export Word or PDF files.
- **Review applications.** The optional Chrome extension fills supported fields on compatible employer pages. The applicant reviews answers and submits the form.

## Run locally in VS Code

Install [Node.js](https://nodejs.org/) 22.13 or newer and [Git](https://git-scm.com/). Extract the ZIP or clone the repository. In VS Code, open the folder containing `package.json` and select **Terminal → New Terminal**.

### 1. Install and build

```sh
npm ci
npm run build
```

The build generates résumé and extension assets, checks TypeScript, runs the tests, and creates the local database configuration. On Windows, use `npm.cmd` in place of `npm` if PowerShell blocks the npm script.

### 2. Initialize a fresh local database

Run these commands in order, once per new database. The first creates the workspace, job, and sync tables. The second adds résumé storage.

```sh
node --import ./scripts/sites-env.mjs ./node_modules/wrangler/bin/wrangler.js d1 execute DB --local --config dist/server/wrangler.json --persist-to .wrangler/state --file drizzle/0000_perfect_gwen_stacy.sql
node --import ./scripts/sites-env.mjs ./node_modules/wrangler/bin/wrangler.js d1 execute DB --local --config dist/server/wrangler.json --persist-to .wrangler/state --file drizzle/0001_magenta_deathstrike.sql
```

### 3. Start the development server

```sh
npm run dev
```

Open [localhost:5173](http://localhost:5173) or the URL printed in your terminal. Press **Ctrl+C** to stop. For later sessions, run only `npm run dev`.

Local development uses a simulated identity and a local database in `.wrangler/state`. Keep the development server on your own machine. The hosted workspace, its private records, and the scheduled search run separately.

## Try a first match

1. Create a test student with a target role such as Data Analyst, a preferred country, and skills such as SQL and Excel.
2. Add an opening with a direct job link and the job description. Select the student to review the match and any restrictions.
3. Open **Résumés**, add a base résumé, and choose the job. Use **Edit draft** to compare section ordering and review missing terms.
4. Export the reviewed draft and update the application status after applying.

### How résumé coverage works

The score is the percentage of distinct detected job terms found in the draft, rounded down. Matching 18 of 20 terms gives **90%**. This is a keyword coverage target. Employers use their own screening criteria. Changing section order alone leaves keyword coverage unchanged. Add only skills and accomplishments the candidate can substantiate.

## Job discovery and alerts

The hosted setup pairs a scheduled search agent with the private job feed. The agent checks public postings from enabled sources, verifies recent openings, and sends listings to eJobs for deduplication and matching. The app supports 24 automated sources, including LinkedIn, Dice, Indeed, Unstop, and employer career platforms. BenchRecruiter uses manual imports.

For a local demo, add jobs manually. For hosted automation, see [WATCH.md](WATCH.md). Configure your own private endpoint and access controls before connecting a scheduler. Keep credentials, local database files, and candidate records out of Git.

## Browser extension

The build creates `public/ejobs-assistant.zip`. Extract it and use **Load unpacked** in Chrome’s extension developer mode. The profile bridge is configured for the original hosted eJobs domain. For a separate deployment, review the origin checks in `extension/` and update the manifest and matching checks before rebuilding. The scanner excludes LinkedIn.

## Project structure

| Path | Purpose |
| --- | --- |
| `app/` | React interface, filters, profile forms, and résumé editor |
| `app/api/` | Feed, workspace, and résumé endpoints |
| `lib/jobs.ts` | Matching, location rules, and source validation |
| `lib/tailor.ts` | Keyword detection and résumé section ordering |
| `lib/service.ts` | Database access and feed synchronization |
| `drizzle/` | Cloudflare D1 database migrations |
| `extension/` | Chrome Manifest V3 application assistant |
| `checks/` | Automated tests |

Built with TypeScript, React, Vinext, Cloudflare Workers, and D1. See the [hosting reference](docs/hosting.md) for runtime configuration and authentication details.

## Testing

Run `npm run build` for the complete check. After building, run `node --test checks/*.mjs` to repeat the tests. Use synthetic candidate data when reporting issues.
