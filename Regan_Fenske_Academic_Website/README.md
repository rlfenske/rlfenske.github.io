# Regan Fenske — academic website

A responsive, accessible static website for GitHub Pages. All content is ordinary HTML. No package installation, framework, or build command is required. It also works by opening `index.html` directly on your computer.

## Publish on GitHub Pages

1. Sign in to the GitHub account **rlfenske**.
2. Create a **public** repository named **rlfenske.github.io**. If that repository already exists, review its files before replacing anything.
3. Upload the contents of this folder to the repository's top level. `index.html` must be at the top level, not inside an extra `academic-website` folder. Include the `assets` folder and the empty `.nojekyll` file.
4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select **main** and **/(root)**, then click **Save**.
7. After GitHub's deployment finishes, the website will be available at **https://rlfenske.github.io/**. Initial publication and later changes can take up to 10 minutes.

Official instructions: https://docs.github.com/en/pages/quickstart

## Edit the site in your browser

1. Open the repository on GitHub.
2. Choose the file you want to change from the table below.
3. Click the pencil icon (**Edit this file**).
4. Change the text between the HTML tags. Comments beginning with `EDIT` or `BLANK` identify useful editing locations.
5. Click **Commit changes**, add a short description, and commit to `main`. GitHub Pages publishes the update automatically once configured.

| What to change | File |
| --- | --- |
| Home introduction and affiliation | `index.html` |
| Biography, education, experience, skills, honors | `about.html` |
| BA, MFS, and PhD research descriptions | `research.html` |
| Publications and presentations | `publications.html` |
| Email, LinkedIn profile, GitHub username | `contact.html` |
| Colors, fonts, spacing, mobile layout | `assets/style.css` |
| Browser icon | `assets/favicon.svg` |

The header/navigation and footer are repeated in the five HTML files so every page works without JavaScript or a build step. If you rename a tab or change a navigation link, update it in all five files. `aria-current="page"` identifies the current tab and should appear on only that page's navigation link.

### Add a research description

The PhD research topic is intentionally blank; BA and MFS descriptions come from the CV. In `research.html`, find the PhD `BLANK` comment. Replace the entire following `div` with paragraphs, for example:

```html
<p>My research investigates ...</p>
<p>Methods and findings ...</p>
```

### Add LinkedIn

In `contact.html`, replace the blank LinkedIn `span` (including its nested `span`) with:

```html
<a href="https://www.linkedin.com/in/YOUR-PROFILE/">Your LinkedIn profile</a>
```

### Add a publication or presentation

In `publications.html`, copy a complete `<li>...</li>` block in the appropriate list, paste it above the latest item, and edit its text, date, and links. Keep the note identifying the RNA Society poster as presented by Dr. Hemphill.

### Change colors

The color variables at the top of `assets/style.css` control the entire site. `--accent` is the burgundy highlight and `--ink` is the dark blue text. Preserve strong contrast when choosing new colors.

## Content notes

- About, publication, and presentation content comes from the supplied CV, supplemented by the requested Temple University / Bioinformatics PhD / fall 2026 / Dr. Sergei Pond lab information.
- The GitHub handle was verified from the connected GitHub profile. LinkedIn is blank because no profile was supplied.
- The PhD research topic is blank for later editing; BA and MFS descriptions are based on the CV.
- The CV's `10.33011/cuhj.vi` link is preserved and labeled as a journal DOI; an article-specific link was not supplied. The 2022 CU Honors Journal item also has a blank link area.
- Home address, telephone number, security clearance, and professional references are excluded from the public website. The original CV file is not included in this repository.
- Signature Science employment and AAFS membership dates follow the CV; review these when your status changes.

## Local preview

Open `index.html` in a browser. All five pages and local styles work directly from disk. To use an HTTP preview, run `python -m http.server 8000` in this folder if Python is installed, then open http://localhost:8000.
