---
id: succession-letter
title: The Succession Letter
number: 6
category: Governance and continuity
published: 2026-12-20
revised: 2026-12-20
version: 1.0
author: The Human Archive project; no individual author is named in this edition
language: en
related: creator-is-temporary, if-the-archive-fails, archive-is-not-its-host, preservation-charter
revision_history: 1.0|2026-12-20|First public edition
---

# The Succession Letter

To the people who may maintain this archive after its founders: this letter is a continuity plan in principle, not evidence that a succession body, board, or independent backup network already exists. Future maintainers should turn these recommendations into named, tested arrangements and publish their status without exposing private credentials.

## Transfer the work, not a person's identity

Maintenance should be shared by more than one trusted person or institution. Responsibilities should be written down: who can deploy software, who can administer storage, who reviews legal or safety reports, who can authorize a domain transfer, and who checks that backups restore. Where practical, use separate administrators and independent approval for destructive actions. Do not make a personal email account, phone number, or single password the only route to recovery.

## Leave a rebuildable record

Keep the source code in a public, portable repository under a license that permits continued maintenance. Keep deployment instructions, environment-variable names, data schemas, migration procedures, and recovery steps in the repository. Never publish secrets. Record software versions and known limitations. A maintainer who has never met the original creator should be able to build a test instance from documented steps.

## Make data portable and redundant

Preserve original binaries separately from application releases. Export metadata in documented JSON or other open formats, include checksums and an inventory, and make a complete export possible without the original web interface. Maintain multiple copies under separate administrative control and, where possible, separate geographic and provider control. A backup is not verified until a restoration test has succeeded; record the date, scope, and result of each test.

## Plan succession for control points

Document how domain registration, DNS, hosting, storage, source-code organization, signing keys, and administrator access can be transferred lawfully. Use an organization or a carefully governed shared arrangement where available. Keep a sealed or otherwise secure emergency procedure for secrets and account recovery, managed by trusted successors. Review that procedure periodically and after any provider change.

## Migrate without erasing history

When software, formats, storage, or identifiers change, preserve the old documentation and record the migration: what moved, when, by whom or by which organization, how checksums were checked, and what could not be carried forward. Stable archive identifiers should resolve through redirects or a portable manifest when domains change. Keep original files untouched; derived previews and migrated access copies are separate, documented objects.

## Govern openly

Publish the current maintainer roles, decision process, conflict-of-interest rules, and route for public concerns—only when those arrangements actually exist. Proposed governance should be labeled as proposed. No person should be represented as a successor without consent. Invite independent institutions to hold copies, review recovery procedures, or adopt the project if the original operator becomes unavailable.

If the original creator cannot be reached, do not wait indefinitely for permission that may never come. Follow the published licenses, custody agreements, applicable law, and documented succession procedure. Preserve the evidence of decisions. Put the public interest and the safety of people represented in the archive ahead of personal prestige.

The most useful succession letter is not a promise that nothing will go wrong. It is a set of instructions that lets someone else respond when it does.
