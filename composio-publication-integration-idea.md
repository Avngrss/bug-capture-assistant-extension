# Bug Capture Assistant: AI-Assisted Publication Integrations

## Idea status

**Status:** Post-MVP product direction / architecture proposal  
**Primary candidate:** Composio as the integration and managed-authentication layer  
**First suggested destination:** GitHub Issues  
**Decision required:** Validate whether Composio provides enough value compared with direct provider integrations

---

## 1. Product idea

Bug Capture Assistant should not stop at collecting evidence or generating a prompt. It can guide a user through the complete path from a detected problem to a reviewed and published bug report.

The proposed end-to-end workflow is:

1. **Capture** — collect browser actions, screenshots, console errors, failed network requests, environment details, and other evidence.
2. **Scope** — let the user mark the issue and define which captured events belong to the bug.
3. **Stop / Summary** — stop collection and produce a stable session summary.
4. **Build report** — use the selected scope and evidence to generate a structured bug report.
5. **Review** — let the user review the content, evidence, privacy redactions, and destination fields.
6. **Publish** — create an issue in GitHub, Linear, or Jira and optionally send its link to Slack.

The current local-first pipeline remains the product foundation:

> Capture → Evidence → Stop/Summary → Review → Prompt

The proposed extension adds an optional final stage:

> Capture → Evidence → Stop/Summary → Review → Prompt/Report → Publish

Composio is considered for the **Publish** stage, not for deciding what constitutes a bug or what evidence is sufficient.

---

## 2. Why this direction fits Bug Capture Assistant

The central value of Bug Capture Assistant remains:

- controlled session capture;
- explicit bug boundaries through **Mark issue** and report scope;
- relevant, traceable evidence;
- local and transparent processing;
- privacy and redaction controls;
- provider-independent, AI-ready report generation;
- user review before consequential actions.

Publication integrations would close the final operational gap. Instead of copying a generated report manually, the user could review it and create the work item directly in the team's system.

This produces a stronger product proposition:

> Bug Capture Assistant does not merely record a session or generate text. It takes a user from an observed problem to a reviewed, evidence-backed, and published bug report.

The integration layer must not replace the product's core reasoning. It should deliver an already prepared and approved result.

---

## 3. Role of Composio

Composio can be evaluated as an infrastructure layer between Bug Capture Assistant and external systems such as:

- GitHub Issues;
- Linear;
- Jira;
- Slack;
- potentially Microsoft Teams or other destinations later.

Its expected responsibilities are:

- user connection and OAuth flows;
- credential and token lifecycle management;
- access to provider-specific actions or tools;
- execution of external API calls;
- normalization of integration errors;
- returning the created issue ID and URL;
- supporting additional destinations without building every authentication flow from scratch.

Composio must **not** decide:

- whether the captured behavior is a bug;
- what belongs to the report scope;
- whether evidence is sufficient;
- whether sensitive data is safe to publish;
- which issue fields are semantically correct;
- whether the report should be published without user confirmation.

In this architecture, Composio provides the ability to execute an external action. Bug Capture Assistant determines whether that action is allowed and what approved payload may be sent.

---

## 4. Product flow

### 4.1 Capture and scope

The extension collects evidence according to the existing session model. The user marks the relevant issue and selects the report scope.

Possible evidence includes:

- selected user actions;
- screenshots;
- console errors;
- failed or suspicious fetch/XHR requests;
- URL and page context;
- browser and environment information;
- timestamps;
- user notes;
- expected and excluded issues.

### 4.2 Report generation

The application generates a structured report from the selected scope. AI may help transform evidence into:

- a concise title;
- reproduction steps;
- actual result;
- expected result;
- environment details;
- technical observations;
- relevant evidence references.

AI-generated content remains a proposal until the user reviews it.

### 4.3 Review

Before publishing, the user sees the exact report and evidence that will leave the local application boundary.

The review must cover:

- destination;
- project, repository, or team;
- issue type;
- title and description;
- priority, labels, and assignee where supported;
- selected attachments;
- privacy and redaction warnings;
- any unsupported or provider-specific fields.

### 4.4 Publish

After explicit confirmation, Bug Capture Assistant sends a stable publication payload through its backend and integration gateway. The provider creates the issue and returns its external identifier and URL.

After success, the UI may offer:

- **Open issue**;
- **Copy link**;
- **Send link to Slack**;
- **View publication details**.

---

## 5. Proposed UI direction

The final result screen could offer several independent actions:

- **Copy prompt**;
- **Copy bug report**;
- **Export JSON**;
- **Create GitHub issue**;
- **Create Linear issue**;
- **Create Jira issue**;
- **Send summary or issue link to Slack**.

