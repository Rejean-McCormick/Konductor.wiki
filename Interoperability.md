# Interoperability and Ecosystem

Konductor is generic and independently usable. Connections to other systems are optional adapters with real owner contracts, pinned versions and explicitly granted authority. No integration exists simply because a system is mentioned in the architecture.

## Ownership boundaries

| System | Intended role | Konductor boundary |
|---|---|---|
| Interaction Kernel (IK) | Interoperability protocol and handoff | Map adopted profiles to native commands and results; retain local execution authority |
| Orgo | Business work: cases, tasks, workflows, signals and domain UI | Execute a bounded AI mission; return evidence/receipt, never close a business case invisibly |
| Konfid | Security authority, identities, policy, grants and approvals | Consult owner-authorized decision ports; no invented superuser or duplicate policy authority |
| diK / Kristal | Lexical resolution, identity and provenance under adopted contract | Resolve referenced terms and revisions, not a competing canonical dictionary |
| Spek | Editorial/document production recipes and governance | Support bounded preparation and verification; publication remains separately authorized |
| Katalyse | Specialist innovation/research workbench | Optional capability through owner agreement |
| Konnaxion | Collaboration and domain context | Consume authorized references; no implicit state modification |
| MCP / A2A | Optional external tool/agent protocols | Adapt discovery, identity, schemas and results through local policy and mediation |

K041–K043 remain blocked for missing contracts in the current source snapshot. Do not advertise these as live integrations.

## Integration checklist

1. Identify owner and authorized scope.
2. Obtain the exact protocol, version, schemas, identity/credential audience and risk contract.
3. Define mappings to native references, commands, outcomes and effect operation IDs.
4. Pin tool/model versions and validate input/output shapes.
5. Build synthetic fixtures and negative tests, including denied scope, stale policy, ambiguous receipt and incompatible versions.
6. Run conformance tests with fake adapters.
7. Qualify a separately authorized staging environment; obtain independent review before activation.

## Multilingual architecture

The mission distinguishes interface, source, lexical and production locales. Content can be rendered or translated according to the selected language policy; identifiers, permission scopes, decisions, revisions, machine states, amounts and digests do not change with translation. A lexical match is not proof of identity or authority.

Owner references: `docs/architecture/05_SECURITE_ET_ECOSYSTEME.md`, `12_INTEROPERABILITE_ET_CAS.md`, and `docs/MULTILINGUE_ARCHITECTURE.md`.
