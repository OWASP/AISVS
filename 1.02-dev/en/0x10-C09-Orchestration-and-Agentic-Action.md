# C9 Orchestration & Agentic Security

## Control Objective

This chapter addresses ensuring autonomous and multi-agent systems execute only authorized, intended, and bounded actions.

---

## C9.1 Execution Budgets, Loop Control, and Circuit Breakers

Runtime expansion (recursion, concurrency, cost) must be bounded, with safe halting on runaway behavior.

| # | Description | Level |
| :--: | --- | :---: |
| **9.1.1** | **Verify that** per-tool quotas and timeouts (e.g., CPU, memory, disk, egress, and execution time) are enforced by the runtime. | 1 |
| **9.1.2** | **Verify that** per-execution budgets (e.g., max recursion depth, token use, and monetary spend) are enforced by the runtime. | 1 |
| **9.1.3** | **Verify that** a swarm-level kill-switch exists that can halt all active agent instances. | 2 |
| **9.1.4** | **Verify that** quotas and budgets set for a principal are enforced across all agent instances acting on that principal's behalf, including short-lived instances, rather than per instance. | 2 |

---

## C9.2 High-Impact Action Approval and Irreversibility Controls

Privileged, high-impact, or hard-to-reverse agent actions must require trusted approval checkpoints.

| # | Description | Level |
| :--: | --- | :---: |
| **9.2.1** | **Verify that** the agent runtime blocks execution of privileged or irreversible actions until explicit human approval is received and verified. | 1 |
| **9.2.2** | **Verify that** approval requests display canonicalized and complete action parameters, such as diffs, commands, recipients, amounts, resources, and scopes, without truncation or unsafe transformation. | 2 |
| **9.2.3** | **Verify that** each high-impact action has a trusted reversibility classification, such as read-only, reversible, externally reversible, or irreversible. | 2 |
| **9.2.4** | **Verify that** the agent runtime enforces reversibility classifications by blocking, requiring approval, or restricting actions based on their impact and ability to be reversed. | 2 |
| **9.2.5** | **Verify that** any self-modification capability (e.g., prompt rewriting, tool-list changes, parameter updates) is restricted by boundaries that are enforced by the runtime and cannot be changed or bypassed by the agent. | 2 |
| **9.2.6** | **Verify that** agentic systems include an AI-augmented review of planned high-risk actions before execution that adds to, and does not replace, the deterministic policy gate. | 2 |
| **9.2.7** | **Verify that** the AI-augmented review mechanism is protected against manipulation by adversarial inputs, and cannot be overridden or bypassed through prompt injection. | 2 |
| **9.2.8** | **Verify that** approvals are cryptographically bound to action parameters, requester identity, execution context, and a unique single-use nonce, and are rejected if any bound value changes or the nonce is reused. | 3 |
| **9.2.9** | **Verify that** cryptographic key material or credentials used to issue approvals are isolated from the agent runtime, and that the runtime can neither read them nor use them to issue approvals. | 3 |
| **9.2.10** | **Verify that** approval gates for multi-step or multi-agent action chains enforce the highest-impact reversibility classification present anywhere in the chain, where the chain is established by a component outside the control of the agent being gated. | 3 |
| **9.2.11** | **Verify that** agent execution which would exceed the approved action chain is blocked until a new approval is obtained, and that the new approval enforces the highest-impact reversibility classification present across the cumulative chain. | 3 |
| **9.2.12** | **Verify that** approval requests for a privileged or irreversible action show each earlier attempt at an action with the same tool and target, such as the same recipient, made on the same user's behalf within a defined period, with the outcome the runtime recorded for it (executed, not executed, or unknown), and that an attempt whose outcome the runtime has not confirmed is shown as unknown. | 3 |
| **9.2.13** | **Verify that** privileged or irreversible actions are executed idempotently so that retries, resumes, or replayed approvals do not cause the same action to take effect more than once, and that actions with an unknown execution status require fresh human approval rather than automatic re-execution. | 3 |

---

## C9.3 Component Isolation and Tool Authorization

Tool and plugin execution, loading, and outputs must be constrained to prevent unauthorized system access and unsafe side effects. This includes agent skills: a skill's name, description, and instructions are untrusted input under 2.1.3 and get no more than user-level authority under 2.1.6, unless the operator authored or approved the skill.