Publication should use a dedicated **Review & Publish** screen rather than a single immediate button.

### Review & Publish sections

#### Destination

- Provider: GitHub, Linear, Jira;
- Connected account;
- Repository, team, or project.

#### Issue fields

- Issue type;
- Title;
- Description;
- Priority;
- Labels;
- Assignee;
- Provider-specific required fields.

#### Evidence

- Screenshot selection;
- Selected actions;
- Console errors;
- Network failures;
- Environment details;
- Optional JSON session report.

#### Privacy review

- Redacted URL parameters;
- Removed authorization headers;
- Masked emails or configured personal data;
- Excluded input values;
- Detected secret or PII warnings;
- Confirmation that the selected artifacts are safe to publish.

#### Confirmation

The final action should clearly name the consequence, for example:

- **Create GitHub issue**;
- **Create Jira bug**;
- **Create Linear issue**.

The first release should not automatically publish after capture or report generation.

---

## 6. Publication snapshot

Bug Capture Assistant should not send a live, mutable capture session directly to an integration provider. Before publication, it should create an immutable snapshot containing exactly what the user reviewed.

```typescript
type PublishDestination = "github" | "linear" | "jira";

type PublishSnapshot = {
  reportId: string;
  reportVersion: number;
  sessionId: string;
  createdAt: string;
  destination: PublishDestination;
  destinationTarget: {
    accountId: string;
    projectId?: string;
    repositoryId?: string;
    teamId?: string;
  };
  issue: {
    type?: string;
    title: string;
    description: string;
    priority?: string;
    labels?: string[];
    assigneeId?: string;
  };
  evidence: {
    screenshots: EvidenceFile[];
    selectedActions: CapturedAction[];
    consoleErrors: ConsoleError[];
    networkIssues: NetworkIssue[];
    environment: EnvironmentDetails;
    sessionReport?: EvidenceFile;
  };
  privacyReview: {
    redactionApplied: boolean;
    warnings: string[];
    confirmedByUser: boolean;
  };
  approval: {
    approvedByUser: boolean;
    approvedAt: string;
  };
};
```

Once confirmed, this snapshot must not silently change because new events appeared in the capture session or AI regenerated part of the description.

If the user edits the report after confirmation, the application should create a new report version and require review again.

---

## 7. Architecture boundary

Composio should not run directly inside a content script. Sensitive integration execution should be placed behind an application-controlled backend.

Recommended boundary:

```text
Browser extension
  -> approved PublishSnapshot
Bug Capture backend
  -> validated CreateIssueCommand
IntegrationGateway
  -> Composio adapter
Composio
  -> GitHub / Linear / Jira / Slack
```

The backend should be responsible for:

- authenticating the Bug Capture Assistant user;
- validating the publication snapshot;
- verifying explicit approval;
- checking allowed destinations and actions;
- enforcing attachment limits;
- applying idempotency;
- storing an audit record;
- invoking the integration adapter;
- returning a normalized result.

This keeps provider credentials and consequential tool execution outside the browser extension.

---

## 8. Provider-independent integration contract

The internal product model should not depend directly on Composio tool names or Jira/GitHub/Linear request formats.

```typescript
type CreateIssueCommand = {
  idempotencyKey: string;
  userId: string;
  reportId: string;
  reportVersion: number;
  destination: PublishDestination;
  target: {
    accountId: string;
    projectId?: string;
    repositoryId?: string;
    teamId?: string;
  };
  issue: {
    type?: string;
    title: string;
    body: string;
    priority?: string;
    labels?: string[];
    assigneeId?: string;
  };
  attachments: PublicationAttachment[];
};

type CreateIssueResult = {
  provider: PublishDestination;
  externalIssueId: string;
  externalIssueUrl: string;
  createdAt: string;
};
```

Suggested abstraction:

```typescript
interface IntegrationGateway {
  createIssue(command: CreateIssueCommand): Promise<CreateIssueResult>;
}
```

The initial implementation may be:

```text
CreateIssueCommand
  -> ComposioIntegrationGateway
  -> provider-specific mapper
  -> Composio action
```

This boundary makes it possible to replace Composio with direct provider APIs later without rewriting capture, scope, report generation, or review logic.

---

## 9. Required safety and control mechanisms

### 9.1 Explicit approval

Publishing must require a deliberate user action after reviewing the final snapshot.

The initial policy should be:

> Review → Confirm publication → Execute

No background agent should create a ticket merely because a session stopped or a report was generated.

### 9.2 Least privilege

Only the required provider actions should be available. For the first GitHub integration, the system may need permission to read available repositories and create an issue. It should not receive unrelated destructive capabilities such as deleting repositories, changing settings, or closing arbitrary issues.

### 9.3 Fail-closed publication

