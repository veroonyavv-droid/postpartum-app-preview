# Restore: website + app web preview

Served by GitHub Pages at https://veroonyavv-droid.github.io/postpartum-app-preview/

- `/` landing page (`index.html`, `css/site.css`, `img/`)
- `/privacy/`, `/terms/`, `/disclaimer/` legal pages (use these URLs in App Store Connect)
- `/app/` clickable web preview of the app (test mode, no real payments)
- `404.html` = app preview build; old deep links outside `/app/` are redirected into `/app/`

The app preview is built from [postpartum-app](https://github.com/veroonyavv-droid/postpartum-app) with
`BASE_URL=/postpartum-app-preview/app ./scripts/build-web-preview.sh`; copy `dist-preview/index.html` to `app/index.html`
and to `404.html` (with the redirect script in `<head>`).

Placeholders to fill before launch: physio name/photo (landing), legal entity name/address (privacy, terms).
