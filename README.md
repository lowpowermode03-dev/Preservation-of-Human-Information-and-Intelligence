# Preservation-of-Human-Information-and-Intelligence

## GitHub-backed Human Info storage

The archive has a storage adapter interface (`lib/archive-storage.mjs`) with local-filesystem and GitHub implementations. When all required GitHub settings are present, new uploads are committed server-side into the configured repository. Otherwise, the existing local filesystem remains the active adapter; `/api/health` identifies that mode and lists only the missing variable names. Local fallback is **not** reported as GitHub storage.

Configure these environment variables on the server (never in browser code):

- `GITHUB_TOKEN` — fine-grained token with Contents read/write and repository metadata read permissions for the target repository.
- `GITHUB_OWNER` — repository owner or organization.
- `GITHUB_REPOSITORY` — repository name.
- `GITHUB_BRANCH` — target branch; defaults to `main`.
- `GITHUB_MAX_FILE_BYTES` — single-file GitHub storage cap, defaults to 25 MiB and is hard-capped at 100 MiB by this adapter.
- `GITHUB_MAX_REPOSITORY_BYTES` — soft safety budget based on GitHub's repository-size report and indexed original bytes; defaults to 900 MiB. Git history can grow faster than the current-file total.
- `ARCHIVE_DIR` — persistent local directory for the existing local archive and staged pending uploads. Set it to a durable volume if pending uploads must survive restarts.

The website accepts files up to 25 MiB per file by default, and the administrator limit cannot exceed 25 MiB. The GitHub adapter also defaults to a 25 MiB per-file cap. On Vercel, the serverless request-body ceiling means uploads are currently limited to 3.5 MiB per file; supporting 25 MiB on that deployment requires a direct-to-object-storage upload path that bypasses the function body limit. Files that exceed the active runtime or GitHub cap are rejected or staged as **pending**, never reported as preserved. GitHub rate-limit, conflict, authentication, branch-policy, and network failures also do not produce a success result. The exact bytes and a manifest are staged under `ARCHIVE_DIR/github-pending/`; authorized operators can inspect `/api/admin/storage/pending`, review rights, and request retry at `/api/admin/storage/retry-pending`. Configure persistent `ARCHIVE_DIR` if pending uploads must survive a restart. Retries do not bypass GitHub limits.

One Git data commit adds the unchanged original, its JSON metadata sidecar, and the searchable index together. Records use generated IDs such as `HA-2026-000001`; original filenames are metadata only and never form storage paths. The root `Human Info/` layout stores files under the selected category, beside a `.metadata.json` sidecar. `index/archive-index.json` is the portable catalog; `index/categories.json` defines categories. File types map automatically to images, audio, video, documents, datasets, software, or `other`; contributors can also choose a more specific knowledge category.

Unsupported preview formats are accepted as opaque files and can be downloaded without execution or extraction. ZIP contents are never unpacked, so archive bombs are not expanded by the application. Signature sniffing avoids asserting image/PDF preview types solely from an extension; unknown or mismatched data uses `application/octet-stream`. Text previews are rendered as escaped text. HTML, JavaScript, SVG, and WebAssembly are never executed as uploaded pages; active formats use attachment disposition where applicable, with `nosniff` and restrictive CSP.

Public redistribution is disabled unless the uploader explicitly confirms their authority and chooses a supported declaration (`Public domain`, `CC BY`, `CC BY-SA`, or `CC BY-NC`). An empty/unrecognized declaration or `All rights reserved` is staged in a private local review queue and does not enter the public index. Operator review is an operational check, not legal advice or proof of ownership. Reports and removal requests are reviewed through the administrative workflow; administrator quarantine disables public access while retaining bytes for review. Creator, source, owner, and attribution are never inferred when not provided.

Public routes are `/archive/:id`, `/archive/:id/original`, `/archive/:id/download`, and `/archive/:id/metadata`; compatibility `/api/archive/:id/...` routes remain. GitHub repository bytes are proxied only after the public-rights gate. Visitors do not need GitHub accounts. Search uses the persisted index and supports filename, ID, title, description, category, extension, creator, source, tags, and date fields.

