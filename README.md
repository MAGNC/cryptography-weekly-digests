# Cryptography Weekly Digests

The newest issue is displayed in full below. [Open the archived copy for December 7, 2026](digests/2026/2026-12-07.md).

---

## Weekly Cryptography Research Digest

**Coverage:** first public postings from December 1–7, 2026. Cross-posts were deduplicated; ordinary revisions of older work were excluded.

### Executive summary

This week’s strongest theoretical results improve the efficiency assumptions behind private information retrieval and succinct verification: one paper gives nearly square-root total cost for information-theoretic PIR with preprocessing, while another builds sublinear interactive arguments from exponentially hard regular one-way functions rather than collision-resistant hashing. Exact circuit-complexity results settle the minimum number of nonlinear gates needed for common multi-operand additions and provide machine-checked constructions relevant to SHA-256. On the systems side, authors report large gains for GPU FHE, private vector search, dynamic anonymous credentials, and dealer-free distributed point functions; a separate cryptanalytic study extends black-box extraction attacks to deeper quantized neural networks. All performance and security claims are from newly posted papers and need independent validation.

### Most relevant papers

1. [Nearly Optimal Information-Theoretic PIR with Client Preprocessing](https://eprint.iacr.org/2026/2524)  
   **Jesko Dujmovic, Zhengnan Lai, Daniel Wichs · December 2 · Private information retrieval**

   The authors give a single-server PIR scheme with perfect information-theoretic privacy in a preprocessing model. For an (n)-bit database, client storage, client and server computation, and total communication are all (n^{1/2+o(1)}), while online communication is (n^{o(1)}), improving the previous roughly (n^{2/3}) preprocessing trade-off.

   **Why it matters:** It moves several core PIR resources close to the natural square-root barrier simultaneously.  
   **Caveat:** The result relies on client preprocessing and is asymptotic; concrete storage, setup, and latency costs are not established.

2. [Succinct Interactive Commitments and Arguments for NP from Exponentially Hard Regular One-Way Functions](https://eprint.iacr.org/2026/2525)  
   **Jesko Dujmovic, Daniel Wichs · December 2 · Succinct arguments / foundations**

   This paper constructs succinct interactive arguments for NP from exponentially hard regular one-way functions, avoiding the collision-resistant or multi-collision-resistant hashing assumptions used by prior approaches. For a (T)-step computation it obtains sublinear communication, round complexity, and verifier work of roughly (T^	heta) for a constant (	heta<1).

   **Why it matters:** It weakens the qualitative primitive needed for succinct verification and narrows the gap between one-way functions and stronger hashing assumptions.  
   **Caveat:** The assumption still requires exponential hardness and regularity, and the protocol is interactive with sublinear—not polylogarithmic—costs.

3. [The Exact Multiplicative Complexity of Multi-Operand Addition and Bit Heaps](https://eprint.iacr.org/2026/2516)  
   **Ido Rosenbaum · December 1 · Circuit complexity / symmetric cryptography**

   The paper determines the exact number of AND gates required for broad classes of binary additions and bit heaps; for example, adding two 32-bit words modulo (2^{32}) needs exactly 31 AND gates, while adding three needs 60. The constructions and lower bounds are formalized in Lean and are applied to the addition structure inside SHA-256.

   **Why it matters:** Exact nonlinear-gate counts are useful for MPC, zero knowledge, masking, and other settings where AND gates dominate cost.  
   **Caveat:** Gate count alone does not capture depth, communication, memory, or implementation-specific performance.

4. [Celeritas: Architecture-Aware FHE Kernel Generation Across Diverse GPUs](https://arxiv.org/abs/2612.03467)  
   **Siddharth Jayashankar, Michael B. Sullivan, Simon Langowski, Wenting Zheng, Dimitrios Skarlatos, Christos Kozyrakis · December 3 · Fully homomorphic encryption**

   Celeritas generates GPU kernels that adapt FHE arithmetic to device-specific memory and compute characteristics. The authors report 6.6 ms CKKS bootstrapping on one NVIDIA B300, 3.8 ms across multiple GPUs, and 1.8–2.2× application-level speedups over their comparison system.

   **Why it matters:** Portable kernel generation could make rapid hardware changes less disruptive to FHE implementations.  
   **Caveat:** The headline figures use selected high-end hardware, workloads, parameters, and baselines; independent normalized reproduction is needed.

5. [Cryptanalytic Extraction of Deeper Quantized Neural Networks Beyond float64](https://arxiv.org/abs/2612.04749)  
   **Mathis Ayma, Damian Vizár, Giulio Masinelli · December 4 · Applied cryptanalysis**

   The authors extend black-box model-extraction techniques to deeper fully connected ReLU networks with 4- or 8-bit weights under float32, and to 4-bit networks under int16 arithmetic. They report end-to-end recovery for networks with several hidden layers and extend the method to as many as eight hidden layers by relaxing a prior input-region requirement.

   **Why it matters:** It shows that quantization and lower-precision execution do not by themselves prevent algebraic extraction of neural-network parameters.  
   **Caveat:** The attacks target specific fully connected ReLU architectures and query access; applicability to transformers, convolutions, noisy APIs, and defenses remains open.

6. [Loki: Updatable Anonymous Credentials from Dynamic zkSNARKs](https://eprint.iacr.org/2026/2509)  
   **Zhongjing Wei, Charalampos Papamanthou, Alin Tomescu, Yupeng Zhang · December 1 · Anonymous credentials / zero knowledge**

   Loki lets issuers update policies or credential state without forcing every holder to obtain a fresh credential. Its prototype reports 0.8–1.3 ms policy updates and large speedups over regenerating credentials, including an 8.2× improvement in a JWT reissuance scenario.

   **Why it matters:** Efficient updates address a practical lifecycle problem for privacy-preserving identity systems.  
   **Caveat:** The gains depend on the dynamic-SNARK design, setup assumptions, policy model, and selected benchmarks.

7. [Stitching the Tree: Constant-Round Dealer-Free Distributed Point Functions](https://eprint.iacr.org/2026/2527)  
   **Nan Cheng, Ioannis Katis, Katerina Mitrokotsa · December 2 · MPC / distributed point functions**

   The paper gives a dealer-free DPF framework that avoids linear-round tree traversal and exponential local work. The authors report a six-round LPN-based construction independent of domain size, plus substantial evaluation and WAN key-generation speedups over cited alternatives.

   **Why it matters:** Faster dealer-free DPF generation can improve private lookup, telemetry, and MPC systems that cannot trust a preprocessing dealer.  
   **Caveat:** The malicious variant permits specified selective-failure leakage, and the performance comparisons are author-run.

8. [Palette: Scalable and Accurate Private Vector Search](https://eprint.iacr.org/2026/2526)  
   **Abdulrahman Diaa, Rasoul Akhavan Mahdavi, Sarvar Patel, Joon Young Seo, Kevin Yeo · December 2 · Private search**

   Palette combines approximate nearest-neighbor techniques with cryptographic protection for large vector databases. On 100 million SIFT vectors, the authors report 90% Recall@10, about 0.6 seconds WAN latency, more than 5× speedup over selected baselines, and sharply lower persistent client state.

   **Why it matters:** Vector search is central to retrieval systems, and simultaneously reducing latency, communication, and client state is difficult.  
   **Caveat:** Results are dataset- and parameter-dependent; leakage, update handling, adversarial queries, and performance on modern embedding distributions need broader study.

### Other notable work by topic

- **PIR and function secret sharing:** [Multiparty DPF with (o(sqrt N)) Keys from Black-Box Groups](https://eprint.iacr.org/2026/2523) obtains (O(N^{1/3})) keys under DDH and (O(N^{1/4})) under SXDH for constant-party settings, without a concrete implementation.
- **Privacy-preserving protocols:** [Circuit-Based Structure-Aware PSI](https://eprint.iacr.org/2026/2539) reports lower communication and runtime by exploiting structured inputs; [Decoding Pseudorandom Code Obliviously](https://eprint.iacr.org/2026/2521) protects both verifier content and server keys with an (O(nlog^2 n))-communication protocol.
- **Encrypted computation:** [Secret-Key and Public-Key SHE with Unlimited Ciphertexts from Random Ideal Rank Metric Codes](https://arxiv.org/abs/2612.04738) proposes somewhat homomorphic encryption based on new rank-metric assumptions; [Computationally Efficient Nonlinear Encrypted Dynamic Control with FHE](https://arxiv.org/abs/2612.04721) reports lower key-switching complexity and real-time control experiments.
- **Post-quantum zero knowledge:** [Succinct Post-Quantum ZK Proofs of Floating-Point LLM Inference](https://arxiv.org/abs/2612.02452) gives a bf16-oriented transparent proof system and reports a 53-minute proof for GPT-2 small, with a 51.6 MiB proof and 5.7-second verification.
- **Protocols:** [Deniable Sortition](https://eprint.iacr.org/2026/2510) formalizes private jury selection in which even a malicious selected participant cannot convincingly prove membership.
- **Version note:** [Witness Encryption from Merkle Puzzles](https://eprint.iacr.org/2026/2507) was first received on November 30 and revised during this window, so it was not ranked as a newly posted paper.

### Watch next

- Proof-level scrutiny and concrete instantiations of the new PIR and regular-one-way-function constructions.
- Independent reproduction of Celeritas, Palette, Loki, and dealer-free DPF benchmarks under matched security and hardware conditions.
- Whether exact addition circuits produce measurable gains in MPC, SNARK, and masking implementations.
- Extension of quantized-network extraction to convolutional and transformer architectures, and evaluation of practical countermeasures.
- Security analysis and parameter estimation for the new rank-metric SHE assumptions.

---

## Previous digests

- [2026-11-30](digests/2026/2026-11-30.md)
- [2026-11-23](digests/2026/2026-11-23.md)
- [2026-11-16](digests/2026/2026-11-16.md)
- [2026-11-09](digests/2026/2026-11-09.md)
- [2026-11-02](digests/2026/2026-11-02.md)
- [2026-10-26](digests/2026/2026-10-26.md)
- [2026-10-19](digests/2026/2026-10-19.md)
- [2026-10-12](digests/2026/2026-10-12.md)
- [2026-10-05](digests/2026/2026-10-05.md)
- [2026-09-28](digests/2026/2026-09-28.md)
- [2026-09-21](digests/2026/2026-09-21.md)
- [2026-09-14](digests/2026/2026-09-14.md)
- [2026-09-07](digests/2026/2026-09-07.md)
- [2026-08-24](digests/2026/2026-08-24.md)
- [2026-08-17](digests/2026/2026-08-17.md)
- [2026-08-10](digests/2026/2026-08-10.md)
- [2026-08-03](digests/2026/2026-08-03.md)
- [2026-07-27](digests/2026/2026-07-27.md)

---

This repository contains published research summaries only. The private workflow that prepares them is not included.
