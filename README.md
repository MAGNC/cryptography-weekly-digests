# Cryptography Weekly Digests

The newest issue is displayed in full below for immediate reading. Each issue is also preserved as a dated Markdown file.

[Open the archived copy for November 30, 2026](digests/2026/2026-11-30.md)

---

## Weekly Cryptography Research Digest

**Coverage:** November 24–30, 2026. First public postings in the window are included; cross-posts and routine revisions were deduplicated. Older papers updated during the week were excluded unless a revision introduced a materially new result.

## Executive summary

This week’s strongest practical result is a cryptanalysis of DataSeal showing that encrypted linear checksums can be forged with very low multiplicative depth, including experiments that change MNIST predictions while passing verification. Post-quantum deployment work is unusually concrete: Quorus 2.0 claims four-round threshold ML-DSA signing for arbitrary party counts, while a separate method reduces MAYO, QR-UOV, and UOV public keys without changing signing or verification. On the foundations side, new papers give a provable improvement for balanced random modular subset sum, near-quadratic quantum query security for a classical key-agreement construction, and one-bit-per-gate distributed garbling under Ring-LWE and local PRGs. A new native box-enumeration method may also change the practical cost model of lattice attacks, while a tight post-quantum nonce-misuse analysis sharpens the security picture for standardized Ascon; all are fresh author claims awaiting broader review.

## Most relevant papers

### 1. [Forging Encrypted Linear Checksums in Verifiable FHE: A Cryptanalysis of DataSeal](https://eprint.iacr.org/2026/3047)

**Jiseok Bang, Seungkwang Lee · November 25 · FHE integrity / cryptanalysis**

The authors show that each of DataSeal’s two published matrix checks can be bypassed by substituting a different public function without ciphertext multiplication. Even when both checks are used, two authenticated input columns yield a nonzero checksum-preserving error with probability (1-q^{-2}), subject to correct decryption; SEAL/BGV experiments include MNIST forgeries that pass verification while changing predictions.

**Why it matters:** It exposes a concrete gap between encrypted computation and verifiable encrypted computation, and it tests the attack in a real FHE library rather than only algebraically.  
**Caveat:** The original DataSeal implementation and its unpublished parameter choices were unavailable, so the paper validates its own layouts and modulus chains rather than reproducing the authors’ exact deployment.

### 2. [Quorus 2.0: Practical and Scalable Threshold Signature Scheme for NIST-Standardized ML-DSA](https://eprint.iacr.org/2026/3044)

**Alexander Bienstock, Leo de Castro, Antigoni Polychroniadou, Akash Shah, Akira Takahashi · November 25 · Post-quantum threshold signatures**

Quorus 2.0 statistically simulates rejected ML-DSA transcripts, avoiding added noise and assumptions beyond those underlying ML-DSA. The protocol supports any number of parties with fewer than half malicious, uses four online rounds rather than the cited predecessor’s sixteen, reports 3.3× less online communication, and completes its online WAN phase in under a second in the authors’ deployment.

**Why it matters:** Threshold signing that preserves the unmodified FIPS 204 signature distribution could make post-quantum custody and distributed authorization substantially easier to deploy.  
**Caveat:** The protocol and benchmarks are new; preprocessing costs, denial-of-service behavior, implementation hardening, and performance outside the reported network setup need independent evaluation.

### 3. [One-Bit-per-Gate Distributed Garbling and Constant-Round Malicious MPC](https://eprint.iacr.org/2026/3052)

**Hanjun Li, Huijia Lin, George Lu · November 26 · MPC / distributed garbling**

Under Ring-LWE and constant-locality pseudorandom generators, the construction gives distributed garbling in which each garbler communicates an amortized (1+o(1)) bits per circuit gate for sufficiently large circuits. It is constant-round and secure against malicious corruption of all but one garbler, yielding constant-round MPC with the same per-party asymptotic communication.

**Why it matters:** Previous efficient distributed garbling inherited roughly a security parameter’s worth of communication per gate; approaching one bit changes the asymptotic bandwidth picture for large computations.  
**Caveat:** The guarantee is asymptotic, depends on circuit size relative to depth and I/O, and relies on constant-locality PRGs in addition to Ring-LWE; concrete implementations are not yet reported.

