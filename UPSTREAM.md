# Upstream synchronization

This fork tracks [Apple's SwiftNIO SSH](https://github.com/apple/swift-nio-ssh).
The `apple` remote points there; `upstream` continues to identify Joannis's fork.

The December 2026 synchronization merges Apple `main` at
[`787f7de9f6b952338cb4af7378fe12ad111c1804`](https://github.com/apple/swift-nio-ssh/commit/787f7de9f6b952338cb4af7378fe12ad111c1804)
into the fork's `3c2f35cafd0209cc442d91da58200a98dda64149` history.
Both histories are retained so later synchronizations can use the merge ancestry.

## Extensions retained from the fork

- Custom public keys, private keys, signatures, and algorithm registration. RSA
  cryptography is provided by the caller's implementation of these protocols.
- Separate public-key blob, signature, and user-authentication identifiers,
  including RSA SHA-256/SHA-512 certificate authentication names and aliases.
  RSA certificates retain the canonical `ssh-rsa-cert-v01@openssh.com` key blob.
- Custom key exchange algorithms and public key exchange results/signing APIs.
- Multiple MACs per transport cipher, MAC-specific key sizes and initialization,
  sequence numbers, and the payload-based transport encryption API.
- Trusted host/user certificate authorities, principal validation, configurable
  critical options, and certificate information in authentication delegates.
- Authenticated usernames on the SSH handler and child-channel option.
- Certificate timestamp validation across the full unsigned timestamp range.

## Compatibility changes inherited from Apple

- Swift 6.1 or newer is required, using Swift 6 language mode. Custom key and
  signature implementations must be `Sendable`; registries use locked value
  containers, and event-loop-owned state stays on its owning loop.
- `maximumPacketSize` describes a channel data payload, with separate framing
  headroom in the packet parser. The advertised receive window is 64 times that
  size, capped at `Int32.max`. Upstream packet bounds and MAC-length validation
  also apply to custom transports.
- Version parsing distinguishes clients from servers, bounds identification and
  banner lines, and excludes server banner lines from the key exchange hash.
  Both CRLF and LF identification line endings remain supported.
- Upstream authentication-attempt and buffering limits are retained, along with
  its current CI, benchmarks, and wider Swift Crypto dependency range.

## Validation

Run the complete suite, including the RSA certificate, custom algorithm, and
upstream parser/state-machine regressions:

```sh
swift test --explicit-target-dependency-import-check error \
  -Xswiftc -require-explicit-sendable -Xswiftc -warnings-as-errors
swift test -c release
```

On macOS, the suite includes a real RSA SHA-256 certificate authentication against
a temporary loopback OpenSSH server. It uses `ssh-keygen`, `sshd`, `nc`, and
`openssl`, and reports a skip if a required executable is unavailable.

Verified on macOS with Swift 6.4.2: all 420 tests pass in debug and release,
including the OpenSSH test. Strict debug checks also pass with both the previous
SwiftNIO 2.84.0 / Swift Crypto 3.12.3 resolution and a fresh SwiftNIO 2.106.0 /
Swift Crypto 5.2.0 resolution. The release suite uses the fresh resolution and
the same strict compiler flags. Swift formatting lint passes.
