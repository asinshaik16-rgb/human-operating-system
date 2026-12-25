# The Human Operating System

A responsive, front-end educational website about evolutionary psychology and modern human behaviour.

## 1. Run the project

**Recommended: Visual Studio Code + Live Server**

1. Download and extract `human-operating-system.zip`.
2. Open the extracted `human-operating-system` folder in Visual Studio Code.
3. Install the **Live Server** extension (Extensions panel → search “Live Server” → Install).
4. In Explorer, right-click `index.html` → **Open with Live Server**.
5. Your browser opens the site. Changes to HTML, CSS and JavaScript reload automatically.

Alternative: open `index.html` directly in a modern browser. Live Server is more convenient while developing.

## 2. Project structure

```text
human-operating-system/
├── index.html   # Page structure, navigation, sections, dialogs
├── styles.css   # Design system, layouts, responsive rules, animations
├── app.js       # Content, search, timeline, comparisons, account demo
└── README.md    # Setup and production notes
```

## 3. What works in this prototype

- Ten interactive behaviour categories.
- Ancient-versus-modern comparison tabs.
- Selectable evolutionary timeline.
- Daily rotating field note (changes by calendar day).
- Search across article titles, summaries and categories. Shortcut: Ctrl/Cmd + K.
- Four long-form starter articles.
- Article modal, saved articles, read tracking and reading history.
- Sign-up/sign-in demo, with separate saved/read/history arrays per username.
- Responsive desktop, tablet and mobile layouts.
- Reduced-motion support and keyboard-accessible interactive cards.

## 4. Important authentication and storage limitation

This is a **front-end prototype**, not production authentication. Demo accounts and passwords are stored in browser `localStorage` as plain text. Anyone with access to that browser profile or developer tools can inspect them. Do not use real passwords, and do not deploy this authentication approach for real users.

For production:
1. Build a backend (for example Node.js + Express).
2. Store users and article progress in a database (PostgreSQL is a strong default).
3. Hash passwords with Argon2id or bcrypt; never store plaintext passwords.
4. Use secure, HttpOnly, SameSite cookies for sessions, HTTPS, rate limiting, validation and CSRF protections as appropriate.
5. Add account recovery and email verification.
6. Move all user data operations behind authenticated API endpoints.
7. Add privacy policy, consent and account/data deletion flows.

## 5. Recommended production architecture

- Frontend: this HTML/CSS/JS prototype, or migrate to React/Vue if the content grows.
- API: Node.js + Express.
- Database: PostgreSQL.
- Authentication: server-side sessions or a vetted identity provider.
- Content: Markdown/MDX stored in a content repository or CMS.
- Hosting: static frontend hosting + an application host for the API + managed PostgreSQL.

Example API shape:

```text
POST   /api/auth/register
POST   /api/auth/login
POST   /api/auth/logout
GET    /api/me
GET    /api/articles
GET    /api/progress
PUT    /api/progress/:articleId
GET    /api/bookmarks
PUT    /api/bookmarks/:articleId
DELETE /api/bookmarks/:articleId
```

## 6. Customising content

- Add or edit behaviour categories in the `categories` array near the top of `app.js`.
- Add daily facts in the `insights` array.
- Add timeline milestones in the `timeline` array.
- Add comparison copy in the `comparisons` object.
- Add articles to the `articles` array. Each article has an `id`, `title`, `category`, `time`, `icon`, `lede` and `body` sections.

## 7. Scientific editorial standard

Evolutionary psychology is a research field, not a licence to invent neat stories about every behaviour. Treat proposed functions as hypotheses. Distinguish evidence from speculation, cite primary research and systematic reviews in full articles, discuss cultural variation and individual differences, and avoid implying that an evolved tendency is inevitable, universal or morally justified.

The timeline is deliberately simplified. Human evolution is branching, overlapping and geographically complex, not a linear ladder.
