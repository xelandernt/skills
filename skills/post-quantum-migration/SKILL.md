---
name: post-quantum-migration
description: Audit and migrate quantum-vulnerable cryptography. Use for NSA post-quantum migration, CNSA 2.0 readiness, hybrid TLS and ML-KEM, AWS/CDK/Pulumi, NGINX, and FastAPI/Uvicorn deployments, or when evaluating certificates, signing, VPN, SSH, and key wrapping for quantum exposure.
---

# Post-Quantum Migration

## Workflow

Default to static inspection and existing evidence. Get approval before running project code (including IaC synth or preview), reading live environments, or probing endpoints. Use pinned local tools and scoped credentials for approved checks; never deploy or modify live settings as part of an audit.

1. **Map the deployed paths.** Inspect CDK/Pulumi definitions and lockfiles, generated templates or previews, live settings when available, NGINX config, container images, runtime TLS libraries, and client configuration. Trace DNS and SNI through the CDN, gateway, load balancer, origin, and application. Include outbound SDK, database, and HTTP connections, private endpoints, VPN, and SSH where relevant. Record where TLS terminates and distinguish plaintext, passthrough, and re-encrypted hops. An AWS service's control-plane API is not its workload endpoint. For a full audit, also follow browser/native clients, identity, data and recovery, the source-to-release pipeline, and operational access. Use the lifecycle checklist to mark non-applicable and unknown surfaces explicitly.
2. **Inventory cryptography by purpose.** Record key establishment, peer authentication (including mTLS), certificate chains and trust roots, application/firmware/artifact signatures, public-key encryption or wrapping, and symmetric storage separately. For non-network assets, record the producer, consumers/verifiers, lifespan, and recovery dependencies. Prioritize traffic that can be captured now and must remain confidential, then long-lived trust and devices that are hard to update. Treat existing weaknesses such as plaintext or disabled verification on their own merits.
3. **Choose the baseline and verify support.** Default to practical migration with compatibility. If NSS or another mandate applies, report alignment separately against the exact approved profile and timeline. For each remedy, verify the current provider documentation, region/partition/endpoint type, pinned IaC schema, runtime crypto library, and peer compatibility. If documentation or deployment evidence is missing, narrow the claim rather than assuming coverage. Report provider limitations and IaC gaps instead of inventing knobs.
4. **Recommend the smallest correct change.** Prefer enabling a documented policy or updating the actual TLS client or terminator. Keep certificate/hostname verification, mTLS, existing trust controls, and recovery paths intact. Distinguish offering hybrid, negotiating hybrid in one connection, and requiring it for all clients; TLS 1.3 alone proves none of those. Do not equate any of them with post-quantum authentication or compliance. Prepare a small patch or configuration diff on request; do not deploy automatically.
5. **Validate and plan rollout.** Inspect `cdk synth`, `pulumi preview --diff`, or `nginx -t` as appropriate. Confirm effective settings after an approved rollout. Verify the negotiated group for the real peer and route with logs or a certificate-verified canary. For a required group, verify a matching fresh handshake succeeds and otherwise equivalent classical-only peers fail across plausible groups and older protocol versions. First prove the classical test setup works against a compatibility endpoint. Check alternate transports, routes, session resumption, pre-policy session tickets, and 0-RTT separately before claiming enforcement. Test original client compatibility, mTLS, error rates, and rollback before increasing scope. A direct probe proves that tested path can negotiate the group; use workload evidence before claiming it does so in production.

## Report

Start with the highest-risk paths, then provide one finding per hop or cryptographic purpose:

| Asset / hop and purpose | Exposure / priority | Owner and current evidence | Exact change or blocker | Verification and rollout |
| --- | --- | --- | --- | --- |

Label evidence explicitly: **hybrid observed**, **pure PQ observed**, **classical observed**, **capability/config only**, **not verified**, **not supported** (cite provider evidence), or **no TLS**. Name the group and peer for each observation. Record permitted fallback separately; don't mark a missing log as classical. Include source links, checked date and component versions. For a required profile, give a separate alignment assessment and what remains unproven; do not certify compliance.

## Reference Map

- [Threat model and standards](references/threat-model.md): NSA scope, cryptography inventory, migration priorities, and signing/storage.
- [Application lifecycle](references/application-lifecycle.md): frontend, clients, identity, services and data, third parties, and operations.
- [Build and release](references/build-release.md): source control, CI identity and runners, dependencies, artifacts, provenance, signing, and deployment gates.
- [AWS service coverage](references/aws.md) and [AWS IaC recipes](references/aws-iac.md): edge, origins, AWS APIs, VPN/SSH, PKI, CDK and Pulumi.
- [Amazon Cognito](references/aws-cognito.md): managed login, OAuth/JWKS, service APIs, token signatures, federation, and custom domain TLS policy.
- [NGINX and Python](references/nginx-python.md): ingress, verified upstream TLS, FastAPI/Uvicorn, outbound clients, and handshake tests.
