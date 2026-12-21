# resume-ide — Specifications

Status: **approved by the client**, updated along the way with their feedback. Progress is tracked on the
[GitHub Project](https://github.com/users/lbonnet-gda/projects/1).

## 1. Context and goals

A personal resume website whose interface is inspired by a JetBrains IDE (PhpStorm): the résumé is browsed as a project
opened in the IDE.

Goals:

- Present the résumé memorably to technical recruiters.
- Stay readable for non-technical recruiters (HR) and on mobile.
- Showcase a modern, clean Symfony codebase: the public repository is a deliverable as much as the website.

The interface is *inspired by* PhpStorm: no JetBrains logo or product name in the UI.

## 2. Audiences

| Audience         | Expectation                               | Answer                                        |
|------------------|-------------------------------------------|-----------------------------------------------|
| Developer / CTO  | Fun, credible IDE, quality code on GitHub | Code view, terminal, easter eggs, public repo |
| HR recruiter     | Find experience, skills, contact fast     | Preview mode, `README.md` landing, PDF button |
| Anyone on mobile | Usable on a 375px screen                  | Degraded mobile layout (see 3.7)              |

## 3. V1 scope

### 3.1 Layout

- **Project tool window** (left): file tree, folders can be expanded/collapsed.
- **Editor** (center): tabs of opened files, breadcrumb, line numbers, syntax-highlighted content.
- **Terminal** (bottom): resizable or collapsible panel.
- **Status bar** (bottom): breadcrumb, fake metadata (`PHP: 8.4`, `UTF-8`, `LF`, `4 spaces`…).
- **Top bar**: project name, fake branch selector, PDF download button.
- Dark theme only in V1.
- Resume content in French in V1. The IDE interface (menus, labels, terminal commands and messages) stays in English,
  like the real IDE.

### 3.2 Navigation

- Clicking a file opens it in a tab and makes it active. Closing tabs is supported.
- Each file has its own URL (e.g. `/src/Experience/AcmeCorp.php`): links can be shared, the page is server-rendered and
  works without JavaScript, browser back/forward behaves as expected.
- `README.md` is opened on landing.

### 3.3 View modes

Same switch as PhpStorm's Markdown editor, top-right of the editor: **Code**, **Split**, **Preview**.

- Code: the file as a source, syntax-highlighted.
- Preview: a clean rendering of the same data, readable by anyone.
- Default: Preview for `README.md` and on mobile, Code elsewhere. The last chosen mode is remembered for the session.
- Following a link from a Preview stays in Preview. Split is hidden when the editor is under 768px wide.
- In the Code view, URLs and Markdown link targets are clickable with a plain click.

### 3.4 Files

Each file is generated from the database; the content is never stored as raw text. Proposed tree (final version decided
with the mockups):

```
resume-ide/
├── config/
│   ├── interests.yaml
│   └── languages.yaml         # spoken languages
├── projects/
│   └── <project>.md           # side projects, with links
├── src/
│   ├── Education/
│   │   └── <School>.php
│   └── Experience/
│       └── <Company>.php      # one class per job: dates, role, missions, stack
├── .env                       # contact: email, LinkedIn, GitHub (no phone)
├── composer.json              # skills, as "require" dependencies with versions as levels
└── README.md                  # résumé landing page: contact, summary, linked sections
```

- The tree is sorted like PhpStorm: folders first, then files, each group alphabetically (case-insensitive).
- Side effect: jobs are listed by company name, not by date. The chronological order is given by the `README.md`
  preview and the PDF. To be confirmed with the mockups.

### 3.5 Terminal

Fake shell with a fixed set of commands. Unknown commands print `command not found` and suggest `help`.

| Command       | Effect                                       |
|---------------|----------------------------------------------|
| `help`        | Lists available commands                     |
| `ls [path]`   | Lists a folder                               |
| `cd <path>`   | Changes the current folder (shown in prompt) |
| `cat <file>`  | Prints a file in the terminal                |
| `open <file>` | Opens a file in the editor                   |
| `whoami`      | Short presentation                           |
| `download cv` | Downloads the PDF resume                     |
| `clear`       | Clears the terminal                          |

- Command history with up/down arrows, tab completion on paths.
- Commands are executed server-side (Live Component), so the terminal and the tree share the same data.

### 3.6 PDF resume

- Downloadable from the top bar button and the `download cv` command.
- Classic, sober layout (not the IDE look): it must work for HR and ATS software.
- The public PDF never contains the phone number. The admin can download a version with it, to attach to applications.
- Generated from Twig templates, cached, regenerated when data changes in the admin.

### 3.7 Mobile (< 768px)

- File tree in a drawer opened from a button.
- Terminal collapsed by default.
- Preview mode by default.

### 3.8 Admin

- `/admin`, EasyAdmin, one single account (the owner).
- CRUD on all resume data. Experiences and educations are ordered by date (newest first); skills, projects,
  languages and interests have a manual order.
- Login form, rate-limited; credentials from environment variables, password hashed.

### 3.9 Non-functional

- **Privacy**: no personal data and no secret in the repository, git history included. The SQLite database, `.env.local`
  and generated PDFs are git-ignored from the first commit. The repository ships fixtures with fake data ("Jane Doe")
  so anyone can clone and run it.
- **Public contact details**: a dedicated email address rather than a personal one, the city only, no phone number:
  anything published can be harvested by bots.
- **No tracking**, no third-party cookies, so no consent banner. The only cookie is the admin session.
- **Accessibility**: semantic HTML, full keyboard navigation (tree, tabs, terminal), visible focus,
  `prefers-reduced-motion` respected.
- **SEO**: server-rendered pages, a canonical URL per file, and Open Graph tags for link previews (LinkedIn), without
  an image for now. The browser tab keeps the file name (`AcmeCorp.php – Jane Doe`); `og:title` and the description
  are generated from the data (no admin field). Pages are in French (`lang="fr"`) like the content.
- **Indexing**: `noindex` by default through an `X-Robots-Tag` header (it covers the PDF too), switchable with an
  environment variable. `robots.txt` must not block the site, or crawlers would never see the header and link previews
  could break.
- **Performance**: no JavaScript build step, pages usable before JavaScript loads.

## 4. Out of V1 scope

### 4.1 V2 — Achievements

Steam-like achievements, stored in the visitor's browser (localStorage: no server state, no cookie size limit).

- Unlock notification: toast bottom-right, with icon, title, short description.
- Progress in the top bar: unlocked/total counter.
- Details page (or a dedicated "file") listing all achievements; locked hidden ones show as `???`.
- Examples:
    - easy: open the README, open every experience file, use the terminal for the first time, download the PDF;
    - medium: use `Split` mode, close every tab, navigate only with the keyboard;
    - hidden: `sudo` in the terminal, Konami code, `rm -rf /`, `git blame`, opening the site at 3 AM.

Final list to be defined in its own issue.

### 4.2 Ideas, not planned

- Light theme (could be an achievement reward).
- English version of the résumé, with a language switch in the UI and a terminal command. Planned after the release,
  not designed for in V1. It will move every displayed text to translation files: the labels hard-coded in
  `FileContents`, and `LanguageLevel::label()` / `frenchLabel()`, replaced by `trans()` (`TranslatableInterface`).
- `bin/console resume:show`: the résumé rendered in a real terminal.
- Visit analytics (privacy-friendly, self-hosted).

## 5. Technical choices

| Need                 | Choice                                                  | Why                                              |
|----------------------|---------------------------------------------------------|--------------------------------------------------|
| Language / framework | PHP 8.4, Symfony 8.1 (8.2 upgrade planned)              | Current Symfony version, shows up-to-date skills |
| Templates            | Twig, Twig Components                                   | Tree, tabs, status bar are reusable UI pieces    |
| Navigation           | Symfony UX Turbo                                        | No full reload, real URLs, works without JS      |
| Terminal             | Live Component                                          | Commands handled in PHP, same data as the pages  |
| Client-side behavior | Stimulus                                                | Keyboard shortcuts, history, resizing            |
| Assets               | AssetMapper                                             | No Node.js, no build step                        |
| Styles               | Native CSS (custom properties, nesting)                 | Covers the needs without a Sass build step       |
| Icons                | Symfony UX Icons                                        | File-type icons as inline SVG                    |
| Syntax highlighting  | Hand-written server-side highlighter (Twig filter)      | Only our generated formats; no JS, real links    |
| Data                 | Doctrine ORM + SQLite                                   | Single file, git-ignored, no database server     |
| Admin                | EasyAdmin + Security                                    | Standard, little code                            |
| PDF                  | Gotenberg via sensiolabs/gotenberg-bundle               | Chrome rendering from Twig templates             |
| Local environment    | Docker Compose, FrankenPHP                              | Same stack in dev and production                 |
| Hosting              | Small VPS with Docker (to decide)                       | Gotenberg needs a container                      |

Versions are checked when the project is initialized.

## 6. Code quality

- KISS: no over-abstraction, no anticipation of future needs, code written for a human maintainer.
- Comments only for traps or external constraints that the code cannot express.
- Code style: PHP-CS-Fixer based on `@Symfony`, aligned with the owner's PhpStorm scheme (Ctrl+Alt+L and the CI must
  agree). Disable any `@Symfony` rule PhpStorm does not apply (e.g., Yoda style). Where PhpStorm's defaults go against
  the standard (`(int) $x`, `fn ($x)`), PhpStorm is aligned through `ij_php_*` properties in `.editorconfig`, scoped to
  the project. `@Symfony:risky` is not enabled. The scheme's non-default settings:
    - no spaces around the concatenation operator (`'a'.$b`);
    - trailing comma in multiline arrays;
    - `elseif` as one word;
    - one blank line before `return`;
    - braces always required (`if`, `for`, `while`, `do`);
    - long parameter lists, argument lists and arrays: chopped down one item per line, with the opening and closing
      parentheses/brackets on their own line;
    - methods call chains wrapped only when too long;
    - `true`, `false`, `null` in lowercase, camelCase variables.
