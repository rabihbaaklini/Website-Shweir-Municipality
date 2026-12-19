# Shweir - Ain El Sindyaneh Municipality website

Public website of the Municipality of Shweir - Ain El Sindyaneh.

- `index.html`: the whole site (Arabic and English)
- `news/`: news photos

Every push to `main` uploads the changed files to Bluehost (see `.github/workflows/deploy.yml`).
Commit messages carry the version and author initials, e.g. `v1.30 RB – …` (RB = Rabih, EK = Elias).

## Deployment secrets (Settings → Secrets and variables → Actions)

| Secret | Value |
|---|---|
| `FTP_SERVER` | Bluehost FTP host (shown with the FTP account) |
| `FTP_USERNAME` | FTP account username, e.g. `deploy@…` |
| `FTP_PASSWORD` | FTP account password |
| `FTP_DIR` | Folder on the server, ending with `/`. Use `./` if the FTP account opens directly in the site folder |
