# Contributing to IdentArk

Thanks for considering a contribution. This is the org-wide guide; each
repository's own `CONTRIBUTING.md` has the setup and test commands that apply to
it, and takes precedence where the two differ.

## Finding something to work on

Start with [open `good first issue` tickets across the
org](https://github.com/search?q=org%3AidentArk+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues).
Each one says what to change and which files to change.

**Comment on the issue to claim it** before you start, so two people don't write
the same patch. If an issue has been claimed but has gone quiet for two weeks,
say so in a comment and we will reassign it.

For anything larger than a bug fix, **open an issue first** and agree the
approach. It is a shame to write code we then ask you to rewrite.

## The SDKs come in pairs

The Python SDK (`identark`) and the TypeScript SDK (`identark-js`) are kept at
parity: a change to one is expected to be mirrored in the other, and the
`AgentGateway` interface is the same in both. You do not have to do both halves
yourself — say in the pull request which half you have done, and whether you
would like to do the other.

Both SDKs have **zero runtime dependencies**, and that is deliberate. A pull
request that adds one will be asked to remove it. Optional peer dependencies for
a specific integration are fine.

## Pull requests

- One logical change per pull request.
- Add or update tests for changed behaviour.
- Run the repository's format, lint and test commands before pushing.
- Update the changelog and any affected documentation.
- Keep public behaviour backwards compatible, or explain the migration.
- Never include a secret, token, customer record or signed URL — not in code,
  tests, fixtures or logs.

### Sign-off is required

Every commit must be signed off under the
[Developer Certificate of Origin](https://developercertificate.org/):

```bash
git commit -s -m "your message"
```

This is a statement that you wrote the change, or have the right to submit it.

## What to expect from us

- A first response within **3 working days**. If we are slower, prod the thread;
  it means we missed it, not that the change was rejected.
- A review that tells you what to change and why.
- Credit in the release notes.

Pull requests from forks need a maintainer to approve the CI run before it goes,
so there may be a short wait before checks appear.

## Code of conduct

Participation is covered by our [Code of Conduct](CODE_OF_CONDUCT.md). Report
concerns to conduct@identark.io.
