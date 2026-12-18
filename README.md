# Pavel Varakuta — Fullstack Developer Portfolio

Bilingual (English/Russian), responsive personal CV website prepared for GitHub Pages.

## Included
- `index.html` — portfolio content and page structure
- `styles.css` — responsive visual design and light/dark themes
- `script.js` — language and theme switching
- `assets/portrait.png` — portrait extracted from the supplied CV
- `assets/resume-source.pdf` — original CV PDF

## Preview locally
Open `index.html` in a browser, or run:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000`.

## Publish on GitHub Pages
1. Create a GitHub repository (for a user site, use `YOUR-USERNAME.github.io`).
2. Upload the contents of this folder to the repository root.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/(root)`, then Save.

No build step is required.

## Review before publishing
The page uses information from the supplied CV. Please verify the wording, especially translated job titles and descriptions.
- Replace the generic GitHub URL with your actual profile URL.
- Confirm that you want your phone number, email and Telegram handle to be publicly visible.
- The original PDF is included as `assets/resume-source.pdf`; replace it with a public-facing version or remove it if you do not want the source document published.
- The CV says "13 years 11 months" and was updated in September 2026; the website uses the more durable wording "13+ years".
- TypeScript is included based on your stated preference; the supplied CV lists Vue.js but does not detail TypeScript experience.

## Editing
Search for `data-i18n` in `index.html` and the corresponding keys in `script.js` to update English/Russian text. Update experience and project sections in `index.html`.


## AI-assisted development section
The portfolio includes a bilingual section describing AI-assisted coding, codebase analysis, refactoring support, debugging, test planning and technical documentation. It deliberately does not name specific AI products because the CV did not specify which tools are used. Add exact tools (for example, the assistants you actively use) only after confirming them.


## AI-assisted development
The portfolio includes a bilingual section describing AI-assisted engineering workflows and explicitly lists the tools confirmed by the owner: **ChatGPT** and **Claude**.
