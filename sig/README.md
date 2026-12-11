# Hybrid signatures

ML-DSA-65 (FIPS 204) and Ed25519. A signature verifies only when both
halves do. The first four bytes are a version, a scheme id, and flags
that must be zero, so a later scheme can use a new id.

This package is the same code as `crypto/hybrid` in
[`fluentum-chain/fluentum`](https://github.com/fluentum-chain/fluentum).

Go 1.26.11 has no `crypto/mldsa` package. ML-DSA-65 comes from
`github.com/cloudflare/circl`, which is BSD-3-Clause. The Ed25519 half
uses the standard library.

Published vectors are in `testdata/pq-vectors/`. They do not contain
private keys.
