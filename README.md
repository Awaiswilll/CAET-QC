# CAET-QC

**Crypto-Agile Escrow Transcripts with Post-Quantum Migration Canaries for Peer-to-Peer Marketplaces** — a proposed evidence protocol instantiated in the dweb-bazaar P2P marketplace prototype.

> **Status: P0 scaffold / research proposal. Not production-ready.** The current code does not yet bind every semantic event field in signatures, authenticate actor-to-key relationships, implement PQ signing/verification, provide independent transcript witnesses, complete Monero multisig settlement, or enforce marketplace-specific Tor-only egress. Do not use it with real funds or production-sensitive orders.

## Research paper

The latest research direction is **CAET-QC v0.5** (12 December 2026). The title and scope distinguish HNDL confidentiality from historical signature authenticity and introduce complete-event binding, policy-governed migration canaries, independent transcript checkpoints, and historical assurance renewal.

- [CAET-QC v0.5 research companion](docs/paper/concept-paper-v0.5.md)
- [CAET-QC v0.5 protocol addendum (LaTeX)](docs/paper/caet-qc-v0.5-addendum.tex)
- [Full LaTeX paper source and compiled PDF package](docs/paper/README.txt)

## CAET-QC proposal

The proposed transcript event binds event ID, order ID, type, actor, role, sequence, timestamp, policy epoch, predecessor commitment, hash profile, and payload commitment to a canonical digest. Signatures must bind that complete digest. Verifiers must resolve keys through an authenticated registry and enforce role, revocation, and policy rules.

A local hash chain alone is not independently append-only: an operator controlling its only copy can rewrite the history. The v0.5 design therefore proposes signed Merkle checkpoints retained by independent witnesses, inclusion/consistency proofs, and timely assurance renewal before legacy cryptographic assurance degrades.

The term **post-quantum migration canary** means a PQ attestation attached to selected transcript events before PQ verification becomes mandatory. It is not a quantum-capability warning sensor. Hybrid signatures must use reviewed profiles; this project does not invent a signature combiner.

## Current implementation boundary

- Envelope construction, payload hashing, Ed25519 verification hook, algorithm identifiers and PQ signature slots are present as scaffold.
- Current Ed25519 verification binds the payload hash, not the complete semantic event body.
- The custom JSON serializer is not a full RFC 8785 implementation.
- Actor/key authentication and role authorization are not established by the current verifier.
- ML-DSA/SLH-DSA slots are placeholders; no PQ provider is configured.
- Independent checkpoints/witnesses are not implemented.
- Monero multisig and marketplace-specific Tor egress remain incomplete.

## Research references

- IETF RFC 9955 — Hybrid Signature Spectrums (2026)
- IETF RFC 9958 — Post-Quantum Cryptography for Engineers (2026)
- RFC 9162 — Certificate Transparency v2.0
- RFC 8785 — JSON Canonicalization Scheme
- NIST IR 8547 — Transition to Post-Quantum Cryptography Standards (October 2026)
- NIST FIPS 203, 204 and 205

## Engineering priority

1. Define the exact event schema and canonical encoding.
2. Sign and verify the complete domain-separated event digest.
3. Implement authenticated key registry, role authorization, revocation and recovery.
4. Add anti-replay and monotonic policy epochs.
5. Implement independent Merkle checkpoints, witnesses and consistency proofs.
6. Integrate vetted PQ providers with test vectors and independent review.
7. Validate Monero stagenet settlement and Tor-only egress separately.
