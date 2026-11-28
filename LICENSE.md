# Orch® License Index

> **DRAFT — OORM-2 LICENSE ALIGNMENT. NOT APPROVED FOR PUBLICATION.**
>
> This proposed index describes the intended Orch Open Runtime Model. It does not modify any currently applicable license or independently grant rights. Final publication requires approval and application of the operative Orch Runtime EULA.

Orch® uses a **multi-license distribution model** that distinguishes Apache-licensed public integration materials, proprietary sealed runtime artifacts, and separately contracted premium rights and services.

This document is an informational license index. Rights and obligations are determined by the applicable license or separate agreement, not by this summary.

For a plain-language explanation of the distribution model, see [DISTRIBUTION.md](./DISTRIBUTION.md).

---

## 1) Apache License 2.0

**Applies to:**

Public integration materials expressly designated as licensed under Apache License 2.0.

Depending on their individual license designations, these materials may include:

- Public API proxies and integration interfaces
- SDKs, adapters, and integration utilities
- CLI tools
- Examples and documentation
- Other expressly Apache-licensed public integration materials

The presence of a file in the public Orch distribution does not, by itself, establish that it is Apache-licensed.

Apache License 2.0 permits use, modification, and redistribution of covered materials subject to its terms.

See the full license text: [LICENSE-APACHE.md](./LICENSE-APACHE.md).

---

## 2) Orch Runtime EULA

**Applies to:**

Official sealed Orch WebAssembly runtime binaries and accompanying materials expressly identified as governed by the Orch Runtime EULA in the applicable official release inventory.

The Runtime Artifact Set may include:

- Official, unmodified `orch*.wasm` runtime binaries identified by the applicable release
- Accompanying sidecars expressly designated as EULA-governed

Runtime manifests, notices, fingerprints, provenance materials, verification components, policy materials, and other accompanying files are **not automatically governed by the Runtime EULA** merely because they are distributed with the runtime.

Their applicable licenses and required accompanying materials must be identified through the official release inventory and the relevant individual license designations.

### Intended Runtime Licensing Model

Under the proposed Orch Open Runtime Model, the applicable Runtime EULA would permit qualifying recipients to:

- Download and execute official runtime binaries without a runtime license fee
- Use the runtime for development, testing, education, and research
- Use the runtime for internal business operations
- Deploy the runtime in ordinary commercial and production applications
- Operate ordinary proprietary and open-source applications or SaaS products powered by Orch
- Include exact, unmodified official runtime binaries in qualifying application distributions, subject to applicable conditions

The sealed runtime remains **proprietary and source-protected**.

A no-fee execution grant does not provide proprietary source-code access, permission to modify or redistribute altered runtime binaries, or authorization to claim official certification or endorsement.

Standalone third-party runtime redistribution services and separately offered general-purpose runtime platforms remain subject to the restrictions and reserved-rights provisions of the applicable Runtime EULA.

See [RUNTIME-EULA.md](./RUNTIME-EULA.md) for the controlling terms once the proposed agreement has been approved and made operative.

---

## 3) Separately Contracted Rights and Premium Services

Orch may offer separate agreements for rights or services beyond the ordinary runtime grant, including:

- General-purpose Orch runtime platform hosting rights
- Specialized standalone or white-label runtime distribution rights
- Authorized custom runtime builds or proprietary source arrangements
- Official certification and certification-mark permissions
- Managed verification and enterprise assurance
- Enterprise support, service-level agreements, maintenance, and indemnification

**Ordinary commercial or production execution does not, by itself, require a paid enterprise agreement under the intended no-fee model.**

A qualifying ordinary SaaS application does not become a separately licensed general-purpose runtime platform merely because it charges customers, uses cloud hosting, or supports application-specific configurable workflows.

For premium offerings and separately licensed rights, see [COMMERCIAL.md](./COMMERCIAL.md), subject to its coordinated OORM-3 revision.

---

## Summary Table

| Component or Service | Applicable License or Agreement |
| --- | --- |
| Public integration materials expressly designated Apache-licensed | Apache License 2.0 |
| Official sealed runtime binaries and expressly designated proprietary accompanying materials | Orch Runtime EULA — proposed no-fee ordinary-use model |
| Other separately licensed files and third-party components | Their expressly applicable licenses |
| Separately reserved runtime-platform, specialized distribution, or certification rights | Separate written agreement where required |
| Optional enterprise support and premium services | Applicable service agreement |

The applicable license and approved release inventory determine the actual rights and conditions for each component.

This index does not independently grant copyright, patent, trademark, runtime modification, redistribution, certification, or hosting rights.

---

© 2026 Jacob Perez. Orch® is a registered trademark of Jacob Perez. All rights reserved.
