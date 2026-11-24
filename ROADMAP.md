# Roadmap

The Citadel is released to the public in six stages. Each stage adds to this repository once the
underlying work is designed, built and reviewed privately.

| Stage | Focus | Public content | Status |
|---|---|---|---|
| 1 | **Foundation** | What The Citadel is and what it aims to accomplish | Done |
| 2 | **Architecture** | Introduce the ecosystem's divisions and how they relate | **In progress** |
| 3 | **Security** | Isolation, boundaries and containment | Planned |
| 4 | **Development** | Individual components as they are built | Planned |
| 5 | **Demonstrations** | The system working | Planned |
| 6 | **Releases** | Selected code and usable components | Planned |

## Now

- Defining the core architecture, responsibilities and interfaces.
- Writing the security model, threat model and permission model.
- Planning the dedicated environment The Citadel will run in.

## Done

- Project vision and principles.
- Architecture, requirements and security documentation drafted (private).
- Repository structure and development practices established.
- Public development repository launched.
- Architecture overview published ([`ARCHITECTURE.md`](ARCHITECTURE.md)).

## Next

- Stage 3: explain isolation, boundaries and containment.
- Begin building the oversight layer, so monitoring exists before anything executes.

## Problems The Citadel is trying to solve

- **AI agents with too much access.** How can agents do meaningful work without holding broad,
  standing permissions?
- **Agents policing themselves.** How do you enforce limits on an agent that can be manipulated by
  what it reads?
- **One failure taking everything down.** How do you contain a compromised component without
  stopping the whole system?
- **Invisible autonomy.** How do you keep every automated action visible and traceable to a human
  decision?
