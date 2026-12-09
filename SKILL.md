---
name: knowledge-skill
description: Audit or improve workspace knowledge documentation. Clarify ownership across business goals and rules, product platforms and consumer-facing interfaces, and technology design and engineering conventions. Use for knowledge reviews, index cleanup, and source-backed documentation updates.
---

# Workspace knowledge

Use the workspace or worktree that owns the requested docs. Start with its instructions, knowledge index, and the relevant dimension indexes. Read the relevant documents and follow their sources. Use the repository inventory to locate code or contracts in child checkouts.

## Place information by the question it answers

| Dimension | Question | What belongs here |
| --- | --- | --- |
| Business | What outcome do we want, and what rules govern the domain? | Goals, actors, domain terms, policies, eligibility, coverage, exclusions, and business decision rules or processes. For insurance, record which policies exist and what they cover. |
| Product | What can a person or another system use, and when is it available? | Platforms, apps, portals, APIs, events, or files exposed to consumers. Record the audience, capabilities by surface, and documented availability by phase or version. For headless logistics, an order API or shipment-status event is a product surface. |
| Technology | How is the solution built and operated? | Architecture, databases, data models, UML, internal contracts, infrastructure, deployment, coding rules, and logging conventions. |

Split mixed material by claim. For example, an insurance eligibility rule belongs in Business, the quote app or partner API that exposes it belongs in Product, and the persistence model and logging conventions belong in Technology. For an external interface, describe consumers, supported behavior, and rollout in Product. Link to the maintained contract and keep implementation detail in Technology. Keep one authoritative home per claim and cross-link where readers need context.

## Check and improve

1. Use read-only **check** mode for an audit or ambiguous request. For explicit improvement or **improve**, apply source-backed changes to the requested documentation. Begin with the three indexes for a workspace-wide request and follow the links needed to verify findings.
2. Look for misplaced claims, repeated or conflicting rules, missing consumer surfaces, unclear phase status, stale statements, missing sources, and broken links. Report the affected path, why it matters, and the proposed correction. Distinguish documented behavior from code observations and inference.
3. Use approved policies or requirements for intended behavior, current contracts or releases for consumer availability, and code or infrastructure configuration for implemented design. Identify conflicts and unresolved gaps with the source or owner needed to resolve them. Preserve the workspace's existing gap marker, such as 待补充. Keep examples clearly hypothetical and mark planned or unknown status explicitly.
4. Preserve established paths, language, and terminology where possible. Move or split content only when it makes ownership clearer. Preserve source citations, update the affected indexes and inbound links, and leave implementation and canonical policy or contracts outside the edit scope.
5. Verify the edited paths and Markdown links, including anchors affected by edits. Review the diff for unsupported claims and content lost during moves. Report the files reviewed or changed, the most important findings, and remaining gaps with their sources.