Publication must be blocked if:

- the privacy review is incomplete;
- the report was changed after approval;
- required destination fields are missing;
- the connected account is unavailable;
- the selected project or repository is no longer accessible;
- a required attachment cannot be loaded;
- redaction validation fails;
- the destination mapping is invalid;
- the backend cannot verify the snapshot version;
- the integration result is ambiguous.

The application should preserve the report and show a recoverable error. It must not pretend that the issue was created.

### 9.4 Idempotency

A retry or double click must not create duplicate issues.

A possible key is:

```text
userId + reportId + reportVersion + destination + targetId
```

The backend should store publication attempts and return the existing successful result when the same approved command is repeated.

### 9.5 Audit trail

```typescript
type PublishAuditRecord = {
  reportId: string;
  reportVersion: number;
  sessionId: string;
  snapshotHash: string;
  userId: string;
  provider: PublishDestination;
  action: "create_issue";
  requestedAt: string;
  completedAt?: string;
  status: "requested" | "succeeded" | "failed" | "unknown";
  externalIssueId?: string;
  externalIssueUrl?: string;
  errorCode?: string;
};
```

The audit record should establish what was approved, what was sent, whether the provider accepted it, and which external object resulted from the action.

### 9.6 Unknown outcome handling

A timeout does not always prove that the provider failed to create the issue. If the external outcome cannot be established, the attempt should be marked as `unknown`, not immediately retried as a fresh creation.

The system should first reconcile the original request using the idempotency record, provider response metadata, or a controlled lookup.

---

## 10. Suggested integration MVP

Do not begin with GitHub, Linear, Jira, and Slack simultaneously.

### First destination: GitHub Issues

GitHub Issues is a practical first integration because its core model is relatively small:

- connected GitHub account;
- selected repository;
- title;
- Markdown body;
- labels;
- assignee where permitted;
- returned issue number and URL.

### MVP scope

1. User connects a GitHub account.
2. User selects an allowed repository.
3. Bug Capture Assistant creates a publication snapshot.
4. User reviews title, body, labels, and selected evidence.
5. User confirms publication.
6. Backend validates the snapshot and approval.
7. Integration gateway creates the GitHub issue through Composio.
8. The result stores the issue number and URL.
9. Repeated submission of the same version does not create a duplicate.
10. The user can open or copy the issue link.

### Excluded from the first integration MVP

- automatic creation without review;
- Jira and Linear;
- Slack notification;
- automatic assignment based on AI inference;
- automatic priority selection without confirmation;
- bidirectional issue synchronization;
- issue updates after initial publication;
- autonomous comments or status transitions;
- broad provider tool access.

### Suggested expansion order

1. GitHub Issues;
2. Linear;
3. Jira;
4. Slack notification with the created issue link;
5. optional Microsoft Teams notification;
6. only then consider updates, comments, or synchronization.

---

## 11. Where AI belongs

AI can help convert selected evidence into a useful report, but it should operate before the publication boundary.

Appropriate AI responsibilities:

- propose a concise title;
- organize reproduction steps from selected actions;
- summarize actual behavior;
- formulate expected behavior from user-provided context;
- select potentially relevant technical evidence for review;
- detect possible secrets or irrelevant noise;
- explain why particular evidence is included;
- map an approved report to a provider-specific preview.

Actions that should remain explicitly controlled:

- deciding that an observed behavior is definitely a product defect;
- inventing missing expected behavior;
- selecting a destination project without a configured basis;
- assigning a person based on guesswork;
- publishing without review;
- changing an already approved report during execution;
- retrying an ambiguous external operation as a new request.

The intended human-in-the-loop boundary is not approval of every technical mapping step. The user should participate where meaning, scope, privacy, responsibility, or an external consequence changes.

---

## 12. Why Composio should remain replaceable

Composio may reduce integration and authentication work, especially while validating the product direction. However, it introduces an external dependency, cost, provider-specific behavior, and another operational boundary.

The architecture should allow three future options:

1. continue using Composio for all supported providers;
2. use Composio for some providers and direct adapters for others;
3. replace Composio entirely with direct GitHub, Linear, Jira, or Slack integrations.

This is why the internal `IntegrationGateway`, publication snapshot, provider-independent command, audit model, and approval rules should belong to Bug Capture Assistant rather than to the Composio adapter.

---

## 13. Questions to validate with Claude and during technical research

### Product validation

- Does direct ticket creation solve a frequent enough user problem to justify backend and authentication complexity?
- Is publication a paid feature, a local/self-hosted feature, or part of the core product?
- Which destination has the highest value for the first real users: GitHub Issues, Linear, or Jira?
- Should users be able to publish only final reports, or also export provider-ready drafts?
- Does Slack add meaningful value beyond copying the created issue link?

