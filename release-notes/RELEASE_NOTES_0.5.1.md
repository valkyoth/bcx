# BCX 0.5.1 Release Notes

Status: unreleased

## Summary

BCX 0.5.1 corrects the ML-DSA-65 signature byte length used by
`bcx-crypto`. The fix also corrects the derived hybrid Ed25519 plus ML-DSA-65
length so conformant signatures are not rejected before provider dispatch.

## Changed

- Change ML-DSA-65 signature length from `3,293` bytes to `3,309` bytes.
- Change hybrid Ed25519 plus ML-DSA-65 signature length from `3,357` bytes to
  `3,373` bytes.
- Document the FIPS 204 and RFC 9964 basis in the crypto envelope comments.
- Update the pinned CI `cargo-deny` tool to `0.20.2`.
- Update the pinned CI `actions/checkout` action to `v7.0.1`.
- Move `bcx-crypto` to package version `0.5.1`.
- Move root `bcx` to package version `0.5.1` because its local `bcx-crypto`
  dependency pin changed.

## Security Review

This release fixes a pre-verification rejection bug. The old length constant
could reject conformant ML-DSA-65 signatures and hybrid signatures before any
cryptographic provider could verify them.

## Known Limitations

- `bcx-crypto` still provides metadata, envelope validation, and provider
  traits only. Production ML-DSA-65 provider implementation is scheduled for
  `v0.36.2`.
- Cryptographic conformance against external ML-DSA vectors is scheduled for
  `v0.37.0`.
