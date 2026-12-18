# Messiah's House website (demo)

A proof-of-concept website for Messiah's House Assembly of God, hosted free on GitHub Pages and editable without code in Pages CMS.

## Editing the website (no code needed)

1. Go to https://app.pagescms.org and sign in with GitHub.
2. Open this repository.
3. Pick a section on the left (Announcements, Service Times, Top Slideshow, and so on), make changes, and tap **Save**.
4. GitHub rebuilds the site. Changes appear in about a minute.

Every save is kept in the repository's history, so any change can be undone.

## How it's built

| Path | What it is |
|---|---|
| `_data/*.yml` | The words, links and photo choices. Pages CMS edits these. |
| `images/` | Photos. Uploads from Pages CMS land here. |
| `index.html` | The page template. It reads from `_data/`. |
| `assets/site.css`, `assets/site.js` | Styles, animations and the slideshow. |
| `.pages.yml` | Tells Pages CMS which forms to show. |
| `_config.yml` | GitHub Pages (Jekyll) settings. |

The site has no logins, database or forms, and it stores no visitor data.

## Moving to the church's own web address

1. Set `baseurl: ""` and `url: https://mhagonline.org` in `_config.yml`.
2. Add a file named `CNAME` containing `mhagonline.org`.
3. Add the GitHub Pages records at the domain registrar, then turn on **Enforce HTTPS** in Settings → Pages.
4. Remove the `noindex` line in `index.html` so search engines can list the site.
