# Changelog

All notable changes will be recorded here.

## Unreleased

- Extended the reviewed OpenAI Agents SDK capture range through 0.19.x after
  public-processor, exporter-replacement, privacy, hostile-input, and offline
  predicate-boundary tests passed on 0.19.4; 0.20 and newer still fail closed.
- Updated Hypothesis to 6.163.0 and refreshed the fully pinned attestation and
  PyPI publishing actions after reviewing their signed upstream commits.

## 0.1.0a4 - launch polish

- Added `reprosieve demo`, a core-only, zero-input synthetic demonstration that
  reduces the package-owned 247-event fixture to 5 events, independently
  verifies 1-minimality, materializes recorded values, exports a standalone
  reproduction, and executes it without network or provider credentials.
- Added create-only `--output-dir` retention and automatic temporary cleanup.
- Corrected the public alpha status, quick start, predicate warning, and
  feedback boundary without changing reducer, capsule, predicate, security,
  capture, application-replay, minimality, or public-format semantics.

## 0.1.0a3 - published

- Made the tag-bound package proof pass an absolute output path so its
  clean-checkout install smoke tests can resolve the candidate artifacts.
- Supersedes the unpublished `v0.1.0a2` candidate, whose release workflow
  stopped before any registry upload.

## 0.1.0a2 - unpublished candidate

- Kept release evidence downloads outside the source checkout so the
  reproducible package proof runs from a clean tree.
- Supersedes the unpublished `v0.1.0a1` candidate, whose release workflow
  stopped before any registry upload.

## 0.1.0a1 - unpublished candidate

- Renamed the unpublished public product, distribution, module, executable,
  capsule suffix, and repository target to ReproSieve / `reprosieve` after the
  final collision check found an active project using RunSieve / `runsieve`.
  Immutable contract-v2 records and `RUNSIEVE_*` evidence protocol variables
  retain their historical identifiers.
- Added public OpenAI Agents SDK trace capture for version 0.18.3.
- Added bounded before-disk redaction and deterministic validated capsules.
- Added constrained recorded-output materialization and strict tri-state/K-of-N predicate trials.
- Added dependency-aware hierarchical reduction and independent 1-minimality verification.
- Added hash-addressed artifacts, standalone issue exports, the 247-event demo, and security gates.
- Delayed capture publication until processor shutdown so multi-trace runs fail closed.
- Preserved declared environment entries in standalone reproductions.
- Hardened offline network audit denial and bounded user regex validation.
- Replaced self-attested generic gates with gate-specific measured command and artifact validation.
- Added commit-bound Linux/macOS clean-room proof bundles for RS-G10.
- Replaced the experimental adapter claim with explicit `materialize`,
  `reproduce-predicate`, and `reduce` commands. Application replay is deferred;
  pre-0.1 `replay` and `minimize` remain warning aliases.
- Allowed only operating-system temporary-directory symlink prefixes and added a reviewed secret-scan baseline.
- Added a corrected unrelated contract-v2 lineage whose immutable terminology
  matches recorded-output materialization and offline predicate reproduction.
- Added an experimental, public-API OpenAI Agents application-replay adapter
  with ordered exact substitution, measured canaries, divergence failures, and
  independently verified synthetic evidence. It remains outside the 0.1
  promise and is not 0.5-ready without permissioned real-case evidence.
- Added a strict permissioned case-study package schema and structural verifier
  while recording all three real-case categories as external blockers.
- Closed capsule and capture time-of-check/time-of-use windows with bounded
  single-open reads; rejected portable case, Unicode, trailing-dot, device-name,
  and archive-member aliases.
- Made reduction reports byte-deterministic, corrected raw stdout/stderr
  digests, hardened Windows process denial and tree termination, and validated
  standalone reproduction resource policies before execution.
- Added replay-session tool ownership, expanded independent divergence evidence,
  and added an exact final-unit minimality oracle.
- Added artifact-bound final evidence, wheel/sdist semantic and installed-flow
  parity, deterministic SPDX and checksum artifacts, exact annotated-tag
  preflight, and a separate OIDC-only PyPI publication job.
- Completed the non-destructive contract-v2 canonical migration, required CI
  and tag protections, independent AI technical review, and public-default
  fresh-clone proof.
- Required explicit authorization before exported capsules execute embedded
  Python; denied `os.exec` as defense in depth.
- Made export, reduction, and verification consume one immutable validated
  capsule snapshot; aligned standalone and package validation; rejected
  undefined archive members and environment-selected temporary symlink roots.