### Composio fit

- Does Composio support every required action and authentication mode for GitHub Issues, Linear, Jira, and Slack?
- Can available actions be restricted to a small allowlist per connected account and per user?
- How are OAuth credentials stored, isolated, refreshed, revoked, and deleted?
- Can multiple provider accounts be connected safely for one Bug Capture Assistant user?
- How are tool schemas and breaking changes versioned?
- What are the execution limits, attachment limits, rate limits, retries, and timeout semantics?
- Does Composio expose enough provider response metadata to implement reliable idempotency and reconciliation?
- How are audit logs provided, and what must Bug Capture Assistant store independently?
- What data is retained by Composio, for how long, and in which regions?
- Can Composio be used from an application backend without exposing credentials or broad tool access to the browser or model?
- What is the pricing model for connected users, actions, tool calls, or MCP sessions?
- How difficult would migration to direct APIs be after the product gains users?

### Architecture and security

- Should the first version use a hosted backend, a self-hosted service, or both?
- How should publication snapshots and their hashes be generated and stored?
- How should attachments be uploaded without keeping captured evidence longer than necessary?
- Which secret/PII detection rules must run before data leaves the extension?
- How should an `unknown` provider outcome be reconciled without creating duplicates?
- What information is safe to include in application audit logs?
- How should account disconnection affect pending reports and previous audit records?
- What is the minimum permission set for the GitHub integration MVP?

### Build-versus-buy comparison

Compare at least these options:

1. Composio-managed integrations;
2. direct GitHub App or GitHub OAuth integration for the first MVP;
3. a provider-neutral internal gateway with Composio as the first adapter;
4. no direct publishing, retaining export and copy workflows only.

The comparison should cover:

- implementation time;
- backend requirements;
- OAuth and token lifecycle burden;
- security and privacy;
- provider coverage;
- reliability and observability;
- vendor lock-in;
- recurring cost;
- self-hosting constraints;
- migration path.

---

## 14. Proposed roadmap placement

### Current MVP foundation

- session management;
- action and technical evidence capture;
- screenshots;
- Mark issue and report scope;
- Stop/Summary;
- privacy and redaction;
- expected/excluded issues;
- JSON export/import;
- Prompt Builder;
- manual regression coverage.

### Post-MVP: Publication integrations

1. Define `PublishSnapshot` and report versioning.
2. Define privacy review and final approval behavior.
3. Introduce `IntegrationGateway` and normalized commands/results.
4. Add a backend boundary for authenticated external actions.
5. Evaluate Composio against a direct GitHub integration.
6. Implement GitHub Issues as the first destination.
7. Add audit, idempotency, and unknown-outcome reconciliation.
8. Validate real user value and operational cost.
9. Add Linear or Jira based on demand.
10. Add optional Slack notification after successful publication.

---

## 15. Initial acceptance criteria for a technical spike

A technical spike can be considered successful if it demonstrates all of the following:

- a test user can connect a GitHub account through the selected Composio flow;
- the application can list only the repositories the user is allowed to target;
- only the required GitHub actions are available to the integration path;
- a reviewed `PublishSnapshot` can be mapped to a GitHub issue preview;
- the backend can create one issue in a dedicated test repository;
- the result includes a reliable external issue number and URL;
- repeating the same command does not create another issue;
- a rejected or expired connection fails closed;
- provider errors are converted into stable application error categories;
- the audit record does not contain secrets or unnecessary captured data;
- the browser extension never receives provider access or refresh tokens;
- replacing the Composio adapter would not require changes to capture or report generation logic.

The spike should use a dedicated repository and synthetic evidence only. It should not start with production Jira projects or real captured customer data.

---

## 16. Decision record

### Current working decision

Treat publication integrations as a **post-MVP extension** and preserve the local-first workflow as the product foundation.

Evaluate Composio as the first integration implementation, but keep it behind a provider-independent gateway.

Start with a narrow GitHub Issues spike before committing to Jira, Linear, Slack, or autonomous agent actions.

### Reasoning

- The idea directly extends the existing Bug Capture Assistant workflow.
- It gives AI-generated reports a practical destination without making AI responsible for publication decisions.
- It avoids forcing users to copy and reformat evidence manually.
- It preserves explicit scope, privacy review, and human approval.
- It tests Composio where it provides the clearest value: managed external actions and authentication.
- It prevents the product from becoming a generic integration hub before its core capture and report workflow is stable.

### Non-goal

The goal is not to give an agent unrestricted access to Jira, GitHub, Linear, or Slack.

The goal is to deliver one reviewed, versioned, and approved bug report to one explicitly selected destination with a traceable result.
