# NEXUS Files — Feasibility Boundary

Status: FEASIBILITY / PROOF-OF-CONCEPT ONLY

This repository is the Android client layer. It is not the Nextcloud server and it must not be treated as an evidence, policy, decision, or approval authority.

## Intended role

NEXUS Files may act as an optional private file-workspace client for controlled file access and synchronization against an approved Nextcloud server.

It may support:

- customer/application workspace folders;
- source-document upload and retrieval;
- working-document storage;
- generated-report file access;
- controlled mobile synchronization.

It must not itself determine whether a file is canonical, verified evidence, policy compliant, approved, or final.

## Governance boundary

A file arriving in Nextcloud remains a file. Any promotion into governed evidence or another authoritative NEXUS record must pass through the relevant NEXUS governance path.

Suggested flow:

Nextcloud file -> Document Intelligence -> evidence proposal -> Evidence & Provenance -> governed evidence

## Android fork rule

Do not substantially rebrand or modify the Nextcloud Android codebase until the target server architecture is proven. The upstream application is large and mature; premature package-wide changes would increase maintenance and security risk.

## Termux server gate

A same-device Nextcloud server on Android/Termux may be used only as a development proof-of-concept until all of the following are demonstrated:

1. required PHP version and modules are present;
2. a supported database backend is available;
3. file sync works reliably from the Android client;
4. storage persists across restart;
5. server warnings are understood and resolved where material;
6. secrets and credentials are not committed to this public repository;
7. the deployment is not used for sensitive or production information.

SQLite may be acceptable for a short-lived connectivity spike but is not the intended production database for a syncing file service.

## Current decision

KEEP the Android fork.

Do not merge it with TeamPad.

Do not classify it as a NEXUS engine.

Proceed next with a local server feasibility audit before any Android-client customization.