- `.editorconfig` at the root: LF, UTF-8, trim trailing whitespace, final newline, four spaces (2 for Twig/HTML).
- Static analysis: PHPStan, level to define at setup (as high as the code allows without noise).
- Tests: PHPUnit, separate test database. Few but meaningful tests: see the testing rules in `CLAUDE.md`.
- CI (GitHub Actions) on every PR: code style, PHPStan, PHPUnit, Twig/YAML/container lint.

## 7. Project management

### 7.1 GitHub

- Public repository on the owner's personal account, default branch `main`.
- **Project** (board): Backlog, Ready, In progress, In review, Done.
- **Milestones**: one per version (see 7.3), set on issues only. Pull requests are linked to their issue through
  `Closes #N`, and are not added to the Project board either.
- **Labels**: `feature`, `bug`, `design`, `tech`, `docs`, `accessibility`.
- One issue per feature, written by the project manager with acceptance criteria.
- Branches `feature/<issue>-<slug>` or `bugfix/<issue>-<slug>`, one PR per issue, `Closes #N` in the PR.
  The PR takes the issue's label, and its title follows Conventional Commits, like the commits.
- Conventional Commits, atomic commits, merged with a merge commit (atomic history preserved).
- Every PR is reviewed and merged by the owner. CI must pass.
- **Releases**: a GitHub release published from `main`, tagged with semantic versioning, starting at `v1.0.0` at
  launch. Patch for fixes and dependency updates, minor for new features (e.g. M3), major for a redesign or broken
  URLs. Release notes are generated from the PR labels (`.github/release.yml`) and reviewed by the owner before
  publishing.
