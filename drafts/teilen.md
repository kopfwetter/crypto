# Draft: sharing via an encrypted link

> **Status: draft, not implemented.** Planned for the "Sharing" add-on (see the funding application). Formats and
> parameters may change until it is implemented; only the version with test vectors is binding.

## Goal

A patient gives a psychiatrist or psychologist read access to an excerpt of her diary. The recipient needs no account. The
server only stores ciphertext and can't read it. Anyone who merely intercepts the link can't decrypt the content.

## Flow (sketch)

1. The client compiles the excerpt (period, contents; entries marked "only for me" are excluded) and encrypts it as a
   separate **share package**. The patient's DEK never leaves the device.
2. Two secrets are created:
   - `L`: 32 random bytes, Base64url in the fragment of the link (`…/s/<id>#<L>`), never reaches the server
   - `C`: a short code (e.g. 10 characters from the recovery key alphabet, 50 bits) that the patient passes on by another route
3. Key of the package: `K = Argon2id(C, salt = L, m = 64 MiB, t = 3, p = 1)` → HKDF → AES-256-GCM.
   The expensive Argon2id makes trying out codes impractical even with the link.
4. Identifier on the server: `id = hex(HKDF(L, "kopfwetter-app/share-id/v1")[0:16])`. The server knows `id`, expiry date,
   permitted number of openings and the ciphertext, but neither `L` nor `C`.
5. The server enforces expiry, opening limit and revocation; after that it deletes the package.
   Openings are logged with their time so that the patient can see them.

## Limits

- What has been read once can't be taken back. The app explains this before sharing.
- Whoever has the link **and** the code can read as long as the link is valid.
- The approach is purely symmetric and therefore doesn't depend on classical public-key algorithms (see `pqc.md`).

## Open questions

- Length and alphabet of the code; Argon2id parameters on recipients' weak devices
- Whether the server should require proof of `C` before delivering, without learning `C`
- Format of the package (JSON structure, padding to size classes as for records)
