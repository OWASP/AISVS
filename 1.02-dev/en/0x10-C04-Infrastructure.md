# C4 Infrastructure, Configuration & Deployment Security

## Control Objective

This chapter addresses hardening AI-specific infrastructure components against model theft, data leakage, and cross-tenant contamination.

---

## C4.1 AI Workload Sandboxing & Validation

Untrusted AI models must be isolated in secure sandboxes, and sensitive AI workloads protected using trusted execution environments (TEEs) and confidential computing technologies.

| # | Description | Level |
| :--------: | ------------------------------------------------------------------ | :---: |
| **4.1.1** | **Verify that** AI models execute in isolated sandboxes. | 1 |
| **4.1.2** | **Verify that** model artifact loading enforces an explicit allow-list of serialization formats that do not permit arbitrary code execution during deserialization. | 1 |
| **4.1.3** | **Verify that** workload attestation is performed before model loading to provide proof that the execution environment has not been tampered with. | 3 |
| **4.1.4** | **Verify that** confidential inference services protect model weights during runtime through isolated execution environments. | 3 |
| **4.1.5** | **Verify that** rendering a chat template cannot execute arbitrary code or access the file system, network, or runtime objects beyond the template's input data. | 1 |

---

## C4.2 AI Hardware Security

AI-specific hardware components, including GPUs, TPUs, and specialized AI accelerators, must be secured.

| # | Description | Level |
| :--------: | ------------------------------------------------------------------------------------------ | :---: |
| **4.2.1** | **Verify that** AI accelerator (GPU) firmware is version-pinned, signed, and attested at boot. | 2 |
| **4.2.2** | **Verify that** execution within a trusted execution environment (TEE) provides hardware-enforced isolation, memory encryption, and integrity protection. | 3 |
| **4.2.3** | **Verify that** AI accelerator (GPU) integrity is validated using hardware-based attestation mechanisms before each workload executes. | 3 |
| **4.2.4** | **Verify that** accelerator (GPU) memory is isolated between workloads through partitioning mechanisms with memory sanitization between jobs. | 3 |
| **4.2.5** | **Verify that** accelerator interconnects are restricted to approved topologies and authenticated endpoints. | 3 |

---

## C4.3 Edge & Distributed AI Security

Distributed AI deployments, including edge computing, federated learning, and multi-site architectures, must be secured. Requirements 3.1.2 and 3.1.3 apply to models loaded on edge and mobile devices, including models updated separately from the application.

| # | Description | Level |
| :--------: | ------------------------------------------------------------------------------------------ | :---: |
| **4.3.1** | **Verify that** edge AI devices authenticate to central infrastructure using strong authentication mechanisms. | 1 |
| **4.3.2** | Requirement removed. | |
| **4.3.3** | **Verify that** inference runtimes enforce process, memory, and file access isolation. | 3 |
| **4.3.4** | **Verify that** model weights and sensitive parameters stored locally are encrypted using hardware-backed key stores or secure enclaves. | 3 |
| **4.3.5** | **Verify that** models packaged within mobile, IoT, or embedded applications are stored encrypted, and that neither a plaintext copy of the model nor decryption key material (including inputs sufficient to derive the key) is recoverable from the app package or the application's persistent storage. | 3 |
| **4.3.6** | **Verify that** the configured secure-aggregation parameters (reconstruction threshold, expected participant count and documented collusion bound) satisfy the conditions of the protocol's published security analysis for the declared adversary model. | 3 |
| **4.3.7** | **Verify that** the aggregation server obtains no aggregate, even transiently, that combines fewer contributions than the minimum derived from the protocol's security analysis. | 3 |

---

## C4.4 Semantic Response Caching

Semantic response caches that reuse generated responses for meaning-equivalent or sufficiently similar prompts must preserve the security controls and contextual restrictions that apply to a newly generated response.

| # | Description | Level |
| :--------: | ------------------------------------------------------------------ | :---: |
| **4.4.1** | **Verify that** semantic cache hits enforce the current request's input screening and output controls, and that the requester is authorized to receive the cached response at the time of release. | 2 |
| **4.4.2** | **Verify that** model responses containing sensitive data prohibited from caching, or derived from retrieved content whose disclosure restrictions prohibit caching, are excluded from semantic response caches before storage. | 2 |
| **4.4.3** | **Verify that** responses containing tool calls are excluded from semantic response caches. | 2 |

---

## References

* [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
* [NIST SP 800-190: Application Container Security Guide](https://csrc.nist.gov/pubs/sp/800/190/final)
* [NSA/CISA Kubernetes Hardening Guidance](https://www.cisa.gov/news-events/alerts/2022/03/15/updated-kubernetes-hardening-guide)
* [Confidential Computing Consortium](https://confidentialcomputing.io/)
* [MITRE ATLAS: Full AI Model Access (AML.T0044)](https://atlas.mitre.org/techniques/AML.T0044)
