# Evergreen — The First Gathering

Where legends gather.

A mobile-first progressive web app for the First Gathering keychain collection. Includes personalized profiles, Commander life tracking, dice and coin tools, battle records, rankings, and an archive.

## Publish using GitHub Pages

1. Create a public repository named `evergreen` in your GitHub account.
2. Upload the **contents** of this folder (not the folder itself) to the repository root. Keep the assets folder intact.
3. In Settings > Pages, select Deploy from a branch. Choose `main` and `/ (root)`, then Save.
4. Wait for GitHub Pages to show its live URL. Test it on your phone.

The default project-site URL will look like `https://YOUR-USERNAME.github.io/evergreen/`. The direct profiles are:

- `https://YOUR-USERNAME.github.io/evergreen/#profile/brian`
- `https://YOUR-USERNAME.github.io/evergreen/#profile/juan`
- `https://YOUR-USERNAME.github.io/evergreen/#profile/micah`

No server, database, or build command is required. Battle records and journal entries are stored locally in the browser; they do not synchronize across devices or different hosting domains. The service worker and manifest use relative paths.

## Font licenses

Inter and Cormorant Garamond are distributed under the SIL Open Font License; their license texts are included in assets. The Evergreen artwork is part of the original gift project.
