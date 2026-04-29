# OpenWyrd

**Capability-URL messaging. Encrypted. Federated. One-shot.**

A wyrd is an encrypted artifact. You compose it, you get a URL, you share the URL. The recipient pastes the URL, decrypts in their browser, reads. No account. No feed. No algorithm. The host stores ciphertext and never sees the keys.

OpenWyrd MOP (Message Object Protocol) is the wire spec. Anyone can run a host. Anyone can write a client. Wyrds composed on one host open in any client pointed at any host. That's the whole point.

## Where to start

- **Spec** — [`openwyrd/mop`](https://github.com/openwyrd/mop) — read MOP-001 first.
- **Conformance suite** — [`openwyrd/mop-conformance`](https://github.com/openwyrd/mop-conformance) — empirical interop proof.
- **Reference TypeScript library** — [`openwyrd/mop-js`](https://github.com/openwyrd/mop-js) — `@openwyrd/mop` on npm.
- **Reference server** — [`openwyrd/sendwyrd`](https://github.com/openwyrd/sendwyrd) — what runs at sendwyrd.com.
- **Second implementation (Go)** — [`openwyrd/wyrd-go`](https://github.com/openwyrd/wyrd-go) — clean-room port; the interop proof is the point.
- **Project site** — [openwyrd.org](https://openwyrd.org)
- **Warrant canary** — [openwyrd.org/canary](https://openwyrd.org/canary)

## What this is not

A chat app. An inbox. A social graph. A feed. A platform. We are building a primitive — the relay layer for one-shot encrypted artifacts. Conversations happen elsewhere.

## Contributing

DCO sign-offs (`git commit -s`). No CLA. See each repo's `CONTRIBUTING.md`.

Security disclosures: `security@openwyrd.org` — PGP key fingerprint in each repo's `SECURITY.md`.
