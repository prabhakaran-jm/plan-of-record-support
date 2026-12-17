# Plan of Record — Privacy Policy

**Effective date:** 17 December 2026  
**Developer:** Prabhakaran Jayaraman Masani (individual developer)  
**App:** Plan of Record, an Atlassian Forge app for Jira  
**Support and privacy contact:** [Plan of Record Support](https://github.com/prabhakaran-jm/plan-of-record-support/issues/new) (public issue tracker; do not post personal or confidential information)

## Purpose

Plan of Record helps Jira users compare a proposed infrastructure change contract with a reduced Terraform plan report. It supports a draft contract, approval by a different Jira user, synthetic demonstration scenarios and optional authenticated GitHub Actions evidence.

## Information processed and stored

Depending on what you use, the app stores the Jira issue ID; permitted Terraform resource addresses; whether destructive operations are allowed; contract status, revision and timestamps; Jira account IDs for the draft author, editor and approver; the provisionally approved plan fingerprint; and approval status.

If configured to receive CI evidence, the app also stores the reported plan fingerprint and reduced resource-change summary, outcome and findings, GitHub repository/workflow/commit/run identifiers, token identifier and envelope digest, and timestamps. This information may contain technical details about your infrastructure, so use non-sensitive test data when evaluating the app.

The app does **not** receive or store the binary Terraform plan through its Forge evidence endpoint. A CI PASS is an authenticated report from a pinned workflow, not independent verification of the binary plan by Forge.

## How the information is used

The app uses this information to save and display change contracts, enforce a separate-user provisional approval, compare incoming reported plan evidence with the approval binding, detect duplicate/replayed evidence and display evidence outcomes in Jira.

## Storage, access and sharing

App records are stored using Atlassian Forge hosted storage, in the context of the Jira installation. The app's declared permissions are `storage:app` and `read:jira-work`. The Forge application declares no external fetch or remote egress.

Users with applicable Jira access may see the issue-panel information. The developer may have platform-level administrative access needed to operate and troubleshoot the app, subject to Atlassian's controls. Where configured, GitHub Actions submits limited CI evidence to the app's Forge endpoint. No sale of app data is intended.

## Retention and deletion

The app's current version does not offer a user-facing automatic retention schedule or self-service export/deletion control for stored contracts, approvals and evidence. Data handling on uninstall and platform-level deletion is governed in part by Atlassian Forge's storage and retention mechanisms. Contact the developer about an access or deletion request; do not share account IDs, evidence or other private data in a public GitHub issue.

## Security and limitations

The app checks signed GitHub OIDC claims against configured producer restrictions when authenticated evidence is enabled. Fresh installations without producer configuration cannot receive a verified CI PASS. Human fingerprint approval is explicitly PROVISIONAL and is never upgraded to trusted approval merely because CI reports PASS.

Do not put secrets, personal information or sensitive infrastructure data in Jira change-contract fields or public support requests.

## Your requests and updates

For questions about this policy, data access or removal, start with the [support repository](https://github.com/prabhakaran-jm/plan-of-record-support). Use the public issue tracker only for non-sensitive questions. For sensitive matters, request a private contact channel without posting personal data in the issue.

This policy may be updated as the application changes. Updates will be published in this repository.