### 4. [Chord Reduction: Efficient Enumeration in Practical Lattice Attacks](https://eprint.iacr.org/2026/3087)

**Navid Abapour · November 27 · Lattice cryptanalysis**

Chord reduction and the chord sieve enumerate the axis-aligned boxes that arise in bounded-noise LWE and SIS attacks directly, instead of covering them with Euclidean balls. The paper proves a lower bound on the bounding-ball overhead and reports 1.03–2.31 visited nodes per output point, with up to 29× speedups over the compared procedures.

**Why it matters:** Many concrete lattice attacks target infinity-norm boxes, so a native enumerator can alter both implementation performance and attack-cost estimation.  
**Caveat:** The work is labeled an ACNS 2027 major-revision version; its reported speedups depend on the chosen dimensions, bases, box geometry, and comparison implementations.

### 5. [Faster Provable Algorithm For Random Modular Subset Sum](https://eprint.iacr.org/2026/3055)

**Hyeonhak Kim, Jiseung Kim, Changmin Lee · November 26 · Cryptanalytic foundations**

For balanced density-one random modular subset sum, the authors give a randomized classical algorithm using at most (2^{0.2614n}) bit operations and (2^{0.2373n}) bits of space for sufficiently large (n). Unlike the cited (2^{0.283n}) result, the new bound does not rely on heuristic assumptions.

**Why it matters:** Representation techniques for subset sum are closely connected to lattice and code cryptanalysis, and a provable exponent below a previous heuristic bound is an unusual step forward.  
**Caveat:** These are asymptotic bounds for a specific random, balanced, density-one distribution; concrete crossover points and effects on deployed cryptosystems remain unclear.

### 6. [Exact Post-Quantum Security Analysis of Ascon Authenticated Encryption under Nonce Misuse](https://eprint.iacr.org/2026/3076)

**Rentaro Shiba, Tetsu Iwata · November 27 · Symmetric cryptography / quantum security**

In the quantum random-permutation model, the paper proves nonce-misuse confidentiality and authenticity bounds up to (min{2^{kappa/2},2^{c/3}}) queries for NIST-standardized Ascon AEAD, improving the prior key-length dependence. Matching-exponent attacks combine internal-state recovery with forgery or key recovery, plus Grover search.

**Why it matters:** Ascon targets constrained deployments where nonce failures are plausible, so a tight post-quantum bound clarifies the real margin under misuse.  
**Caveat:** The result is model-specific: adversaries make classical construction queries but quantum permutation queries, and the attacks use qRAM-style quantum search assumptions.

### 7. [Compressing UOV/MAYO Public Keys for Free](https://eprint.iacr.org/2026/3081)

**Ward Beullens · November 27 · Post-quantum signatures**

The key generator chooses part of the secret so that additional entries of the public map can be regenerated from the public seed rather than stored. The claimed reductions are 14–19% for MAYO, 5.2–21.4% for QR-UOV, and 3.4–6.9% for UOV, with unchanged signing and verification and a proof that the modification preserves security.

**Why it matters:** Public-key size is a primary deployment cost for these short-signature NIST candidates, and the method requires no verifier-side redesign.  
**Caveat:** The proof and parameter calculations need independent review, and constrained-device key generation costs and side-channel behavior have not yet been characterized.

### 8. [Classical Key Agreement with Near-Quadratic Quantum Security](https://eprint.iacr.org/2026/3057)

**Samuel Bouaziz–Ermann · November 26 · Cryptographic foundations**

In the random-oracle query model, two- and three-message classical protocols use (widetilde O(N)) honest queries while a constant-success quantum eavesdropper needs (widetildeOmega(N^2)) queries, matching the applicable classical attack up to logarithmic factors. A more efficient implementation variant weakens the proven quantum lower bound to (Omega(N^{4/3})).

**Why it matters:** It nearly restores Merkle’s quadratic honest-versus-attacker gap even against quantum eavesdroppers, at least in an idealized query model.  
**Caveat:** The strongest result is a random-oracle query-complexity theorem, not a standard-model key exchange with practical parameters; the efficient variant has a smaller security gap.

## Other notable work by topic

