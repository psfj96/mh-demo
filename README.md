# Messiah's House website (demo)

**[✏️ Edit the website in Pages CMS](https://app.pagescms.org/github/psfj96/mh-demo/main)** · **[🌐 View the website](https://psfj96.github.io/mh-demo/)** · **[🔄 Is my change live yet?](https://github.com/psfj96/mh-demo/actions)**

If the edit link asks you to sign in, choose **Sign in with GitHub**. If it doesn't open the editor, go to https://app.pagescms.org and pick **mh-demo**.

A proof-of-concept website for Messiah's House Assembly of God, hosted free on GitHub Pages and editable without code in Pages CMS.

## Editing the website (no code needed)

1. Go to https://app.pagescms.org and sign in with GitHub.
2. Open this repository.
3. Pick a section on the left (Announcements, Service Times, Top Slideshow, and so on), make changes, and tap **Save**.
4. GitHub rebuilds the site in about a minute. To check, tap **Is my change live yet?** at the top of this page: a yellow circle means it's still building, a green check means it's live. Phones can keep showing the old page for up to 10 minutes, so add `?v=` and any word to the end of the link to see the new version right away.

Every save is kept in the repository's history, so any change can be undone.

## Adding a new section

1. In Pages CMS, open **Extra Sections** and tap **Add**.
2. Pick a style: **Text + photo**, **Cards row**, **YouTube video**, **Banner with button**, **Photo gallery** or **Scripture or quote**.
3. Fill it in, choose **Where it goes** and a **Background color**, and tap **Save**.

Turn off **Show on website** to hide a section without deleting it. Sections in the same spot appear in the order they're listed, so drag them to reorder. A few sample sections are already there, switched off, so you can see how each style works.

## How it's built

| Path | What it is |
|---|---|
| `_data/*.yml` | The words, links and photo choices. Pages CMS edits these. |
| `images/` | Photos. Uploads from Pages CMS land here. |
| `index.html` | The page template. It reads from `_data/`. |
| `_includes/extra-sections.html` | Draws the Extra Sections (`_data/sections.yml`). |
| `assets/site.css`, `assets/site.js` | Styles, animations and the slideshow. |
| `.pages.yml` | Tells Pages CMS which forms to show. |
| `_config.yml` | GitHub Pages (Jekyll) settings. |

The site has no logins, database or forms, and it stores no visitor data.

## Moving to the church's own web address

1. Set `baseurl: ""` and `url: https://mhagonline.org` in `_config.yml`.
2. Add a file named `CNAME` containing `mhagonline.org`.
3. Add the GitHub Pages records at the domain registrar, then turn on **Enforce HTTPS** in Settings → Pages.
4. Remove the `noindex` line in `index.html` so search engines can list the site.
