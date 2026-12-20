# A Thousand Sails · website

The public website of **A Thousand Sails / 万里千帆 / 萬里千帆 / 천 개의 돛** (`com.mz.wlqf`) includes the home
page and the pages Google Play and the App Store ask for. Get the game on the
[App Store for iPhone and iPad](https://apps.apple.com/us/app/a-thousand-sails/id6834977822)
or [Google Play for Android](https://play.google.com/store/apps/details?id=com.mz.wlqf).

| Page | English | Used in Play Console for | Used in App Store Connect for |
| --- | --- | --- | --- |
| Home | `/` | Website, store listing | Marketing URL (optional) |
| Support | `/support.html` | (in the site's menu) | Support URL |
| Privacy policy | `/privacy.html` | App content › Privacy policy; store listing | App Privacy › Privacy Policy URL |
| Terms of service | `/terms.html` | (linked from the home page) | (linked from the home page) |
| Delete your data | `/delete-data.html` | Data safety › data deletion | |

English is at the site root. 简体中文 uses `/zh/`, 繁體中文 uses `/zh-hant/`, 日本語 uses `/ja/`, 한국어 uses `/ko/`, Español uses `/es/`, and Português (Brasil) uses `/pt-br/`.

## Editing

The pages are made from `src/` by a small script. Python 3.10 or later, standard library only.

```
python build.py
```

* `src/site.json` holds the contact email, developer name, site address, the policies' "last updated"
  date and the download URL and live game version for each store.
* `src/i18n.json` holds the menu words of each language.
* `src/<lang>/<page>.html` holds a page's text: a front block (`title`, `description`), then the
  body. `{{name}}` is replaced from the two JSON files.
* `src/layout.html` and `src/style.css` are shared by every page.
* `docs/img/` holds the static artwork. The localized title files (Spanish and Brazilian Portuguese share `title-mil-velas.webp`) come from the game's
  `assets/resources/data/gfx/ui/title-screen/`. The section icons come from `gfx/log/` and
  `gfx/items/zhenlu-book.webp`.

The output goes to `docs/`, and `docs/` is committed: GitHub Pages serves it as is. Change `src/`,
run the build and commit both. Do not edit `docs/*.html` by hand.

For a game update, check each store's live version and the game's `CHANGELOG.md`.
Update the versions in `src/site.json`, the notes in each `index.html` and any affected
answers in `support.html`. When a policy changes, change all seven
languages and the `updated` date in `src/site.json`. The English text governs.

## Hosting

GitHub Pages, from the `main` branch's `/docs` folder (Settings › Pages). The site is at
<https://minggamecn.github.io/sea-site/>. For a custom domain, set `domain` and `base_url` in
`src/site.json` and rebuild: the build writes `docs/CNAME`.
