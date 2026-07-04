---
tags: [feature, phase-1]
status: draft
phase: 1
created: 2026-06-14
---

# Artifact

## Short Overview

An Artifact is an LLM-generated file derived from one or more assets. It is produced during the rule extraction pipeline and stored in the workspace `artifacts/` directory. Artifacts serve as intermediate representations that the extraction agent works from, and can be cited as a source on a rule.

## Goal

Provide a persisted, auditable intermediate output from the LLM — primarily structured summaries of assets — that reduces context window pressure on the main extraction agent and gives the lecturer visibility into what the LLM "understood" from an asset.

## Core Implementation

### Storage

- Written to disk by the [[spec-rule-extraction-agent]] Stage 1 (Summarizer Agent) via `write_artifact()` tool
- Stored under the workspace `artifacts/` directory:
  ```
  /var/app/workspaces/{workspace_id}/artifacts/<filename>
  ```
- A DB record is created per artifact with: filename, workspace reference, source asset reference, creation timestamp
- Persisted for the lifetime of the workspace — not deleted after processing

### Usage

- Can be a source reference on a [[spec-rule]] (type: `artifact`) alongside or instead of the raw asset
- Readable by the Stage 2 Extraction Agent via `read_artifact()` tool

### Typical Artifact Types

- `summary.md` — structured outline extracted from an asset (most common)
- Additional derived files if the LLM determines a further simplified version is needed

## Related Features

- [[spec-asset]] — artifacts are derived from assets
- [[spec-rule]] — artifacts can be cited as a rule source
- [[spec-rule-extraction-agent]] — produces artifacts during Stage 1 and consumes them in Stage 2
- [[spec-workspace]] — artifacts are scoped to a workspace directory

## Provenance

Formalized by Open Design from candidate 1a8a11e8-aaed-4927-9643-3621b26b5444.
