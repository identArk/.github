<p align="center">
  <img src="https://raw.githubusercontent.com/identArk/identark/main/assets/logo.jpg" alt="IdentArk" width="320">
</p>

<h1 align="center">IdentArk</h1>

<p align="center"><strong>Capabilities, not credentials, for AI agents.</strong></p>

<p align="center">
  <a href="https://identark.io">Website</a> ·
  <a href="https://x.com/identArk">X</a> ·
  <a href="https://www.linkedin.com/company/identark-io">LinkedIn</a> ·

  <a href="https://github.com/identArk/identark/discussions">Discussions</a>
</p>

---

When an AI agent can call an API, it usually holds the key to that API. Anything that
misleads the agent then gets the key. We build the layer underneath, so an agent acts
through a scoped, revocable capability instead: risky actions wait for a named person's
approval, and every decision leaves a record you can check afterwards.

## Open source

| Project | What it is | Install |
|---|---|---|
| [identark](https://github.com/identArk/identark) | Python SDK for the AgentGateway protocol | `pip install identark` |
| [identark-js](https://github.com/identArk/identark-js) | TypeScript SDK, kept at parity with Python | `npm install identark` |
| [identark-cli](https://github.com/identArk/identark-cli) | Command-line client for credentials and approvals | `pip install identark-cli` |
| [n8n-nodes-identark](https://github.com/identArk/n8n-nodes-identark) | n8n community node | `npm install n8n-nodes-identark` |

All four are MIT licensed, with zero runtime dependencies in the SDKs.

## Contributing

We review every pull request, and first-time contributors are welcome.

- **Start here:** issues labelled [good first issue](https://github.com/search?q=org%3AidentArk+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues)
  across the org. They say what to change and which file to change it in.
- **Comment on the issue to claim it**, so two people don't write the same patch.
- **Before a larger change**, open an issue first and agree the approach.
- Each repo's `CONTRIBUTING.md` has the setup and test commands. Commits are signed off
  under the [DCO](https://developercertificate.org/).

## Security

Report vulnerabilities privately to **security@identark.io**, not in a public issue.
See [SECURITY.md](https://github.com/identArk/.github/blob/main/SECURITY.md).
