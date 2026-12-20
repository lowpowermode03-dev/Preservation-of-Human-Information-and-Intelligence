# Human Info — Human Archive storage

This directory is the GitHub-backed storage namespace used by the Human Archive when server-side GitHub storage is configured. Uploaded originals are written without transformation to the category directory, with a JSON metadata sidecar beside each original. `index/archive-index.json` is the machine-readable catalog; `index/categories.json` lists supported categories and default file-type mappings.

## Current boundaries

- The GitHub Contents API is used only by the server. `GITHUB_TOKEN` must never be placed in client code or served responses.
- The API adapter caps a single GitHub object at 25 MiB by default (`GITHUB_MAX_FILE_BYTES`). Larger allowed website uploads are staged in the server's `ARCHIVE_DIR/github-pending/` and reported as pending, not as preserved. An authorized operator can retry staged uploads at `POST /api/admin/storage/retry-pending`.
- The regular website upload limit remains separately controlled by `MAX_UPLOAD_BYTES`. Configure a durable `ARCHIVE_DIR` if pending uploads must survive deployment restarts.
- GitHub repository size, API quotas, file limits, bandwidth, account access, and policy may change. This is not a promise of permanent storage or an independent backup.
- Uploads are never executed. HTML and active formats are isolated from script execution and are not treated as safe previews.
- Public accessibility is not a license. Records with no explicit rights declaration are stored with public download disabled pending rights review. A rights report can cause an item to be quarantined; it does not erase its history automatically.
- Do not commit private tokens, pending upload data, or local `ARCHIVE_DIR` contents to this repository.

## Layout

`index/archive-index.json` is the searchable index. `index/categories.json` defines category labels and extension defaults. Original files and `*.metadata.json` sidecars are stored together under `documents/`, `images/`, `videos/`, `audio/`, `datasets/`, `software/`, `research/`, `historical-records/`, `everyday-knowledge/`, `scientific-knowledge/`, `medical-history/`, `mathematical-knowledge/`, `languages/`, `cultural-heritage/`, or `other/`.
