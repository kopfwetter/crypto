# Draft: post-quantum cryptography

> **Status: draft, not implemented.**

## Assessment

| Building block | Algorithm today | Quantum risk | Plan |
| --- | --- | --- | --- |
| Content | AES-256-GCM | low | stays |
| Password | Argon2id, HKDF-SHA-256 | low | stays |
| Sharing via link | symmetric (`teilen.md`) | low | stays symmetric |
| Permanent sharing with a practice | – | high with classical key exchange | hybrid |
| Pairing a new device | – | high with classical key exchange | hybrid |
| Transport | TLS via browser/Cloudflare | browsers negotiate X25519MLKEM768 | check configuration |

The "harvest now, decrypt later" risk: recorded key exchanges using classical public-key algorithms could later be broken
with quantum computers. Symmetric algorithms with 256-bit keys are hardly affected.

## Plan

- **Hybrid KEM:** X-Wing (X25519 + ML-KEM-768), draft-connolly-cfrg-xwing-kem. Fallback: hybrid KEMs from
  draft-ietf-hpke-pq. Hybrid follows the recommendation of the German BSI (TR-02102-1).
- **Library:** @noble/post-quantum (MIT), the same family as @noble/hashes and @noble/ciphers.
  WebCrypto ML-KEM where the browser offers it.
- **Versioning:** every share and every key carries an identifier of the algorithm
  (e.g. `kopfwetter-app/share-kem/xwing-v1`), so that algorithms can be replaced later.
- **Test vectors:** as for protocol v2, generated independently and verified against a second implementation.
