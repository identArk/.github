# Security policy

This policy covers every public IdentArk repository: `identark`, `identark-js`,
`identark-cli` and `n8n-nodes-identark`. A repository may add its own
`SECURITY.md` with project-specific detail; where it does, that file applies.

## Reporting a vulnerability

Email **security@identark.io**. Do not open a public issue, pull request or
discussion for a suspected vulnerability.

Please include, as far as you can:

- the affected project and version;
- what an attacker gains, and the conditions needed;
- the steps or a minimal reproduction;
- any logs or output, **with secrets removed**.

Never include a real credential, token, customer record or signed URL in a
report. If you believe a live credential has been exposed, say so without
pasting it, and we will arrange a private channel.

## What to expect

- We aim to acknowledge a report within **3 working days**.
- We will tell you whether we can reproduce it, and what we intend to do.
- We will credit you in the release notes when a fix ships, unless you prefer
  otherwise.

IdentArk is a small team and these are open-source projects with no paid support
tier, so please read these as honest intentions rather than contractual
commitments.

## Scope

**In scope:** the published packages and their documented public APIs, and the
contents of these repositories.

**Out of scope:** the hosted control plane and dashboard (report those to the
same address, but they are not open source), third-party model providers and
vaults, and findings that require an attacker to already control the machine
running the SDK.

## Design boundary worth knowing

The SDKs and the CLI are untrusted clients. They do not make authorisation,
approval or audit decisions; the control plane does. A report showing that a
client can be made to *believe* it was authorised is interesting. A report
showing that a client can *grant* itself authority is a serious finding, and we
want to hear about it.

## Supported versions

These are alpha-stage projects. Security fixes are applied to the latest
released version of each package. Older versions are not patched.
