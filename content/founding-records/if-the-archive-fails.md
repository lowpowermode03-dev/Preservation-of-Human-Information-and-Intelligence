---
id: if-the-archive-fails
title: If the Archive Fails
number: 15
category: Recovery and continuity
published: 2026-12-20
revised: 2026-12-20
version: 1.0
author: The Human Archive project; no individual author is named in this edition
language: en
related: succession-letter, archive-is-not-its-host, digital-preservation-independence, preservation-charter
revision_history: 1.0|2026-12-20|First public edition
---

# If the Archive Fails

Failure is possible. A website may vanish while its data survives; a storage volume may fail while a mirror remains; a domain may expire; a repository may become unavailable; software may stop building; or every known copy may be damaged. This document is a recovery procedure, not a claim that a verified independent backup currently exists. Before relying on it, maintainers should test it against a real backup and publish the test result.

## If the website or host disappears

1. Locate the most recent complete export held outside the failed provider. Do not assume the live host contains the only copy.
2. Obtain the source code from an independent repository clone. Verify its commit or release using available signatures and hashes; if provenance cannot be established, treat the code as untrusted and inspect it before deployment.
3. Provision a clean, supported server or a trusted institutional environment. Do not restore old secrets into a compromised host.
4. Restore the complete archive data directory, including original objects, metadata index, reports where retention is lawful, settings, and mathematical-task records. Preserve the source backup read-only.
5. Run the inventory and checksum-verification tools. Compare record counts, total bytes, and manifests with the backup's recorded values. Record missing, corrupt, or deliberately excluded items.
6. Test representative image, audio, video, document, code, and unknown-format files; check direct URLs, downloads, metadata, and byte-range media delivery.
7. Publish a recovery notice describing the date, source copy, software version, verification results, gaps, and new contact route.

## If the domain expires

Restore the service under a domain controlled by successors, then publish a signed or otherwise independently verifiable redirect notice wherever control remains. Update portable manifests and repository documentation. Keep old identifiers resolvable when lawful and technically possible. Do not imply that a new domain is the original unless the chain of custody is documented.

## If a storage provider closes

Use the latest independent copy, not an unverified snapshot from the same account. Copy data to a different administrative provider or self-hosted system. Verify each binary against its SHA-256 digest and compare the metadata index. Preserve timestamps and provenance separately from filesystem modification times. Retain the source copy until the migration is accepted.

## If the original repository disappears

Search for independent clones, release archives, institutional deposits, and published source bundles. Compare their histories and checksums. If code cannot be authenticated, rebuild from a reviewed copy and clearly document the uncertainty. Keep data exports independent of software so the collection is not lost with one code host.

## If files are corrupt

Quarantine the damaged copy from being presented as verified. Compare independent replicas and manifests. Restore only from a matching copy; never silently repair bytes and keep the same checksum. If no intact copy exists, preserve the damaged object as evidence if lawful, mark the loss, and record all recovery attempts.

## If software is obsolete

Preserve the old source and its dependencies as documentation. Reimplement the interface or storage adapter in a maintained environment, then migrate through an explicit, tested process. Keep original objects unchanged and publish the conversion method for any access derivatives. A readable export is more important than preserving the exact old interface.

## If the creator is gone

Use the public source, this succession guidance, licenses, and custody agreements. Do not wait for personal approval that cannot be obtained. Convene available maintainers, record authority and decisions, rotate credentials, and contact independent copy holders. Do not publish private keys or personal records in an attempt to prove continuity.

## If every copy is lost

State that loss plainly. Preserve any surviving manifests, checksums, repository history, and evidence of what once existed. Ask libraries, contributors, and institutions whether independent copies remain. Rebuild only from verifiable material and label uncertain reconstructions. A truthful account of a loss is part of the historical record.

For every recovery, save the incident timeline, source inventories, commands or migration tools used, verification output, unresolved failures, and names of responsible organizations when they consent to be named. Test the procedure before an emergency. A recovery plan that has never been rehearsed is a hypothesis, not a guarantee.
