# IPCEI-CIS Hackathon November 2026 @ SAP Innovation Center Potsdam

In November 2026, the Platform Mesh team joined a hackathon sprint as part of the ongoing [NeoNephos Foundation](https://neonephos.org) and [ApeiroRA](https://apeirora.eu) collaboration under the [IPCEI-CIS](https://ipcei-cis.eu) initiative.

This time, the focus were on technical capabilities to making Platform Mesh more approachable - for people trying to understand what it is, for service providers trying to onboard, and for users navigating their own access. We worked across four tracks: writing a Platform Mesh Manifesto, building a scaffolding tool for service providers, exploring cross-provider service bundling, and fixing how users discover the accounts available to them.

## Platform Mesh Manifesto

Even among maintainers, explaining what Platform Mesh is and equally what it is *not*, has proven harder than it should be. Users and potential adopters repeatedly told us they struggled to understand how Platform Mesh could help them. 

We wrote the Platform Mesh Manifesto as a durable reference point: a document that sets out the definition, purpose, benefits, and use cases in plain terms. It is intended both as a Getting Started point for new anyone evaluating whether Platform Mesh fits their use case.

[Read the Manifesto →](https://platform-mesh.io/docs/v26.11/concepts/platform-mesh-manifesto.html)

## Service Provider Flow

Onboarding a new service provider to Platform Mesh has been painful. The documentation was hard to follow and providers were requesting dedicated support sessions just to get started. This signaled that the barrier was too high.

We tackled this on multiple fronts:

**Provider Scaffolding Tool**: Taking inspiration from [Kubebuilder](https://github.com/kubernetes-sigs/kubebuilder), we built a proof-of-concept that generates a standard provider template. Rather than assembling boilerplate manually from documentation, a new provider can get a working starting point immediately.

**Short-Lived Tokens via OIDC**: Platform Mesh's current credential model is not compatible with Just-in-Time / Just-Enough Access (JIT/JEA) principles. The credentials are longer-lived than they should beand we did a PoC integrated with an OIDC-based authentication issuing short-lived tokens.

**Multi-PM Awareness**: We started work on components aware of multiple Platform Mesh instances (multi-kcp), enabling de/multiplexing across deployments and opening the door to more federated topologies.

[pr →](https://github.com/platform-mesh/architecture/issues/68)

## Service Bundling

Publishing and consuming a single service is straightforward. But real-world applications often need several services from different providers working together: a database, an email account, a cache. Orchestrating this across provider boundaries is where things get complicated.

Cross-provider interactions are technically possible in Platform Mesh today. However, the hackathon surfaced several gaps that need addressing before bundling is production-ready:

- **Documentation**: the provider onboarding docs need to be rewritten before bundling can be used reliably in practice.
- **Sync agent complexity**: kcp's sync agent can handle multi-provider orchestration, but it is painful to configure. A larger rewrite is planned.
- **Trust management**: providers currently need to exchange public keys to set up cross-provider interactions — a kcp limitation being worked on upstream. Getting trust boundaries right is critical: granting permission to order one MeinSQL instance from a provider should not give that provider access to all other MeinSQL databases.
- **Generic bundles**: composing something like "WordPress on any MeinSQL provider" is still an open problem. Without careful design, a service provider could steer orders toward preferred or more expensive partners. NeoNephos' ORD was raised as a promising fit for solving this — credit to Fraunhofer for that input.

## Account Discovery

The Portal gives full access to organisation owners and members, but everyone else gets a 403 on the Accounts page. The only workaround was receiving a deep link from someone who already had access - not a sustainable model.

We submitted PRs to fix this by listing accounts within the virtual workspace, so users can see exactly what they have access to without needing a workaround.

[platform-mesh/platform-mesh #759 →](https://github.com/platform-mesh/platform-mesh/pull/759)

[platform-mesh/portal-ui-lib #706 →](https://github.com/platform-mesh/portal-ui-lib/pull/706)
