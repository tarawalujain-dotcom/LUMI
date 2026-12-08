# LUMI — Choose Kindness

LUMI is a bilingual (English/Arabic) anti-bullying awareness and digital-safety learning website, built as an installable Progressive Web App (PWA).

## Project files

- `index.html` — page structure and content
- `style.css` — responsive visual design
- `script.js` — language switching, quiz, navigation, and page interactions
- `manifest.json` — installable app metadata
- `sw.js` — offline app-shell caching
- `icons/` — app icons

## Run locally

Use a local development server (for example, the VS Code Live Server extension) and open the local URL it provides. Do not test the service worker by opening `index.html` directly with a `file://` URL; service workers require localhost or HTTPS.

## Publish with GitHub Pages

1. Extract this ZIP.
2. Open the repository that hosts the LUMI GitHub Pages website.
3. Upload/replace the contents of the `LUMI` folder in the repository root (not the outer ZIP folder).
4. Commit the changes and wait for GitHub Pages to publish.
5. Open the site over HTTPS and refresh it. If an older version remains cached, close the installed app/browser tab and reload after the service worker updates.

## Privacy and scope

- The language preference is stored locally in the browser only.
- The quiz runs in the browser and does not submit results to a server.
- LUMI does not collect names, personal disclosures, bullying reports, or account information.
- The support content encourages users to reach out to a trusted adult and use platform safety tools. It is educational guidance, not emergency, legal, or clinical support.
- There is no backend, user account system, moderated inbox, or report-management system in this version. Do not add a disclosure form unless a secure backend, privacy notice, safeguarding process, and responsible moderation are in place.

## Project credit

Founder & Developer: Lujain Tarawa
