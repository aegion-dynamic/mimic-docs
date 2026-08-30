# MIMIC Governance

This document outlines the governance model for the MIMIC project, stewarded by Aegion Dynamic.

## Project Roles

### 1. Maintainers
Maintainers are the primary stewards of the project. They have commit access to the repositories and are responsible for guiding the project's direction, reviewing PRs, and fostering the community.

**Current Maintainers:**
- [@Karthik-Sarvan](https://github.com/Karthik-Sarvan) (Aegion Dynamic)

**Becoming a Maintainer:**
Maintainer status is granted to active contributors who have demonstrated a sustained commitment to the project, typically marked by:
- 5+ merged PRs over at least 3 months.
- At least one accepted RFC.
- A track record of helping other users in discussions or issues.
- Vouched for by an existing maintainer.

### 2. Reviewers
Reviewers are trusted contributors who have deep knowledge in specific areas (e.g., firmware, hardware, documentation) and are empowered to approve Pull Requests, though they may not have final merge rights.

**Becoming a Reviewer:**
Contributors with 3+ merged PRs in a specific domain can be invited by maintainers to become reviewers.

### 3. Contributors
Anyone who submits a patch, bug report, or documentation update. All contributors are credited by name.

## Decision Making

### Day-to-Day Operations
Bug fixes, documentation improvements, and minor features are handled through standard GitHub Pull Requests. Maintainers have the authority to merge these changes once tests pass and reviews are approved.

### Significant Changes (The RFC Process)
For any change that affects:
- The public API of the Python Bridge
- The hardware interface or pinout of the MCU
- Significant architectural shifts in the firmware
- Adding new core communication protocols

An **RFC (Request for Comments)** is required.

1.  **Draft:** A contributor copies `rfcs/0000-template.md`, fills it out, and opens a Pull Request against the `rfcs/` directory.
2.  **Discuss:** The community discusses the proposal in the PR comments.
3.  **Decide:** Maintainers will merge the RFC once consensus is reached. Merging an RFC signifies agreement on the *design*, not necessarily the *code*. Implementation can proceed.

*Aegion Dynamic retains ultimate decision-making authority over the project's direction to ensure alignment with the overarching simulation ecosystem strategy, but exercises this through public RFCs.*

## Code of Conduct Enforcement
Enforcement of the Code of Conduct is handled by the maintainers. See `CODE_OF_CONDUCT.md` for details.
