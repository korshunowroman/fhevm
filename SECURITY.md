# Security

## Reporting a Vulnerability

If you find a security related bug in fhevm projects, we kindly ask you for responsible disclosure and for giving us
appropriate time to react, analyze and develop a fix to mitigate the found security vulnerability.

To report the vulnerability, please open a draft
[GitHub security advisory report](https://github.com/zama-ai/fhevm/security/advisories/new)

## On-chain Access Control Checklist

Before deploying any FHE-enabled contract to mainnet, verify:

- [ ] `TFHE.allow(handle, msg.sender)` is called for every ciphertext
      result returned to users, otherwise they cannot request decryption.
- [ ] Sensitive `euint` handles are **not** emitted in events; event logs
      are public and while the handle itself is opaque, correlating handles
      across calls can leak metadata.
- [ ] The contract does not expose a public function that returns a raw
      ciphertext handle without checking caller authorisation via
      `TFHE.isAllowed(handle, msg.sender)`.
- [ ] Re-encryption keys are rotated if a KMS node key is suspected
      compromised (follow the KMS operator runbook).
## Reporting a Vulnerability

If you discover a security issue in fhevm, please **do not** open a public
GitHub issue. Instead, send a report to security@zama.ai with:

- A short description of the vulnerability
- Steps to reproduce (proof-of-concept Solidity snippet if applicable)
- Affected component (library-solidity / coprocessor / KMS / gateway)
- Estimated severity (critical / high / medium / low)

We aim to acknowledge all reports within 48 hours and provide a resolution
timeline within 7 days for critical issues.