- **Deployment**: publishing a release deploys it. The workflow runs the checks, pushes the Docker image to GHCR with
  the version tag, then updates the server over SSH (pull, restart, migrations, backup first) and checks that the site
  answers. It can also be run by hand on an older tag to roll back. Pre-releases don't deploy. The SSH secrets live in
  a GitHub `production` environment limited to release tags.

### 7.2 Team and workflow

| Role            | Responsibility                                                      |
|-----------------|---------------------------------------------------------------------|
| Project manager | Talks to the client, writes issues, plans, coordinates, plans tests |
| UX/UI designer  | HTML mockups (clickable prototypes) validated by the client         |
| Front-end dev   | Twig, components, Stimulus, CSS                                     |
| Back-end dev    | Entities, admin, security, terminal logic, PDF                      |
| QA / reviewer   | Writes tests, reviews other roles' code before the client review    |

Per feature: issue → mockup if UI → client validation → implementation → QA review → PR → client review → merge.

### 7.3 Milestones

**M0 — Setup**

- Symfony skeleton, Docker Compose, `.gitignore` for private data.
- Code style, PHPStan, PHPUnit, CI.
- README of the repository (what it is, how to run it).

**M1 — MVP**

- Mockups of the main layout (desktop and mobile).
- Data model, fixtures, admin with login. With the first tests: separate test database, and `failOnEmptyTestSuite`
  enabled in PHPUnit so that CI catches a suite emptied by mistake.
- Layout: tree, tabs, editor, status bar, navigation with URLs.
- File rendering in Code/Split/Preview modes, syntax highlighting.
- Terminal with the V1 commands.
- PDF generation and download.
- Mobile layout, accessibility, and SEO pass.

**M2 — Release**

- Hosting choice, domain, HTTPS.
- Release-triggered deployment (see 7.1), generated release notes, and SQLite backups.
- `trusted_proxies` if the site runs behind a reverse proxy, and `trusted_hosts`: the login's same-origin check and
  throttling depend on them, and so do the absolute URLs (canonical, `og:url`).
- A real `APP_SECRET`: Live Component signs the terminal's state with it, and every page fails without it.
- Legal notice, as required for a website in France (exact content to be checked).
- Real data entered through the admin.
- Symfony 8.2 upgrade (if released).

**M3 — Achievements**

- See 4.1.

## 8. Decisions and open questions

Decided:

- Content in French first, English later (see 4.2).
- No photo, neither on the website nor in the PDF.
- Releases with semantic versioning; publishing a release deploys it (see 7.1).

Open:

1. Hosting provider and domain name (needed for M2 only).
2. Additional sections beyond experience, education, skills, projects, languages, interests: proposals welcome along
   the way.
