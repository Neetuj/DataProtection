# The Data Protection Spectrum for AI: What to Use When

A practical guide to choosing data protection and privacy-enhancing techniques for AI and agentic systems. It is written for product, business and technology leaders who have to make the decision, not for cryptographers.

> **Status:** living document, v0.1 (December 2026). This is a decision aid, not a security standard. Validate any choice with your own security, privacy and legal teams.

---

## Why this exists

AI changes what a data breach looks like. In an agentic system, *"a security failure can become an executed action rather than a wrong answer"* ([Ali et al., 2026](https://arxiv.org/abs/2611.41714)). Sensitive information disclosure is #2 in the [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/).

Most teams already have the tools to reduce that risk. What is missing is a simple way to decide **which technique fits which data flow**, and what each one costs in friction, performance and operational effort.

## Three principles

1. **Use the lightest control that fully covers the risk.** Removing data you don't need beats encrypting it. Advanced cryptography is for cases the basics can't solve.
2. **Choose by data flow, not by technology.** Training, inference, agent access and third-party sharing each have a different "who must not see what" problem.
3. **Make the safe path the easy path.** Many people who share data are not technical. If the protected route is slower than email, they'll use email. Build protection into the default workflow, not into a policy document.

---

## The spectrum

The tiers are **not a maturity ladder you climb in order.** Moving right gives stronger guarantees against more powerful adversaries, at a higher cost in performance, complexity and skills. Most systems combine several tiers.

```
 Lower cost, broad use  ───────────────────────────────────────────▶  Higher cost, narrow use

 TIER 1                 TIER 2                  TIER 3                    TIER 4
 Reduce the data        Isolate the compute     Bind policy to the data   Compute without revealing
 • Redaction            • Confidential          • Trusted Data Format     • Federated learning
 • Masking                computing (TEEs:        (TDF, policy-bound      • Differential privacy
 • Tokenization           CPU and GPU)            encryption + ABAC)      • MPC / private set
                                                • Attribute-based           intersection
                                                  encryption (CP-/KP-ABE) • Zero-knowledge proofs
                                                                          • Fully homomorphic
                                                                            encryption (FHE)

 ═══════════════ CROSS-CUTTING: Post-quantum cryptography and crypto-agility ═══════════════
 Every tier relies on public-key cryptography somewhere (TLS, key wrapping, attestation, signatures).
```

---

## Tier 1: Reduce the data

*Every AI workflow needs this.*

### Redaction and masking
**What it is:** removing (redaction) or hiding (masking) personally identifiable information (PII) and other sensitive values before data reaches a model, a prompt, a vector database or a log.

- **Use when:** assembling prompts, indexing documents for RAG, calling a public-cloud LLM, writing logs and telemetry, building test data.
- **Pros:** cheap, well understood, and it removes the risk instead of managing it.
- **Cons:** it can remove the context the model needs, so answer quality drops. It is usually irreversible.
- **Pitfalls:**
  - Pattern-based detection misses free text ("my account ending 4471"), images and scanned PDFs.
  - Combining quasi-identifiers (postcode, birth date, job title) can re-identify people. See [NIST IR 8053](https://nvlpubs.nist.gov/nistpubs/ir/2015/NIST.IR.8053.pdf).
  - Masking at the UI layer only, while the raw value still flows to the model.

### Tokenization
**What it is:** replacing a sensitive value (an account number, a national ID) with a surrogate token that only an authorised service can map back.

- **Use when:** agents or workflows need to *refer to* a record without *seeing* it, for example "send statement to customer TKN-82F1".
- **Pros:** keeps workflows working on references. Shrinks the set of systems that hold raw data, which can reduce compliance scope ([PCI SSC tokenization guidelines](https://www.pcisecuritystandards.org/documents/Tokenization_Product_Security_Guidelines.pdf)).
- **Cons:** the token vault or service becomes a high-value target and a dependency on the critical path.
- **Pitfalls:**
  - Letting an agent call the detokenize API freely. That puts the raw data back in its reach. Detokenization must be a separately authorised action.
  - Format-preserving tokens that leak structure (such as the last four digits) without anyone deciding that's acceptable.

---

## Tier 2: Isolate the compute

*For production and multi-tenant systems that must process raw data.*

### Confidential computing (trusted execution environments)
**What it is:** running workloads inside a hardware-based, attested trusted execution environment (TEE), so the host operating system, the hypervisor and cloud administrators cannot read data in memory ([Confidential Computing Consortium](https://confidentialcomputing.io/wp-content/uploads/sites/10/2023/03/CCC-A-Technical-Analysis-of-Confidential-Computing-v1.3_unlocked.pdf)). CPU examples are Intel TDX and AMD SEV-SNP. NVIDIA H100-class GPUs add a GPU TEE, which matters for model inference and training ([NVIDIA](https://developer.nvidia.com/blog/confidential-computing-on-h100-gpus-for-secure-and-trustworthy-ai/)).

- **Use when:** cloud-hosted inference or agent runtimes process client data or secrets. Also when you need to protect model weights, or when several parties' data meets in one place.
- **Pros:** works with existing code and models at near-native speed. **Attestation** lets a key service release keys only to verified code, which is a strong pattern for "only approved software ever sees this data".
- **Cons:** you trust the hardware vendor. GPU options and cloud regions are still limited. Attestation adds operational work.
- **Pitfalls:**
  - Treating a TEE as protection against everything. Physical attacks are often outside the vendor's threat model. In 2025 researchers extracted keys, including attestation keys, from Intel TDX and AMD SEV-SNP machines using a low-cost memory-bus interposer ([TEE.fail](https://tee.fail/)).
  - Running a TEE without checking attestation. That gives you isolation in name only.
  - Letting data leave the enclave in the clear afterwards. Pair this tier with Tier 3.

---

## Tier 3: Bind policy to the data

*For data that travels across teams, tenants, agents or companies.*

### Trusted Data Format (TDF) and policy-bound encryption
**What it is:** an open format that wraps a data object with its encryption and an attribute-based access policy, so the policy travels with the file ([OpenTDF](https://github.com/opentdf/spec)). A key access service checks the requester's attributes (ABAC, see [NIST SP 800-162](https://nvlpubs.nist.gov/nistpubs/specialpublications/NIST.SP.800-162.pdf)) before releasing the key.

- **Use when:** sharing files with third parties, keeping control after data leaves your boundary, and limiting which agents or roles can open which documents in a RAG corpus.
- **Pros:** policy can be **changed or revoked after sharing**. Every open can be logged. It fits non-technical users when it is built into the tools they already use.
- **Cons:** the key access service must be available. Recipients need a compatible client. It only works as well as your attribute data.
- **Pitfalls:**
  - Poor attribute hygiene (stale roles, inconsistent labels) quietly turns into wrong access.
  - Once someone decrypts a file legitimately, they can copy the plaintext. Policy protects access, not what happens afterwards.

### Attribute-based encryption (CP-ABE and KP-ABE)
**What it is:** policy enforced by the mathematics of the encryption itself rather than by a key service.
- **CP-ABE (ciphertext-policy):** the data carries the policy, for example `role = Portfolio Manager AND region = EMEA`. Anyone whose key holds matching attributes can decrypt it.
- **KP-ABE (key-policy):** the data carries attributes, and each user's key carries the rule for what it may open. This suits log or telemetry streams where different auditors may read different event types.
- Both are specified in [ETSI TS 103 532](https://cdn.standards.iteh.ai/samples/62733/0d1d4f4865d34de6b6b09e02ed6140a0/ETSI-TS-103-532-V1-2-1-2021-05-.pdf).

- **Use when:** you need cryptographic access control that works offline, or without a trusted online key service.
- **Pros:** no online dependency at decryption time. A single ciphertext serves many recipients.
- **Cons:** **revocation is hard**, because you can't easily take back a key that has already been issued. A central key authority holds great power. Library and product support is thin compared with TDF-style designs.
- **Pitfalls:**
  - Today's standardized ABE schemes are pairing-based, so they are **not quantum-resistant**.
  - **Lattice-based (post-quantum) ABE** is still an active research area. NIST has not standardized any. Treat it as something to watch, not something to buy yet.

---

## Tier 4: Compute without revealing

*For collaboration between parties that do not trust each other, or for proving facts without disclosing data.*

### Federated learning
**What it is:** training a shared model where the data lives. Only model updates move, never raw records.
- **Use when:** several business units, firms or regions want a better model but can't pool their data.
- **Pros:** raw data stays in place, which helps with data residency.
- **Cons:** complex orchestration. Data that differs across sites hurts model quality.
- **Pitfall:** model updates can leak training data, through gradient inversion or membership inference ([NIST privacy attacks in federated learning](https://www.nist.gov/blogs/cybersecurity-insights/privacy-attacks-federated-learning)). Combine it with differential privacy or secure aggregation.

### Differential privacy
**What it is:** adding calibrated statistical noise so outputs reveal little about any one individual. The noise is governed by a "privacy budget" ([NIST SP 800-226](https://csrc.nist.gov/pubs/sp/800/226/final)).
- **Use when:** publishing analytics, training or fine-tuning on personal data, or sharing aggregate insights externally.
- **Pros:** a mathematically measurable privacy guarantee.
- **Cons:** it trades accuracy for privacy, and choosing the budget is a business decision, not only a technical one.
- **Pitfall:** claiming "we use DP" without stating the privacy parameters, or quietly running down the budget through repeated queries.

### Secure multi-party computation (MPC) and private set intersection (PSI)
**What it is:** several parties jointly compute a result, such as "which customers do we have in common?", without revealing their inputs to each other ([NIST Privacy-Enhancing Cryptography](https://csrc.nist.gov/Projects/pec)).
- **Use when:** fraud consortiums, joint risk analysis, or matching records with a partner.
- **Pros:** strong guarantees without a trusted middleman.
- **Cons:** network-heavy, needs specialist skills, and every partner must run compatible software.

### Zero-knowledge proofs (ZKPs)
**What it is:** proving that a statement is true, such as "this client is over 18", "income exceeds the threshold" or "this agent passed the policy check", without revealing the underlying data ([ZKProof Community Reference](https://zkproof.org/), [NIST PEC](https://csrc.nist.gov/Projects/pec/zkproof)).
- **Use when:** you need selective disclosure in identity and credential checks, verifiable audit trails, or compliance proofs across organizations.
- **Pros:** you disclose the minimum needed. Proofs can be verified publicly.
- **Cons:** proof systems are specialist work. Some need a trusted setup. Generating proofs can be slow.
- **Pitfall:** a ZKP proves only the statement you wrote. If the input data or the circuit is wrong, the proof is "valid" and still useless.

### Fully homomorphic encryption (FHE)
**What it is:** running computations directly on encrypted data, so the party doing the computing never sees plaintext ([NIST PEC: FHE](https://csrc.nist.gov/Projects/pec/fhe)).
- **Use when:** you need narrow, high-value computations on data that must stay encrypted end to end, such as scoring, matching or simple models across organizations.
- **Pros:** the strongest confidentiality guarantee for outsourced compute. Common FHE schemes are lattice-based, which is generally considered quantum-resistant.
- **Cons:** orders of magnitude slower than plaintext computation. Private LLM inference with FHE is still an active research topic ([EDBT 2026 tutorial](https://openproceedings.org/2026/conf/edbt/paper-T1.pdf)), not a production default.
- **Pitfall:** choosing FHE where a TEE plus attestation would meet the same requirement at a fraction of the cost.

---

## Cross-cutting: post-quantum cryptography (PQC)

Every tier above relies on public-key cryptography: TLS links, key wrapping in TDF, TEE attestation signatures and token-service APIs.

- NIST standardized **ML-KEM (FIPS 203)** for key establishment, and **ML-DSA (FIPS 204)** and **SLH-DSA (FIPS 205)** for signatures, in August 2024 ([NIST](https://www.nist.gov/news-events/news/2024/08/nist-releases-first-3-finalized-post-quantum-encryption-standards)).
- **NIST IR 8547** sets the transition: quantum-vulnerable algorithms are deprecated after 2030 and disallowed after 2035 ([NIST IR 8547](https://csrc.nist.gov/pubs/ir/8547/final)).
- **Harvest now, decrypt later:** data shared today under classical encryption can be recorded and decrypted in the future. Long-lived data such as training sets, client records and shared files is the priority.
- **Using ML-KEM does not make a system quantum-safe on its own.** Key management, certificates and the ability to swap algorithms (crypto-agility) matter at the system level ([Ali et al., 2026](https://arxiv.org/abs/2611.41714)).

---

## What to use when: by AI use case

| Use case | Main risk | Start with | Add when the risk justifies it |
|---|---|---|---|
| **AI/ML training and fine-tuning** | Personal data memorized by the model; data pooled across boundaries | Redaction, masking, tokenization of training sets | Differential privacy; federated learning; TEEs for training on pooled data |
| **Inference and RAG** | Prompts and retrieved documents leaking to the model provider, other tenants or the wrong user | Prompt redaction; tokenization; per-user retrieval permissions | Confidential computing (CPU+GPU) for hosted models; TDF or ABE-protected document stores |
| **Agents acting on your systems** | An agent with stolen credentials or an injected prompt executes harmful actions | Strong agent identity; least-privilege tools; the agent never holds raw secrets or credentials (tokenization, gateway-injected credentials) | Attested agent runtimes (TEEs); an external policy gateway that checks identity, policy, attestation and risk before any tool runs ([Ali et al., 2026](https://arxiv.org/abs/2611.41714)); ZKPs for verifiable delegation |
| **Authenticating agents and users before the perimeter** | Bots, credential stuffing, unverified identities reaching the app | Bot management, WAF, phishing-resistant authentication ([NIST SP 800-63-4](https://pages.nist.gov/800-63-4/)) | ZKP-based selective disclosure for identity attributes; attested workload identity for machine and agent callers |
| **Third-party data sharing** | Losing control once data leaves; non-technical senders choosing insecure channels | Share less: redact, minimize, tokenize; a sanctioned sharing channel that is easier than email | TDF for revocable, audited sharing; PSI or MPC for joint analysis without exchanging data; FHE for narrow joint computation |

---

## The product lens: making the right path the easy path

A technique only protects data if people actually use it. Questions to ask before choosing:

1. **Who makes the decision at the moment of sharing?** If it's a relationship manager or an operations analyst, the protection must be automatic: classification-driven defaults, not a menu of cryptographic options.
2. **What is the "do nothing" path?** If the insecure route (personal email, unsanctioned AI tools) is faster, it will win. Remove friction from the safe path before adding controls to the unsafe one.
3. **Can you explain the guarantee in one sentence to a client or regulator?** "Only approved software can see your data, and we can prove it" (attestation). "You can revoke access at any time" (TDF).
4. **What breaks if it's unavailable?** Key services, token vaults and attestation services become critical-path dependencies. Design for their failure.
5. **Is it crypto-agile?** Anything built now will still be running when the 2030 and 2035 PQC deadlines arrive.

---

## Contributing

Corrections and additions are welcome through issues or pull requests, especially real-world pitfalls. Please cite a public source for factual claims.

## Disclaimer

This is personal work for education. It does not describe any specific organization's systems or plans, and it is not security, legal or compliance advice.

## License

Text licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
