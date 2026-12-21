# Public Research Record Governance

**Status:** Proposed for maintainer approval  
**Applies to:** The public `fi-research-lab` repository only

## 1. Purpose

This policy keeps the public research record useful, current, attributable, and auditable while allowing trusted community members to help maintain it. It separates routine curation from decisions that change the meaning, authority, or governance of the research record.

The public lab is independent of the private FI log. This policy grants no access to private FI repositories, accounts, records, credentials, or workflows.

## 2. Roles and authority

### Public participants
Anyone may propose questions, submit research, identify errors, and discuss public material through the repository's enabled public channels. Participation does not grant repository write access.

### Research contributors
Contributors may prepare research, corrections, documentation, and pull requests. They may use their own AI assistants, subject to the project's privacy, disclosure, and verification rules.

### Approved public curators
The project owner may designate trusted contributors as curators. Their delegated responsibilities may include:
- Triage public issues and submissions; apply labels and identify duplicates.
- Check that submissions meet the published intake and research standards.
- Correct broken links, formatting, metadata, and other non-substantive defects.
- Identify stale, superseded, duplicate, spam, or out-of-scope material.
- Prepare or review cleanup pull requests and maintain indexes or status lists.
- Recommend acceptance, rejection, archival, or escalation.

Curators must not silently rewrite, erase, or reclassify substantive findings; change project rules; publish an FI-endorsed conclusion; alter repository security settings; or access private FI material.

### Private FI administrator / repository owner
The owner retains final authority over:
- Appointment, scope, and removal of curator privileges.
- Project rules, contribution terms, licensing, and governance.
- Acceptance of substantive research findings and disputed conclusions.
- Removal or archival of substantive research where context, attribution, or the audit trail may be affected.
- Public statements that claim to represent FI or its official conclusions.
- Repository permissions, security settings, and any connection to external systems.

## 3. Weekly curation cycle

A weekly curation pass is intended for operational maintenance. An approved curator may coordinate this pass and prepare routine changes.

The weekly checklist:
1. Review new issues, discussions, and pull requests.
2. Label submissions by project, status, and review need.
3. Identify spam, duplicates, broken links, incomplete metadata, and out-of-scope material.
4. Correct routine formatting and navigation problems.
5. Move clearly obsolete or superseded material to an archive only where the change preserves the original record, attribution, reason, and links.
6. Escalate disputed, sensitive, substantive, or potentially misleading content to the owner.
7. Publish a short weekly curation note listing changes, unresolved items, and escalations.

Routine cleanup must be proposed through a pull request. A curator may approve or merge routine-only changes only if the owner has explicitly delegated that authority and the repository's branch rules permit it. Otherwise, the curator prepares the pull request for owner approval.

## 4. Monthly private approval cycle

At least once each month, the owner reviews the state of the public record and curator activity.

The monthly checklist:
1. Review the weekly curation notes and all material changes.
2. Decide whether proposed research is accepted, remains provisional, is rejected, or requires further testing.
3. Review archived or removed material and confirm that the audit trail is intact.
4. Resolve escalated disputes and material corrections.
5. Confirm, narrow, suspend, or revoke curator roles and permissions.
6. Review privacy, security, attribution, AI-disclosure, and research-quality compliance.
7. Publish a concise monthly status note to the public repository, excluding private deliberations and confidential information.

Monthly approval is the final governance checkpoint. Silence or failure to review does not count as approval.

## 5. Public record status labels

Use clear status language. Suggested statuses:
- **Submitted:** received; not yet reviewed.
- **Under review:** being checked or discussed.
- **Needs revision:** further evidence, methods, or corrections are required.
- **Provisional:** retained for exploration; not an accepted finding.
- **Accepted research record:** passed the project's stated review process.
- **Superseded:** replaced by a newer version or better-supported analysis; prior record remains accessible.
- **Archived:** retained for historical context, no longer active.
- **Rejected / not accepted:** not included as an accepted research record; retain the reason where appropriate.

Do not use labels such as "proven" or "verified truth" merely because a submission was accepted or merged. Acceptance means it met the stated review process, not that it is infallible.

## 6. Record-cleanup safeguards

- Prefer correction, annotation, supersession, or archival over deletion.
- Never remove a substantive record solely because it is inconvenient, unpopular, or contradicts a preferred hypothesis.
- Preserve author attribution, original dates, sources, and the reason for material changes.
- For a correction that changes a conclusion, explain what changed and why; retain a link to the prior version where practical.
- Remove spam, exposed secrets, unlawful material, or privacy-invasive content promptly under the appropriate incident process. Do not quote or reproduce exposed secrets in the cleanup record.
- If personal or confidential information is discovered, restrict exposure and escalate immediately. Do not copy it into issues, logs, or review notes.

## 7. AI-assisted curation

AI tools may help sort submissions, identify duplicates, check links, summarize review queues, or draft change proposals. They do not receive independent authority to approve, merge, delete, publish, grant access, or make governance decisions.

A human curator or owner must verify AI-generated recommendations before acting. Material AI assistance should be disclosed where practical, including provider/model and relevant settings when known. AI tools must not be given credentials or access to the private FI side.

## 8. Access and security model

- Public visibility is not write permission.
- Curator status is an explicit, revocable appointment; it is not automatic.
- Use the minimum GitHub permission needed for the assigned duties.
- Keep `main` protected. No routine direct pushes to `main`.
- Use topic branches and pull requests so changes remain reviewable and attributable.
- Do not grant access to private FI repositories, private data, or shared credentials as part of a public curator role.
- Do not create bots, tokens, workflows, or integrations that can merge, publish, transmit, or access private material without a separately documented and explicitly approved scope.

## 9. Review cadence and records

The weekly and monthly cycles are governance targets, not a promise of continuous moderation. If no authorized reviewer is available, submissions remain pending rather than being treated as approved.

Keep concise records of:
- Review date and reviewer.
- Items reviewed and decisions made.
- Pull requests merged or returned for revision.
- Records archived, superseded, or corrected and the reasons.
- Items escalated to the owner.
- Curator access changes.

Public notes should contain only information appropriate for the public repository.

## 10. Relationship to private FI

The private FI administrator may use public research as an input for independent evaluation. Public acceptance does not automatically make a result an official FI finding. Any transfer, reuse, or adoption into private FI must be deliberate, separately reviewed, and manually approved by the owner.

---

**Core rule:** trusted contributors may help keep the public record clean and navigable; the private FI owner retains final authority over what the record means, what counts as an accepted finding, and who receives delegated authority.
