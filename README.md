# THE CITADEL: Development

### Follow an autonomous technology ecosystem as it takes shape

**Observe. Coordinate. Execute. Protect.**

The Citadel is an evolving technology ecosystem that brings intelligent systems, autonomous AI
agents and operational oversight together under one architecture, with clear responsibilities,
clear limits and human oversight.

This is the project's **public development repository**: the place to follow its progress. The
engineering work happens privately; what appears here is deliberately reviewed and released.

---

## What The Citadel aims to do

Most AI agent setups are a single system with broad access to everything. When it makes a mistake
or is manipulated, nothing stands between it and the rest of the environment.

The Citadel takes a different approach:

- **Oversight is separate from execution.** The parts that watch are not the parts that work.
- **AI agents do real work, within explicit limits.** Each one gets only what its task needs.
- **Failure is contained.** A component that goes wrong can be isolated while the rest keeps
  running.
- **Humans stay in charge.** Results are reviewed before they take effect, and recovery is a human
  decision.
- **It grows by connection.** Independent systems can join through defined interfaces without
  changing the core.

## The first rule

> **No AI agent is trusted to enforce its own security boundaries.**

Security in The Citadel is an architectural property, enforced by independent components and
infrastructure, never by relying on an agent's instructions or good behaviour.

| Principle | Meaning |
|---|---|
| **Least Privilege** | Components receive only the permissions their responsibilities require. |
| **Isolation** | A compromised component should not automatically compromise others. |
| **Controlled Communication** | Components talk only through defined, authorised interfaces. |
| **Separation of Duties** | No sensitive operation depends on one component holding unrestricted authority. |
| **Credential Protection** | Secrets are kept out of AI agent execution environments. |
| **Containment** | Components can be restricted, disconnected or terminated when compromise is suspected. |
| **Recoverability** | Components can be replaced and recovered without compromising the wider ecosystem. |

---

## Where the project is

**Stage 2 of 6: Architecture.** The Citadel is in planning and design.

- [`ARCHITECTURE.md`](ARCHITECTURE.md): the divisions, components and how work flows, with diagrams.

- [`ROADMAP.md`](ROADMAP.md): what's done, what's in progress, what's next.
- [`CHANGELOG.md`](CHANGELOG.md): what has changed, release by release.

---

## How this repository works

| | Private engineering repository | This repository |
|---|---|---|
| Purpose | Design, build, test, secure | Explain, demonstrate, document progress |
| Contains | Full architecture, source, infrastructure, security design | Overview, public architecture, updates, sanitised diagrams, selected code |
| Updated | Continuously | Deliberately, after review |

Nothing is mirrored automatically. Every public release is a reviewed export.

---

## Contributions & Commercial Use

The Citadel is an independently developed project and **is not accepting outside contributions**.

Visibility of this repository does not grant permission to reproduce, redistribute, modify, or
commercially exploit any of its contents. See [`LICENSE`](LICENSE).

For commercial licensing, partnerships or technical collaboration, contact the project owner.

Security issues: please follow [`SECURITY.md`](SECURITY.md) and report privately.

---

**Welcome to The Citadel.**
