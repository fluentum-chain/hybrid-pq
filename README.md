# hybrid-pq

Hybrid post-quantum cryptography for Go, extracted from
[`fluentum-chain/fluentum`](https://github.com/fluentum-chain/fluentum).

Licensed under Apache-2.0. See [LICENSE](LICENSE).

## Status

This is unaudited research software. Do not use it to protect production
assets or anything of value.

## Packages

- `sig` (`github.com/fluentum-chain/hybrid-pq/sig`): hybrid signatures that
  combine ML-DSA-65 (FIPS 204) and Ed25519. A signature verifies only when
  both halves verify. The wire format, exported API, test vectors, ACVP
  tests and fuzz tests are the same as `crypto/hybrid` in `fluentum`.
- `kem` (planned): hybrid key encapsulation combining ML-KEM and X25519,
  intended for peer-to-peer connections.

## Quickstart

```sh
go get github.com/fluentum-chain/hybrid-pq/sig
```

```go
package main

import (
	"crypto/rand"
	"fmt"

	"github.com/fluentum-chain/hybrid-pq/sig"
)

func main() {
	pub, priv, err := sig.GenerateKey(rand.Reader)
	if err != nil {
		panic(err)
	}
	msg := []byte("hello")
	signature, err := sig.Sign(priv, msg)
	if err != nil {
		panic(err)
	}
	fmt.Println(sig.Verify(pub, msg, signature) == nil)
}
```

## Test

```sh
go test -race ./...
```

Published test vectors are in `testdata/pq-vectors/`. They contain no
private keys.

## Links

- Fluentum: [github.com/fluentum-chain/fluentum](https://github.com/fluentum-chain/fluentum)
- Website: [fluentum.tech](https://fluentum.tech)
- Contact: [info@tgi.biz.id](mailto:info@tgi.biz.id)
