<p align="center">
  <img src="images/logo.png" alt="OWASP AISVS Logo" width="400"/>
</p>

# Contributing

## Introduction

### What is [OWASP](https://owasp.org/)?

The Open Worldwide Application Security Project (OWASP) is a nonprofit organization that works to improve the security of software. It has many programs that work toward this goal. One of those programs is the AISVS.

### What is the [AISVS](https://owasp.org/projects/artificial-intelligence-security-verification-standard-aisvs-docs)?

The OWASP Artificial Intelligence Security Verification Standard (AISVS) focuses on providing developers, architects, and security professionals with a structured framework to evaluate and verify the security and ethical considerations of AI-driven applications. Modeled after existing OWASP standards (such as the ASVS for web applications), AISVS defines categories of requirements across 12 chapters covering areas including model behavior, supply chain integrity, agentic orchestration, adversarial robustness, and human oversight.

### What is the current status of AISVS development?

**AISVS 1.01 is the latest stable release; 1.02 is the only active development release.** The released `1.0/` and `1.01/` folders are locked. All new work targets `1.02-dev/`. Version 2.0 is deferred, and `2.0-dev/` has been removed.

Version 1.02 may include new chapters and sections as well as requirement additions, revisions, and level changes. Preserve the numbering, placement, and organization of existing requirements and the control objectives of existing chapters. Append new identifiers and never reuse retired ones. See the [release policy](RELEASE.md) for details.

## How can I help?

### High-priority contributions after the 1.01 release

The most valuable thing you can do right now is review the released controls and ask:

- Is this requirement independently testable? Can a single auditor verify it with a single, specific piece of evidence?
- Is the scope clear? Could this control be confused with a control in a different chapter?
- Is anything missing? Are there attack surfaces, failure modes, or real-world AI security concerns that are not covered?
- Is anything duplicated? Do two controls in the same or different chapters say the same thing?

Please [open a GitHub issue](https://github.com/OWASP/AISVS/issues/new/choose) first. If you are not a maintainer, wait for a maintainer to approve the proposed change in the issue before opening a pull request.

### Write one requirement per security outcome

Start with **Verify that** and write one short sentence. Name the component, what it must do, and when the rule applies. Use precise terms and avoid long lists or chains of clauses.

**Could a system pass one part and fail another?** An application can estimate confidence in an answer and still return it when confidence is too low. That is why [C7.2.1 and C7.2.2](1.02-dev/en/0x10-C07-Model-Behavior.md#c72-hallucination-detection--mitigation) cover estimation and enforcement separately.

Keep conditions that determine pass or fail in the row. Several test cases can check the same rule. Put examples in the section introduction, definitions in the glossary, and test cases in the issue or PR.

Review the wording in the issue and again after PR edits. If a reviewer identifies another security outcome, check for existing coverage before adding a row. Never combine independent checks just to save an identifier.

### Other ways to contribute

- **Review open PRs**: Help us catch scope overlap, wording ambiguity, or controls that are hard to test in practice.
- **Propose missing controls**: If you know of a concrete, testable requirement that belongs in a future version of the standard and is not there yet, propose it.
- **Fix compound requirements**: Preserve the existing identifier for the original outcome. Append any new requirement at the end of the section and update Appendix B.
- **Improve references**: Each chapter should reference the best available standards, frameworks, and research for its topic area.

### Translations

Translations of the released 1.0 standard are welcome. Please open an issue first so we can agree on the folder layout and file set before you start.

## Release Policy

AISVS uses a two-part `v<MAJOR>.<MINOR>` version scheme and a published release policy that defines what can change in a minor release, what requires a major release, and how patch-level fixes are handled in-branch without a separate version. See [RELEASE.md](RELEASE.md) before proposing changes that add, remove, or restructure requirements.

## AI-Assisted Contributions

AI tools are welcome as a productivity aid across the entire contribution workflow, including drafting issues, writing PR descriptions, sketching initial requirement text, spotting gaps, or formulating review comments. If it gets good ideas into the project faster, use it.

The line is ownership and substance. Every contribution must reflect the contributor's own security judgment, whether that contribution is a requirement, a PR description, a review comment, or an issue. What we want to avoid:

- Submitting large blocks of AI-generated text without reviewing or editing it. If you would not defend every sentence in a discussion, it should not be in your issue, PR, or comment.
- Using AI to pad a contribution. A thin idea wrapped in generated prose is still a thin idea, and reviewers will notice.
- Requirements or requirement text that reads as generic boilerplate rather than a concrete, testable control. AISVS controls must be independently verifiable; vague filler fails that bar regardless of how it was produced.
- Review comments that restate what is already visible in the diff without adding security judgment. AI-assisted reviews are welcome; AI-generated summaries posted as reviews are not.

What good AI-assisted contribution looks like: you have a security concern or a point to make, you use AI to help articulate it clearly, and you submit something you can fully explain and defend. The AI helped you write it; the judgment is yours.
