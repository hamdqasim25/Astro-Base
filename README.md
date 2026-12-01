# AstroBase

AstroBase is a public-first IT knowledge base for students, aspiring IT professionals and support technicians. It explains what commands do, when to use them, how their syntax works and how to interpret their output.

For example, search for `ipconfig`, open its command page, read the optional syntax and inspect the sample output: `Default Gateway` identifies the router used to reach other networks. Examples explain the fields rather than leaving you to interpret a terminal dump alone.

[Development Roadmap](#development-roadmap) - [Local setup](#local-setup) - [Verification](#testing-and-verification) - [Documentation](#project-documentation)

## Current Features

As reviewed on **1 December 2026**, the library contains **six documented commands**:

| Environment | Commands |
| --- | --- |
| Windows CMD | `ping`, `ipconfig`, `tracert` |
| PowerShell | `Get-Process` |
| Linux Bash | `ls`, `chmod` |

- Typed command data and reusable dynamic detail pages.
- Syntax colours and legend, option explanations, practical examples, optional output and output explanations.
- Case-insensitive partial search by name, description, environment and category.
- Environment/category browsing and difficulty filters on their listing pages.
- Shared responsive navbar with search, Browse, Commands, About and Support.
- Blueprint styling, moon SVG logo, separate HTML wordmark and matching favicon.
- About page and Formspree support form for bugs, feedback, suggestions and documentation corrections.
- Contextual “Report an issue” links on command pages prefill an editable support description using validated command data.

## Technology Stack

Next.js 16.3.4 (App Router), React 19.2.8, TypeScript 5, Tailwind CSS 4 and ESLint 9. Content is stored in TypeScript; there is no database, ORM, authentication system or AstroBase ticket backend.

## Public Web App

AstroBase is intended to be accessed through a publicly deployed web app, with no local installation required for users. The first public deployment is planned.

## Project Structure

```text
src/
  app/                 # Routes, root layout, global styles and icon.svg
    about/             # Project introduction and roadmap
    support/           # Feedback page
    commands/          # Library, environment/category lists and details
  components/          # Navbar, Browse, search, breadcrumbs, details, support form
  data/
    commands.ts        # Command types, six entries and lookup
    filters.ts         # Environment, category and difficulty definitions
  lib/
    support-form.ts    # Validation and Formspree submission
    command-issue.ts   # Validated command report context
public/
  astrobase-moon.svg    # Reusable transparent moon logo
tests/
  support-form.test.mjs # Eight validation/submission helper tests
  command-issue.test.mjs # Six command-context tests
docs/                  # Design, data model and progress report
```

## Available Routes

| Route | Purpose |
| --- | --- |
| `/` | Landing page |
| `/commands` | Full library; search with `?q=ping` |
| `/commands/environment/[environment]` | `cmd`, `powershell`, `bash` |
| `/commands/category/[category]` | `networking`, `files`, `system`, `processes`, `users`, `troubleshooting` |
| `/commands/[environment]/[command]` | Details, e.g. `/commands/cmd/ping` |
| `/about` | Project purpose, background and future direction |
| `/support` | Feedback form |

Environment/category lists accept `?difficulty=beginner`, `intermediate` or `advanced`. Unknown environment/category/command routes return a not-found page. The System category and Advanced difficulty currently have no commands.

Navbar search submits a GET request to `/commands?q=...`. Results retain the query, support clearing and show an empty state. Search is server-rendered on submission; it is not autocomplete or fuzzy search.

## Local Setup

Use Node.js 24.x and npm (the tests import TypeScript directly). From the repository root:

```sh
npm ci
npm run dev
```

Open the local URL printed by Next.js, normally `http://localhost:3000`. On Windows, use `npm.cmd` if PowerShell blocks the npm script wrapper. No database or account setup is needed. To serve a production build locally, run `npm run build` followed by `npm run start`.

### Support Form Configuration

Feedback is optional for local browsing. Without a valid endpoint, Support displays an unavailable state. Create `.env.local` in the repository root; no `.env.example` template is supplied:

```dotenv
NEXT_PUBLIC_FORMSPREE_ENDPOINT=https://formspree.io/f/YOURFORMID
```

Replace `YOURFORMID` with your own Formspree form ID. The endpoint must match that HTTPS URL format with an alphanumeric ID. This public variable is included in browser code; do not put private credentials in it. Environment files are ignored by Git.

Restart development after changing it. For a hosted preview or production build, set the variable in that environment before building and rebuild after changes. Send an intentional test report and confirm both the success message and receipt in Formspree/the configured inbox. The owner's earlier successful submission does not verify a new hosted environment.

### Testing on a Local Network

Run `npm run dev -- --hostname 0.0.0.0` and open `http://<your-LAN-IP>:3000` from a device on the same trusted network. Permit the development server through the local firewall if needed. Update `allowedDevOrigins` in `next.config.ts` to your exact development hostname/IP and restart; the checked-in value is specific to the original developer's network. Avoid a wildcard. Check that client scripts load and Browse responds after a reload; a page rendering alone does not prove hydration worked.

## Testing and Verification

```sh
npm run lint
node --test tests/*.test.mjs
npm run build
git diff --check
```

The production build includes TypeScript checking. There is no `npm test` script. Tests cover support helpers and command-issue context, directly importing TypeScript using Node's built-in support; the current configuration emits a module-type warning. Builds need network access for the configured Google fonts.

See the [progress report](docs/progress-report.md) for verification evidence and remaining manual checks. Helper tests do not replace mobile, keyboard or screen-reader testing.

## Development Roadmap

The phases below describe delivered capabilities and the next milestones, not deployment dates. Implementation and manual verification are tracked separately in the [progress report](docs/progress-report.md). No verified public URL is recorded in this repository; the first public deployment remains planned.

### Completed Phases

#### Phase 1 - Project Foundations and Command Model

Goal: build a maintainable base for practical command learning.

- [x] Next.js App Router, TypeScript, React and Tailwind foundation with blueprint styling.
- [x] Typed command content and taxonomy, with environment/slug lookup instead of individual hard-coded pages.
- Visitors can follow a consistent learning structure across environments. See the [architecture](docs/system-design.md) and [data model](docs/command-data-model.md); history includes `9cf6ae2`.

#### Phase 2 - Initial Command Library and Detail Pages

Goal: turn command names into usable learning material.

- [x] Six documented commands across CMD, PowerShell and Bash, with 25 examples and 21 output blocks.
- [x] Shared syntax colours/legend, options, expandable examples and output explanations.
- Visitors can read syntax and interpret realistic results. See [command data](src/data/commands.ts) and the [detail renderer](src/components/command-detail.tsx); initial library milestone `087c01b`.

#### Phase 3 - Search and Browsing

Goal: help visitors find the right command.

- [x] GET search by name, description, environment and category, with retained queries, clearing and empty states.
- [x] Environment/category listings, difficulty filters and consistent breadcrumbs.
- Visitors can search or narrow the library without an account. See the [library route](src/app/commands/page.tsx); history `069ce30` and `c512275`. Earlier HTTP checks are recorded in the progress report, not browser interaction coverage.

#### Phase 4 - Responsive Navigation and Branding

Goal: give the library a consistent identity and usable navigation.

- [x] Shared navbar, tap/click Browse, responsive layout, moon logo and matching favicon.
- [x] Mobile development-origin fix restored client interaction; the owner confirmed Browse opens/closes on Samsung S25 Chrome.
- Visitors can navigate through the shared [Browse menu](src/components/browse-menu.tsx). History `4129a80` and `57b4daf`; broader mobile, keyboard and accessibility checks remain in Phase 7.

#### Phase 5 - Feedback and Contextual Issue Reporting

Goal: let visitors report problems where they find them.

- [x] About and Support pages, optional Formspree configuration, validation and submission status handling.
- [x] Command-page reports prefill an editable description from validated command context; invalid context falls back to ordinary support.
- Visitors can report a documentation issue with its internal command path included. See [context helpers](src/lib/command-issue.ts) and [tests](tests/command-issue.test.mjs); history `3e7e904` and `93524cf`.
- The owner confirmed earlier real feedback delivery. The 15 October review recorded 14 passing helper/context tests and a passing build; hosted delivery and browser edit/focus checks remain open.

### Planned Phases

#### Phase 6 - Align Homepage Suggestions with Documented Content

Goal: make the next content addition useful and close misleading discovery gaps.

- [ ] Compare every homepage suggestion with the dataset; document it or revise the suggestion so visitors understand what is available.
- [ ] Use `nslookup` and the owner's Windows DNS troubleshooting lab as the next candidate: review the lab, check Windows syntax against authoritative documentation and prepare realistic DNS examples with explained output.
- [ ] Add the reviewed entry through the existing data model, then verify search, category/environment listings, the direct detail URL and report context.

**Done when:** homepage suggestions accurately reflect available content and the selected next command has a reviewed, reachable learning page. `nslookup` is currently a teaser, not an implemented command page; lab content has not been incorporated.

#### Phase 7 - Launch Readiness and First Public Deployment

Goal: verify the initial visitor experience and publish a working small library.

- [ ] Walk home - search/Browse - command - Report an issue - Support on desktop, mobile and keyboard alone. Check narrow-width overflow, examples, focus, menu dismissal, form errors and preservation of edited report text.
- [ ] Verify direct command URLs in all three environments, unknown routes, empty searches and filters; review screen-reader announcements and add focused regression coverage where gaps warrant it.
- [ ] Run `npm run lint`, `node --test tests/*.test.mjs`, `npm run build` (includes TypeScript) and `git diff --check`; record dated results and scope in the progress report. There is no `npm test` script or automated browser suite.
- [ ] Configure a hosted preview, verify intentional feedback delivery from it, resolve launch blockers, then deploy and repeat the core journey on the public site.
- [ ] Publish the verified live URL in this README with deployment evidence.

**Done when:** the public URL serves the reviewed library, the visitor journey and hosted feedback delivery are confirmed, and dated checks and any remaining non-blocking limitations are recorded. Launch does not require the full 25-30-command target.

#### Phase 8 - Expand the Practical Command Library

Goal: reach roughly 25-30 well-documented commands across CMD, PowerShell and Bash.

- [ ] Select entries from common support tasks, learner needs, lab experience and gaps in environment/category coverage.
- [ ] Review syntax and platform differences against authoritative sources; test realistic examples where feasible and explain useful output fields, including silent success where appropriate.
- [ ] Follow the data-model contributor checklist for unique routes, syntax tokens, related links and discovery/report verification; update the inventory as entries land.

**Done when:** approximately 25-30 reviewed entries are available across all three environments, each with practical examples and appropriate output explanations rather than filler content.

#### Phase 9 - Broader Learning Tools and Topics

Goal: explore learning beyond individual commands. This is future direction; scope and order are undecided.

- [ ] Define a small troubleshooting walkthrough or interactive flow grounded in a real support scenario.
- [ ] Evaluate quizzes/exercises and optional favourites; decide whether accounts are necessary before designing storage or authentication.
- [ ] Prioritise broader systems administration, networking, cybersecurity, cloud and DevOps material from learner needs.

**Done when:** a bounded first feature has agreed scope and observable acceptance criteria, and is implemented and verified before further expansion. These ideas are not current capabilities.

## Project Documentation

- [System design](docs/system-design.md)
- [Command data model](docs/command-data-model.md)
- [Progress report and verification](docs/progress-report.md)
- [Development instructions](agents.md)

AstroBase aims to teach practical understanding rather than simply reproduce traditional command documentation.
