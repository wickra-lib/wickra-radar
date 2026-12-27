# Security Policy

`wickra-radar` is analysis software: it computes early-warning signals over
market data and places no orders. It holds no order-secret material and opens no
authenticated connections — its perp feeds (via `wickra-exchange`) read only
public market data. The attack surface is therefore narrow — principally the
parsing of untrusted `RadarSpec` and event data as it crosses the C ABI and WASM
boundary. See [THREAT_MODEL.md](THREAT_MODEL.md) for the asset inventory and
trust boundaries.

## Supported versions

Security fixes land on `main` and ship in the next release. The latest one, `0.2.3`,
is the version that is supported.

| Version | Supported |
|---------|-----------|
| 0.2.3 (latest) | ✅ |

## Reporting a vulnerability

**Please do not open a public issue, pull request or discussion for security
problems.** Report privately through either channel:

- GitHub → the repository's **Security** tab → **Report a vulnerability**
  (private advisory), or
- email **support@wickra.org**.

Include a description, affected version/commit, reproduction steps and impact.

We acknowledge a report within 5 working days, agree a disclosure timeline, and credit
reporters who wish to be named once a fix ships.

## Scope

In scope: memory-safety or panic-across-FFI flaws in the C ABI hub and its
buffer protocol, denial-of-service through a hostile `RadarSpec` or event stream
(for example unbounded allocation while parsing), and any input that makes a
binding return a corrupted or non-deterministic alert. Out of scope: incorrect
indicator mathematics (a functional bug, not a vulnerability) and advisories in
third-party crates that are already tracked and triaged.

## Where a release comes from

GitHub keeps a signed record of the workflow run behind every crate, wheel, sdist,
NuGet package, jar and C ABI archive. Ask for it before you deploy one:

```bash
gh attestation verify <file> --repo wickra-lib/wickra-radar
```

On [Releases and supply chain](https://docs.wickra.org/Releases-and-Supply-Chain) you
find a sample answer, the way to check an npm package or the signed tag, and what is
allowed into the dependency tree.

## Vulnerability disclosure (VEX)

This repository ships a machine-readable VEX record in
[`osv-scanner.toml`](osv-scanner.toml), kept in lock-step with the cargo-deny
advisory ignore list in [`deny.toml`](deny.toml). Any advisory assessed as not
affecting `wickra-radar` is documented there with a reason, so downstream
scanners see an explicit, auditable justification rather than an unexplained
suppression.