GitHub is an initial host, not an archival guarantee. API quotas, repository size, individual-file policies, commit-history growth, bandwidth, repository access, and GitHub policy can change. The application commits each upload as a small, bounded transaction; it does not push uncontrolled multi-thousand-file batches. Use separate export and backup custody for durable preservation. No 200-year or perpetual-storage claim is made. The GitHub API integration is exercised against a local mock in tests; configure the variables above to enable it in a deployment. No live GitHub storage write is claimed by the test suite.

## Optional community computing

Participation is opt-in and is never required to browse, search, upload, or download. The `/community-computing` page explains the current task and consent controls. A browser Web Worker may calculate SHA-256 for a single existing public archive object no larger than 256 KiB. The server independently streams and hashes the stored object before accepting a matching result. Leases expire after five minutes; released or expired tasks can be retried. Reports store task/object IDs, hashes, outcome, and time—not a browser ID, IP address, or participant count. Claim endpoints have an in-memory IP rate limit; this is abuse throttling, not retained participant identity.

The browser stores consent, pause choice, and a 1 MiB or 5 MiB-per-UTC-day download allowance in local storage. The worker allows at least 30 seconds between tasks, and page scheduling pauses for a hidden tab, offline status, data-saver mode, input pending where supported, or low battery when the Battery API happens to be available. Battery readings remain local. Web pages cannot enforce an exact CPU percentage or reliably detect thermal state; no such capability is claimed. Stop/withdraw controls terminate the browser worker. This task checks integrity only: it does not create extra storage copies, deduplicate records, process general metadata, or promise backups or permanence.

Task and result state is JSON in `ARCHIVE_DIR` (`community-tasks.json`, `community-results.json`) alongside existing archive objects. Configure `ARCHIVE_DIR` to a durable mounted volume and back it up operationally. The default local filesystem may be ephemeral in hosted deployments. The dashboard says whether persistence was explicitly configured; that setting is not proof that a volume provider actually retains data.

## License-aware software catalog

`/software-library` displays records actually persisted in `ARCHIVE_DIR/software/software-index.json`. GitHub discovery is disabled by default. To enable an operator-requested incremental page, set `GITHUB_DISCOVERY_ENABLED=1`, configure `ARCHIVE_DIR`, set `ADMIN_SECRET`, and send authenticated `POST /api/software/discover` with `x-admin-key`. Scheduled discovery requires the same setting and a configured persistent volume; `GITHUB_DISCOVERY_INTERVAL_MS` controls the interval (minimum one minute, default one hour). `GITHUB_TOKEN` may be set for higher GitHub API limits. Query slices cover selected languages and freshness windows; GitHub Search limits each query to 1,000 results. This is not exhaustive/global discovery.

Metadata cataloguing is separate from source redistribution. Missing, unclear, or unrecognized licenses are metadata-only/review-required. An allowlisted primary SPDX license is a technical gate, not a legal determination; third-party dependency licenses are not presumed covered. A source snapshot is pinned to an immutable commit and capped at 25 MiB by default (`REPOSITORY_ARCHIVE_MAX_BYTES`). It is not publicly downloadable unless a locally installed ClamAV scanner reports it clean; absent scanner or scanner errors quarantine the snapshot. Repository code, build systems, package managers, and binaries are never executed. Full Git history and independent mirror backups are not provided by this subsystem.

## Expanding number archive

The number project begins with verified integer ranges through 10,000. When every task in the current queue is completed, the server adds the next 500-number interval and persists the task and next-range cursor in `math-tasks.json` and `math-range.json`. This is an open-ended, incrementally generated sequence of finite tasks, up to JavaScript's safe-integer limit—not a claim that a computer can calculate infinitely many values. Verified records are saved in `math-discoveries.json` and browsable at `/number-browse`.

Browser computation is disabled until a visitor presses Start and confirms the permission dialog. The worker targets 30% of one logical CPU while the tab is visible; this is a best-effort CPU duty cycle, not 30% of total device power. Visitors can stop at any time.
