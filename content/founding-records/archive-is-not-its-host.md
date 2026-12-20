---
id: archive-is-not-its-host
title: The Archive Is Not Its Host
number: 12
category: Technical continuity
published: 2026-12-20
revised: 2026-12-20
version: 1.0
author: The Human Archive project; no individual author is named in this edition
language: en
related: succession-letter, if-the-archive-fails, digital-preservation-independence, preservation-charter
revision_history: 1.0|2026-12-20|First public edition
---

# The Archive Is Not Its Host

A hosting company can carry the archive for a time. It is not the archive. A repository provider, cloud service, domain registrar, storage vendor, and payment processor are all replaceable dependencies. Any one may change its terms, raise its price, suffer an outage, discontinue a product, or close. No provider name is a preservation plan.

The Human Archive should be portable by design. Original files belong in a storage layout documented independently of the website. Metadata should use open, machine-readable formats. Each record should have a stable identifier that is not merely a database row number or a hostname. Checksums should travel with the files. Bulk export should not require the old interface to remain online.

The software should be deployable on ordinary infrastructure with documented configuration. Environment variables, resource needs, security boundaries, and migration steps should be recorded. Provider-specific services should sit behind replaceable adapters wherever practical. A future operator should be able to run the public catalogue from a new host while preserving old URLs through redirects or a portable identifier registry.

Moving providers is not simply copying a directory. A migration should inventory the source, copy data, compare counts and checksums, test representative media and downloads, preserve metadata and report histories, and record exceptions. The migration record should state who authorized the move, when it occurred, which software version was used, and what could not be transferred. Keep a read-only source copy until the new copy has been checked.

No cloud status page can establish that a collection is permanently safe. A single cloud volume may be highly available while remaining a single failure domain. Independent copies need separate credentials and administrative control. Restoration needs to be rehearsed. If a copy has never been restored, call it an untested backup.

The archive's identity is its purpose, its records, their provenance, and the people who choose to maintain them—not a logo on a server rack. Future stewards are free to replace the software, domain, organization name, or delivery method if doing so better serves preservation. They should keep a public chain of custody and explain the transition.

If a provider disappears, the archive should lose a service endpoint, not its memory. That outcome requires preparation before the outage: regular exports, independent copies, clear licenses, and recovery instructions that do not depend on the provider being available.
