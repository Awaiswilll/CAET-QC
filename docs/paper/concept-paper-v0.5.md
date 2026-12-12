# CAET-QC v0.5 — Protocol specification and P0 prototype report

## Title
**CAET-QC: Crypto-Agile Escrow Transcripts with Post-Quantum Migration Canaries for Peer-to-Peer Marketplaces**  
*A verifiable evidence architecture for decentralized commerce on dweb.*

**Version:** 0.5 — 12 December 2026

## Abstract
CAET-QC is a proposed evidence protocol for recording P2P marketplace events with canonical encoding, complete-event cryptographic binding, explicit algorithm and policy identifiers, hash-linked history, and independently witnessed checkpoints. A migration canary is a PQ attestation attached to selected events before PQ verification is mandatory; it is not a quantum-computing early-warning signal and does not itself prove long-term authenticity.

The paper separates (1) HNDL exposure of confidential delivery data from (2) future forgery or loss of confidence in legacy public-key signatures used for historical evidence. PQ key establishment and encryption address the first; PQ signatures, trusted timestamps, witnessed checkpoints, and timely assurance renewal address the second.

The inspected P0 prototype provides local GUI/API surfaces, envelope/hash-chain scaffolding, an Ed25519 verification hook, and PQ algorithm slots. It does not yet bind every semantic event field in the signature, authenticate actor-to-key bindings, implement PQ signing/verification, operate independent witnesses, complete Monero multisig settlement, or enforce Tor-only egress. The protocol is a research proposal, not a production security system.

## Research contributions
1. **Complete-event transcript model:** bind event ID, order ID, type, actor, role, sequence, timestamp, policy epoch, predecessor commitment and payload commitment.
2. **Policy-governed migration canaries:** explicit classical, canary, hybrid-required and PQ-primary acceptance profiles with anti-stripping and anti-downgrade requirements.
3. **Transcript assurance renewal:** signed checkpoints, independent witnesses, consistency/inclusion proofs, and renewal before old cryptographic assurance becomes unreliable.
4. **P0 implementation and evaluation boundary:** distinguish implemented GUI/API scaffolding from unimplemented cryptographic and operational controls.

## Key protocol definition
Let the immutable semantic body be:
`B_i = <version, event_id, order_id, type, actor, role, sequence, timestamp, policy_epoch, previous_event_hash, hash_profile, payload_ref, payload_digest>`.

Let `C14N` be a single selected deterministic encoding profile. The event digest is:

`D_i = H_hash_profile("CAET-QC:event:v1" || C14N(B_i))`.

Signatures bind this complete domain-separated digest. A verifier resolves key IDs through an authenticated key registry and validates actor identity, role, event type, key status/revocation and policy epoch. A signature over the payload hash alone is insufficient.

## Verification policy
| Profile | Acceptance |
|---|---|
| Classical | Accept approved classical signature only when key, role and policy epoch validate; not PQ-resistant. |
| Canary | Verify and record PQ attestation on selected events; missing canary must not be reported as a verified hybrid event. |
| Hybrid-required | Reject if either required component is missing, invalid, stripped or bound to a different digest. |
| PQ-primary | Reject classical-only evidence; enforce approved PQ profile and revocation policy. |

Use reviewed hybrid-signature profiles; CAET-QC does not invent a combiner or allow arbitrary algorithm pairs.

## Transcript assurance renewal
A local hash chain can be rewritten by an operator who controls its only copy. At checkpoint intervals, compute a Merkle root over ordered event commitments. Publish a signed checkpoint containing transcript ID, sequence range, root, policy epoch, hash profile and timestamp. Independent witnesses retain and sign checkpoints. Clients can request inclusion and consistency proofs. A migration passport links prior checkpoints, old/new algorithms and key IDs, activation time, policy epoch and predecessor passport.

A later PQ signature cannot prove that an event existed at its claimed earlier time unless a trustworthy contemporaneous commitment exists. If an old key is suspected compromised, its signature alone cannot authorize recovery.

## Threats added in v0.5
- Signature stripping and hybrid downgrade.
- Policy rollback and replay.
- Key substitution and unauthorized actor roles.
- Event equivocation and conflicting transcript histories.
- Historical forgery after legacy signature assurance degrades.
- HNDL of encrypted payloads, treated separately from signature authenticity.
- Witness collusion/outage and endpoint compromise.

## Current implementation boundary
- The inspected `crypto-agility.cjs` verifies the payload hash rather than a digest binding every semantic event field.
- Its custom recursive serializer is not a complete RFC 8785 implementation.
- Actor-to-key authentication and role authorization are not established by the verifier.
- ML-DSA/SLH-DSA slots are placeholders; no PQ provider is configured.
- Independent checkpoints/witnesses are not implemented.
- Monero multisig and marketplace-specific Tor egress remain incomplete.

Do not use the P0 prototype with real funds or production-sensitive orders.

## Evaluation plan
Measure field/payload tampering, signature stripping, downgrade, replay, key substitution, equivocation, canonicalization interoperability, checkpoint renewal, PQ signature latency/size, checkpoint/proof size, witness availability, Tor egress leaks and Monero stagenet failure recovery. Report real measurements, test counts, commit SHA, library/provider versions, hardware, configuration and raw artifacts. Do not invent results.

## Literature added
- IETF RFC 9955 — *Hybrid Signature Spectrums* (2026).
- IETF RFC 9958 — *Post-Quantum Cryptography for Engineers* (2026).
- IETF RFC 9162 — Certificate Transparency v2.0.
- RFC 8785 — JSON Canonicalization Scheme.
- NIST IR 8547 — Transition to Post-Quantum Cryptography Standards (October 2026).
- NIST FIPS 203, 204 and 205.

## Novelty boundary
Hash chains, Merkle trees, signatures, hybrid signatures, timestamps and transparency logs are established techniques. The proposed CAET-QC contribution is their integration in an escrow-specific lifecycle: complete-event binding, role-aware authorization, policy-epoch-governed migration canaries, independent checkpoint witnessing and historical assurance renewal. Formal comparison and adversarial validation remain future work.
