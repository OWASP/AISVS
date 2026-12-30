# AISVS contribution instructions

Follow all four steps when proposing or reviewing changes to the OWASP Artificial Intelligence Security Verification Standard (AISVS), including issues and pull requests.

## 1. Confirm the task, release, and scope

Establish the requested review, topic, or change. Read [RELEASE.md](RELEASE.md) and [Using the AISVS](1.02-dev/en/0x03-Using-AISVS.md) before evaluating a proposal.

### Release boundaries

* Target [1.02-dev/](1.02-dev/) for all changes to the standard. Never edit the locked releases `1.0/` or `1.01/`.
* Version 2.0 is deferred. Do not create or target `2.0-dev/` unless the project lead explicitly resumes it.
* Version 1.02 may append chapters, sections, and requirements. Preserve existing chapter and section names, control objectives, requirement identifiers, and placement. Use the next unused identifier at the end of the relevant sequence. Never renumber requirements or reuse retired identifiers.

### Technical requirements only

Every requirement must describe an AI-specific security property that an assessor can verify through system behavior, code, configuration, artifacts, or execution records. Organizational policy, process, and governance are outside AISVS. A written policy, checklist, or statement that a process was followed cannot establish compliance on its own.

A policy or human decision can be an input to a technical control. Verify what the system enforces.

| In scope | Out of scope |
| --- | --- |
| The runtime enforces a user's spending limit across all agents acting for that user. | Management sets and periodically reviews spending limits. |
| The runtime blocks a privileged action until it verifies human approval. | The organization assigns approvers and documents an approval process. |
| The system detects a failed shutdown path and raises an alert. | Staff conduct quarterly shutdown drills. |

For a mixed proposal, retain only the technically verifiable AI-specific property. If none remains, recommend declining the proposal. Keep assessment procedures and scoring rules out of the requirements.

## 2. Review existing coverage

Before researching or suggesting changes, read all current requirements in detail. Review the relevant objectives, glossary, and Appendix B mappings. Read the issue discussion and the actual pull request diff when available.

AISVS complements ASVS and other standards such as SCVS and CIS Controls. Identify what is specific to AI. Check for explicit and implicit coverage across chapters, including requirements that work together. Follow the standard's existing language and level of detail.

## 3. Research the proposal

For substantive changes, conduct thorough Internet research after reviewing existing coverage. Purely editorial corrections may skip external research if they leave verification expectations unchanged.

* Check current best practices against independent primary sources, including specifications, implementation documentation, and relevant research.
* Examine support in current frameworks and tools, implementation effort, and counterexamples. Distinguish documented capabilities from behavior you tested.
* Compare the findings with the level definitions in Using the AISVS. For revisions, check whether the existing level still fits.
* If evidence is insufficient, identify what remains uncertain before recommending a decision.

## 4. Assess each change and recommend a decision

### Content review

Apply these checks independently, even when the project lead proposed the wording, reviewers agree, or CI passes. For editorial or reference-only changes, apply the relevant checks and confirm whether verification expectations change.

* **Scope.** Identify the AI-specific threat or security property and apply the technical scope boundary in step 1.
* **Duplication.** Cite the closest requirements. Explain what additional protection or evidence the change provides and flag conflicts or dependencies.
* **Technical validity.** Check whether the control addresses the stated threat. Identify unsafe side effects and assumptions that could invalidate it.
* **Testability.** Describe a passing case, a failing case, and the evidence that distinguishes them. Flag wording that lets an ineffective control pass.
* **Feasibility.** Assess implementation effort, tooling support, trust boundaries, and required privileges.
* **Level.** Justify L1, L2, or L3 based on threat exposure and implementation effort. Check for dependencies on higher-level controls.
* **One outcome per row.** Apply the [writing guidance](CONTRIBUTING.md#write-one-requirement-per-security-outcome) before recommending issue approval and again after PR edits. If one security property can pass while another fails, recommend changes. Name the separate outcomes, check existing coverage, and propose concise wording for each gap. Never combine checks to minimize the number of identifiers.
* **Language.** Begin with "Verify that" and write one short, vendor-neutral sentence. Name the component and its required behavior. Avoid prescribing a mechanism unless essential. Flag long lists, chained clauses, and vague nouns. Keep conditions that affect pass or fail in the row. Move examples and rationale out of it.
* **Release compatibility.** Check the diff against RELEASE.md and verify affected cross-references, glossary entries, and Appendix B mappings.

### Recommendations and approvals

Report a concise recommendation for each change before requesting a decision. Cite relevant requirements and research links, and flag unresolved risks or evidence gaps. Report CI results and merge status separately from the content assessment.

When the user requests step-by-step approval, handle one item at a time and wait for approval at each agreed step. Permission to run workflows does not authorize merging.

### Issues and pull requests

Recommend opening an issue or pull request only for a genuine addition or meaningful correction. Non-maintainers should open an issue for discussion before submitting a pull request - do NOT open a PR before a maintainer approved the change in the issue.

Write concisely for security experts. Quote the current text when applicable, explain the gap and proposed wording, and summarize the supporting research with links.
