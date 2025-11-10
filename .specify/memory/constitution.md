<!--
Sync Impact Report:
- Version change: 1.0.0 → 1.1.0
- Modified principles:
  - All principles rephrased for clarity.
- Added sections:
  - Purpose
- Removed sections:
  - None
- Templates requiring updates:
  - ⚠ pending: .specify/templates/plan-template.md
- Follow-up TODOs:
  - TODO(RATIFICATION_DATE): Specify the date when the constitution is formally adopted.
-->
# Calculator Constitution

## Purpose

This document outlines the core principles and standards for the Calculator project. It ensures that we build a high-quality, reliable, and maintainable application.

## Core Principles

### I. **Correctness First**
Our calculator must be accurate. All calculations are checked with tests to ensure they are correct.

### II. **Simple and Clear to Use**
The calculator should be easy to use, with a straightforward command-line interface.

### III. **Easy to Extend**
We design the calculator so that new features and operations can be added without rewriting everything.

### IV. **Stateless Operations**
Each calculation is independent. The calculator doesn't remember previous operations.

### V. **Test Everything**
Every new feature or bug fix must have tests to prove it works and doesn't break anything else.

### VI. **Helpful Error Messages**
If something goes wrong, the calculator should give a clear message to help the user.

## Development Workflow

- **Quality First**: We focus on writing clean, high-quality code.
- **Collaboration**: All code changes are reviewed by at least one other person before they are included.
- **Test-Driven**: We write tests for new features before we write the code for the feature itself.

## Versioning

We use **Semantic Versioning (SemVer)**. This means version numbers look like `MAJOR.MINOR.PATCH`. We only make breaking changes in `MAJOR` releases.

## Governance

This constitution is our guide for how we build software. Any changes to this document must be proposed and agreed upon by the project maintainers.

**Version**: 1.1.0 | **Ratified**: TODO(RATIFICATION_DATE): Specify the date when the constitution is formally adopted. | **Last Amended**: 2025-11-10