| # | Description | Level |
| :--: | --- | :---: |
| **9.3.1** | **Verify that** each tool/plugin executes in a least-privilege sandbox or is otherwise isolated from model operations. | 1 |
| **9.3.2** | **Verify that** tool outputs are validated against schemas. | 1 |
| **9.3.3** | **Verify that** tool manifests declare required privileges, resource limits, and output validation requirements. | 2 |
| **9.3.4** | **Verify that** the runtime enforces the privileges, resource limits, and output-validation requirements declared in tool manifests. | 2 |
| **9.3.5** | **Verify that** components processing untrusted data are isolated from tool-calling capabilities, ensuring that compromised data processing cannot trigger unauthorized tool invocations. | 2 |
| **9.3.6** | **Verify that** there is architectural separation between processing of untrusted tool outputs and agent operations. | 2 |
| **9.3.7** | **Verify that** external resources named in model output are verified against an approved allow-list or registry before the agent installs or invokes them. | 2 |
| **9.3.8** | **Verify that** policy violations trigger automatic containment of affected tools, such as stopping their execution, isolating them, or revoking their permissions. | 3 |
| **9.3.9** | **Verify that** services reachable from agent or tool sandboxes enforce the defined run, task, or tenant isolation policy on agent-writable state, including object names. | 2 |
| **9.3.10** | **Verify that** agent skills are installed only from approved sources and are pinned to content that passed review by a human or an automated scanner approved by the organization, using an immutable reference such as a commit SHA or content digest rather than a branch or tag. | 2 |
| **9.3.11** | **Verify that** the agent runtime does not use skill content that has changed since the skill was approved, wherever that content is stored or fetched from, until it has been approved again. | 3 |
| **9.3.12** | **Verify that** tool permissions or approvals declared by a skill, such as `allowed-tools`, are honored only when granted by a user, an administrator, or a policy an administrator defined, and that approval settings supplied by the skill, project, or workspace, or a scanner verdict on its own, do not count as that grant. | 2 |
| **9.3.13** | **Verify that** scripts bundled with a skill run under the same sandbox and privileges as tool execution in 9.3.1, including when the agent runs them through a general-purpose shell or code execution tool. | 2 |
| **9.3.14** | **Verify that** skills that bundle scripts or request tool permissions are reviewed by a human before they are approved. | 3 |
| **9.3.15** | **Verify that** settings supplied by project or workspace files, including environment files, are not applied where they would weaken the agent's security configuration (such as the approval or permission mode, auto-approval lists, or sandbox policy) or redirect outbound traffic or configuration paths (such as the model API endpoint, proxy settings, or configuration home directory), unless a user- or administrator-controlled setting allows the same value, and that workspace or folder trust does not count as that allowance. | 1 |

---

## C9.4 Agent and Orchestrator Identity

Every action must be attributable and every mutation detectable.

| # | Description | Level |
| :--: | --- | :---: |
| **9.4.1** | **Verify that** each agent instance has a unique cryptographic identity and authenticates as a first-class principal to downstream systems. | 2 |
| **9.4.2** | **Verify that** agent-initiated actions are cryptographically bound to each step of the execution chain for non-repudiation. | 2 |
| **9.4.3** | **Verify that** agent identity credentials rotate on a defined schedule. | 3 |
| **9.4.4** | **Verify that** agent state persisted between invocations is integrity-protected. | 3 |

---

## C9.5 Agent Authorization, Delegation, and Continuous Enforcement

Every action must be authorized at execution time and constrained by scope.

| # | Description | Level |
| :--: | --- | :---: |
| **9.5.1** | **Verify that** agent actions are authorized against fine-grained policies enforced by the runtime that restrict which tools an agent may invoke, and which parameter values it may supply. | 2 |
| **9.5.2** | **Verify that** when an agent acts on a user's behalf, the runtime propagates an integrity-protected, scope-limited token that carries the user's authorization context and is enforced at every downstream call. | 2 |
| **9.5.3** | **Verify that** all access control decisions are enforced by application logic or a policy engine, never by the AI model itself. | 2 |
| **9.5.4** | **Verify that** secrets and credentials required by an agent at runtime are not exposed within the model's observable context, including the context window, system prompts, or tool call parameters. | 2 |
| **9.5.5** | **Verify that** inter-agent task delegation is restricted by an explicit authorization policy. | 2 |
| **9.5.6** | **Verify that** long-running agent sessions re-evaluate current backend authorization policy on every privileged action. | 3 |
| **9.5.7** | **Verify that** authority derived through delegation never exceeds the delegating agent's current authority. | 2 |
| **9.5.8** | **Verify that** when the policy decision point for an agent action does not return a decision within the defined timeout, the runtime blocks the action. | 2 |
| **9.5.9** | **Verify that** the runtime rejects any delegation or action whose delegation chain is longer than the maximum depth set by the originating principal's grant. | 2 |

---

## C9.6 Shutdown and Graceful Degradation

Shutdown and graceful degradation paths must remain under human control, with mechanisms that stay reliable and are exercised over time.

| # | Description | Level |
| :--: | --- | :---: |
| **9.6.1** | **Verify that** activating a manual kill-switch immediately halts AI model inference and outputs. | 1 |
| **9.6.2** | **Verify that** when a human-approval gate is not satisfied within the defined approval time, the system blocks the pending action. | 2 |
| **9.6.3** | **Verify that** kill-switch commands are implemented through an out-of-band channel that is isolated from the agent runtime. | 3 |
| **9.6.4** | **Verify that** monitoring independent of the agent runtime detects failures in the kill-switch command path, including loss of connectivity or authorization, and that failures or interruptions in monitoring trigger alerts the agent runtime cannot suppress. | 3 |

---

## References

* [OWASP Agentic AI Threats and Mitigations](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)
* [OWASP Top 10 for Agentic Applications 2026](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026)
* [OWASP LLM03:2026 Excessive Agency](https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM03_ExcessiveAgency.md)
* [NIST AI 100-1: AI Risk Management Framework (AI RMF 1.0)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)
* [Agent Skills Specification](https://agentskills.io/specification)
* [Regulation (EU) 2024/1689 (EU AI Act), Article 14: Human Oversight](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)