- **Privacy and verifiability:** [When Verification Leaks](https://eprint.iacr.org/2026/3039) gives selective-failure attacks on small-client-storage verifiable PIR—about 6% acceptance for a correct single-position guess under the original parameters—and proposes a proof-before-decryption repair. [Beyond the Input-Length Barrier](https://eprint.iacr.org/2026/3038) proves explicit (1.29n+Omega(log n)) AND-call lower bounds and a (1.26n-O(log n)) OT lower bound for almost every Boolean function.
- **Lattice and signature engineering:** [Falcon’s Efficient Cousin](https://eprint.iacr.org/2026/3088) claims near-optimal trapdoor quality with linear signing memory, fixed width, and modest concrete signature/security gains relative to Falcon-512. [BIFOLD](https://eprint.iacr.org/2026/3054) reports 127.8 ms ResNet-20 homomorphic inference on an RTX 5090 with 2.19× lower latency and 6.1× smaller evaluation keys than its cited baseline.
- **Cryptanalysis and formalization:** [The Planted Vector Is Almost Never Shortest Above the Critical Density](https://eprint.iacr.org/2026/3090) proves the “almost no” half of the Lagarias–Odlyzko sharpness conjecture and formalizes its main theorem in Lean 4. [MechCrypto](https://eprint.iacr.org/2026/3050) reports an agent-assisted analysis of 119 lightweight-cipher candidates and releases artifacts; its many new mechanisms should be validated individually.
- **Implementation:** [Bit-Exact Symmetric Cryptography on Edge AI Accelerators](https://eprint.iacr.org/2026/3089) reports silent incorrect outputs and poor energy efficiency when mapping bit-exact symmetric primitives to tested AI accelerators. [Tailor](https://arxiv.org/abs/2611.35448) proposes hardware scheduling and datapath techniques for heterogeneous multi-scalar multiplication in zero-knowledge proof systems.
- **Exploratory factoring:** [An Index-Based Number Field Sieve for Integer Factorization](https://eprint.iacr.org/2026/3085) proposes a one-sided NFS variant based on order indices. The abstract gives no asymptotic or concrete advantage, and the manuscript discloses predominantly AI-generated development, so it is listed as exploratory rather than ranked.

## Watch next

- Independent reproduction of the DataSeal forgeries against any released original implementation and evaluation of repairs that provide cryptographic integrity rather than additional linear checks.
- Audits and cross-implementation benchmarks for Quorus 2.0, especially preprocessing, abort handling, and malicious-WAN behavior.
- Concrete implementations of one-bit-per-gate distributed garbling and estimates of the circuit-size threshold at which the asymptotic savings appear.
- Updates to lattice attack estimators using native box enumeration, plus independent reproduction of chord-reduction speedups.
- Proof-level review of the subset-sum exponent, Ascon quantum bounds, and UOV/MAYO key-compression reduction.
- Practical instantiations—or barriers to instantiation—of the near-quadratic quantum-secure key-agreement construction.

---

## Previous digests

- [November 17–23, 2026](digests/2026/2026-11-23.md)
- [November 10–16, 2026](digests/2026/2026-11-16.md)
- [November 3–9, 2026](digests/2026/2026-11-09.md)
- [October 27–November 2, 2026](digests/2026/2026-11-02.md)
- [October 20–26, 2026](digests/2026/2026-10-26.md)
- [October 13–19, 2026](digests/2026/2026-10-19.md)
- [October 6–12, 2026](digests/2026/2026-10-12.md)
- [September 29–October 5, 2026](digests/2026/2026-10-05.md)
- [September 22–28, 2026](digests/2026/2026-09-28.md)
- [September 15–21, 2026](digests/2026/2026-09-21.md)
- [September 8–14, 2026](digests/2026/2026-09-14.md)
- [September 1–7, 2026](digests/2026/2026-09-07.md)
- [August 18–24, 2026](digests/2026/2026-08-24.md)
- [August 11–17, 2026](digests/2026/2026-08-17.md)
- [August 4–10, 2026](digests/2026/2026-08-10.md)
- [July 28–August 3, 2026](digests/2026/2026-08-03.md)
- [July 21–27, 2026](digests/2026/2026-07-27.md)

## About this archive

This repository contains weekly research summaries, links, relevance assessments, and caveats. It does not contain the digest-generation tool or workflow source code. These digests distinguish authors’ claims from independently verified results where possible and are not substitutes for reading the primary papers.
