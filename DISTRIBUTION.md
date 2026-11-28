# Orch® Public Distribution Model

> **DRAFT — OORM-2 DISTRIBUTION ALIGNMENT. NOT EFFECTIVE OR APPROVED FOR PUBLICATION.**
>
> This proposed revision explains the intended Orch Open Runtime Model. The no-fee runtime rights described below are **not yet operative**: they depend on approval and lawful publication of the final [Orch Runtime EULA](./RUNTIME-EULA.md) and its applicable official release inventory. Until then, the license terms currently in force continue to govern. This guide does not itself grant or change any rights.

## Summary

The proposed Orch public distribution model combines three distinct elements:

1. **Open-source integration materials:** public components expressly licensed under Apache License 2.0 may be used, modified, and distributed under that license.
2. **Publicly available, proprietary runtime binaries:** exact, officially released sealed Orch WebAssembly runtime binaries are intended to be downloadable and usable at no runtime license charge, including for ordinary commercial and production applications. Their underlying source code remains proprietary.
3. **Separately authorized rights and optional services:** independently offered general-purpose runtime platforms, official certification, specialized standalone distribution, custom runtime modifications, and premium enterprise services remain subject to applicable separate permissions or agreements.

The overall strategy may be called the **Orch Open Runtime Model**, but the sealed runtime is **not open-source or open-weight software**. Public access to an executable is different from access to its source code or permission to modify it.

## License and Authority Boundaries

This document is a plain-language explanation, not an additional copyright license, patent license, trademark license, certification, service agreement, or independent grant of production, hosting, or redistribution rights.

Consult the documents applicable to the material or service in question:

- [LICENSE.md](./LICENSE.md) — informational index of applicable licenses.
- [LICENSE-APACHE.md](./LICENSE-APACHE.md) — Apache License 2.0 terms for expressly covered materials.
- [RUNTIME-EULA.md](./RUNTIME-EULA.md) — governing runtime license **only when its applicable final version has been approved and made effective**.
- [COMMERCIAL.md](./COMMERCIAL.md) — information about separately licensed rights and optional offerings; it does not independently change runtime permissions.
- [TRADEMARK.md](./TRADEMARK.md) — applicable Orch trademark and official-identity guidance.

The relevant operative license, lawful separate agreement, and applicable law govern the rights and obligations they cover. Neither this guide nor the license index overrides those instruments. Where this guide describes proposed rights, it must be read as **future-model drafting context**, not as a statement that an unfinished EULA is already effective.

## Distribution Layers

| Material, right, or offering | Intended public availability | Applicable terms or boundary |
| --- | --- | --- |
| Public integration materials expressly designated Apache-licensed | Publicly available | Apache License 2.0 |
| Exact official sealed Orch runtime binaries | Public download and no-fee ordinary use, once approved | Final operative Orch Runtime EULA and release-specific inventory |
| Accompanying sidecars, notices, verification files, and third-party components | As individually authorized for each release | Their expressly applicable license designations and release conditions |
| Exact-binary distribution inside qualifying applications and delivery chains | Intended to be permitted without a separate ordinary-use fee | Runtime EULA's artifact, notice, integrity, and distribution conditions |
| General-purpose runtime-platform services and specialized standalone distribution | Additional permission may be needed | Applicable separately granted rights or written agreement |
| Certification, managed verification, enterprise support, and other premium offerings | Optional or separately authorized | Applicable service, certification, or other agreement |

Public availability by itself does not determine an artifact's license, establish official certification, or make an unfinished release inventory authoritative.

## Apache-Licensed Public Integration Layer

Public proxies, SDK interfaces, loaders, adapters, examples, documentation, integration utilities, and similar materials may be included in Orch's Apache-licensed integration layer **when they are expressly designated as covered by Apache License 2.0**.

Recipients may use, modify, and redistribute those covered materials under Apache License 2.0, including its applicable notice and attribution requirements. Other public files may have different licenses; their presence in a public repository or package does not make them Apache-licensed by default.

The Apache license for integration materials does not automatically apply to the proprietary sealed runtime binary or to every file distributed beside it. Conversely, the proprietary runtime EULA does not automatically supersede the separate licenses of public verification code, notices, or third-party materials.

## Proprietary Official Runtime and Release Inventory

Under the proposed model, the **Official Runtime** consists of exact, unmodified sealed Orch WebAssembly binaries identified by an authorized Official Release. The applicable release-specific inventory (described in the proposed EULA as **Schedule A**) identifies which exact binaries and, if any, accompanying sidecars are governed by the proprietary Runtime EULA.

An `orch*.wasm` filename alone is not proof of official status or license applicability. The official release's artifact identity, applicable license version, and any required notices or verification materials must be checked against the completed release inventory.

Runtime fingerprints, manifests, policy materials, provenance records, integrity files, public verification tools, and other sidecars are **not automatically proprietary EULA artifacts** merely because they accompany a runtime binary. Their own release designations and licenses determine their treatment.

The intended public distribution does **not** grant access to Orch's proprietary runtime source code, permission to reproduce protected implementation material in altered binaries, or authority to call an independently created runtime official. Public consumer verification materials, where approved and distributed, are for checking artifact identity; they do not confer signing authority, official host status, or certification.

## No-Fee Ordinary Runtime Use — Proposed Model

Once the final EULA is operative for an Official Release, the intended no-fee grant covers ordinary uses of its exact official runtime binaries, including:

- Learning, education, research, evaluation, prototyping, development, and testing.
- Internal business operations and production applications.
- Proprietary and open-source products, customer-facing software, and revenue-generating applications.
- Ordinary application-specific SaaS, including cloud-hosted and multi-tenant applications and customer-configurable workflows within the application's product domain.
- Application-specific embedded software and device deployments, subject to the applicable license and safety requirements.

Under that intended grant, an otherwise qualifying business should **not** need a separate paid runtime-execution license merely because it charges its customers, runs the binary in production, hosts an application, or distributes its own product.

The proposed base license does not require a **paid Orch account, per-execution royalty, or mandatory paid Orch-operated subscription** solely to exercise ordinary runtime-use rights. Actual host dependencies, applicable local verification requirements, and any offline-operation claims must still be established for the particular release; this guide does not promise that every runtime build operates fully offline or without technical dependencies.

The intended release-stability rule would protect a compliant recipient's rights for a lawfully obtained official release against retroactive narrowing merely because new terms are posted for later releases. Future downloads, updates, maintenance, and support remain separately governed by the applicable release terms and agreements.

## Exact-Binary Application Redistribution — Proposed Model

The intended EULA would permit reasonable internal copying, caching, backup, and mirroring of exact official artifacts for permitted deployments. It would also allow **exact, unmodified official runtime binaries to accompany a qualifying larger application or application-specific device deployment**, including through:

- Application installers and downloadable software packages.
- Containers, deployment images, appliances, and application-bearing devices.
- Commercial applications distributed by a software vendor or OEM.
- Registries, resellers, CDNs, and delivery intermediaries acting in the application-specific distribution chain.

The proposed conditions include preserving byte-for-byte runtime identity, providing the applicable EULA and completed release inventory before or with delivery as required, retaining mandatory notices and integrity/provenance materials, observing separately licensed components' terms, and avoiding misleading claims of official certification or endorsement.

Under the proposed direct-rights approach, a lawful downstream recipient receives the runtime permissions available under the operative EULA **directly from the licensor**, not by an application vendor's invented sublicense. Receipt or installation alone does not establish acceptance of additional contractual promises. Any obligations that legally require assent must be supported by an effective agreement process where applicable.

**Application redistribution is not the same as independently selling or operating a standalone runtime distribution service.** The intended ordinary grant does not extend to an unrelated public mirror, runtime-only catalog or marketplace, runtime resale service, or altered proprietary binary distribution outside the operative license's express permissions. An application-specific installer or intermediary is not disqualified merely because it uses a registry, CDN, cache, or automated download mechanism; the actual distribution route and its applicable terms matter.

## Ordinary Applications Versus Reserved Runtime Platforms

An **Ordinary Application or SaaS** uses Orch to provide its own application-domain functionality. It may charge customers, expose application APIs, run in the cloud, serve many tenants, or allow customer-defined workflows within that product domain without becoming a separately licensed general-purpose runtime platform on those facts alone.

The proposed **General-Purpose Runtime Platform** category is narrower. It concerns an independently offered service that **both** provides third parties with independently provisioned or controlled Orch runtime execution resources **and** allows substantially general-purpose workloads outside the provider's own identifiable application domain. The actual offering matters more than its label or billing model.

Where one business offers an ordinary SaaS product and a separately marketed, general-purpose Orch execution service, the intended reserved-rights analysis applies to the general-purpose offering rather than automatically converting the ordinary application into a paid category.

Additional permission may be required for a reserved general-purpose runtime platform; independently marketed standalone runtime hosting or distribution; authorized custom or modified runtime builds; confidential source access; white-label rights outside qualifying application distribution; or official certification and host status. **An OEM's shipment of an unchanged binary within a qualifying application-bearing device is not reserved solely because the OEM sells the device.**

Enterprise support, security coordination, extended maintenance, service-level agreements, indemnification, managed verification, and certification services may be available under separate agreements. They are not automatically required for ordinary no-fee execution. See [COMMERCIAL.md](./COMMERCIAL.md) for offering information once that guide is aligned with the final operative EULA.

## Third-Party Applications, Open-Source Projects, and Auxiliary Modules

Developers may independently create applications, adapters, SDK extensions, integrations, tools, examples, and Auxiliary Modules using lawful published or host interfaces. Their independently developed software may be distributed under proprietary or open-source terms of their choosing, subject to other applicable rights and licenses.

Under the proposed redistribution grant, including an exact official runtime binary in an otherwise qualifying open-source or proprietary application is not prohibited merely because the application's own code uses another license. The runtime **remains separately proprietary**: an application license cannot relicense the runtime, transfer its source code, authorize altered official binaries, or confer Orch certification.

Independently developed applications, workflows, configurations, business logic, Auxiliary Modules, data, prompts, and outputs do not become Orch property merely through runtime use. Likewise, runtime use alone is not proposed to grant Orch permission to collect, sell, train on, or reuse private customer data. Any optional service involving such data requires its own applicable terms and disclosures.

Public interfaces and the relevant technical release documents still govern lawful integration and applicable runtime capabilities. Compatibility does not authorize a third party to bypass protected controls or falsely represent independent work as an official Orch runtime.

## Official Identity, Compatibility, and Certification

Orch® is a registered trademark of Jacob Perez, the project owner. The precise marking and permitted uses in any published material remain subject to applicable trademark law and the final [TRADEMARK.md](./TRADEMARK.md) terms.

Truthful, non-misleading compatibility descriptions such as **“compatible with Orch”**, **“an integration for Orch”**, or **“a toolkit for Orch”** may be appropriate when supported by actual compatibility and used consistently with the trademark policy.

Such descriptions do not automatically confer official status. Claims such as **“Official Orch”**, **“Certified for Orch”**, **“Orch-approved”**, or an equivalent endorsement or certification claim require actual authorization; technical compatibility or successful artifact verification alone does not supply that authorization.

Lawful independent compatible implementations and permitted interoperability activities are distinct from unauthorized copying of protected proprietary runtime implementation material. The proposed distribution model does not prohibit all independent competing implementations or truthful public benchmarking merely because they concern Orch compatibility.

## Practical Examples Under the Proposed Model

| Scenario | Intended treatment once the relevant EULA is operative |
| --- | --- |
| **Apache-only integration:** A developer modifies expressly Apache-licensed adapter or SDK files. | Permitted under Apache License 2.0, including its conditions; no proprietary runtime license is inferred for those files. |
| **Local evaluation:** A developer downloads an exact official binary for learning and testing. | No-fee use within the applicable runtime grant. |
| **Commercial SaaS:** A company sells a customer-support workflow application powered by Orch, with customer configuration bounded to that application's features. | Ordinary commercial/SaaS use; no runtime-execution fee solely because it is hosted or paid. |
| **Application container or OEM device:** A vendor ships an unchanged official binary within its software container or application-bearing appliance, with the required notices. | Intended qualifying application redistribution; no special OEM fee solely because of the seller or package format. |
| **General-purpose hosted runtime:** A provider sells independently provisioned Orch execution environments for arbitrary customer workloads outside a specific application domain. | Reserved platform offering; separate rights may be required. |
| **Open-source integration:** A community toolkit uses documented public interfaces and, if it includes an exact official binary, distributes it as part of a qualifying application with required release materials. | Independent integration is allowed within applicable rights; qualifying exact-binary distribution follows the proprietary EULA, not the toolkit's code license. |
| **Standalone runtime mirror or altered binary:** A third party independently markets a runtime-only download mirror or ships a modified binary bearing an official claim. | Not included in the proposed ordinary redistribution grant; other applicable rights or law must be assessed separately. |
| **Independent compatible runtime:** A developer builds a separate implementation without copying protected Orch code and truthfully states compatibility. | No automatic official identity or certification; lawful independent development and compatibility claims are evaluated under applicable law and trademark rules. |

These examples illustrate the intended business distinctions, **not independent permissions**. Actual rights depend on the operative EULA, the relevant artifact and release inventory, separately applicable licenses, valid agreements, and law. A regulated industry label alone does not establish that every application is barred; the applicable safety-critical terms and specific use matter.

## Quick Reference

| Question | Intended answer |
| --- | --- |
| Is Orch's public integration layer open source? | Expressly Apache-licensed integration files are open source under Apache License 2.0. |
| Is the sealed Orch runtime open source or open weight? | No. The official binary is intended to be publicly accessible and no-fee, but its source remains proprietary. |
| Can an ordinary business use the runtime in production or SaaS? | Yes, under the proposed no-fee model after the final operative EULA takes effect and subject to its terms. |
| Can an application distribute the exact runtime binary? | Intended to be permitted for qualifying application distributions under the operative EULA's conditions. |
| Can anyone modify the proprietary binary or operate a standalone runtime mirror? | Those permissions are not part of the proposed ordinary grant; applicable law and separate authorization may affect particular cases. |
| Does a compatible project become official or certified? | No. Official identity and certification require actual authorization. |
| Does this guide itself change any legal rights? | **No.** Until the final EULA and release are properly approved and published, existing operative terms remain controlling. |

---

© 2026 Jacob Perez. Orch® is a registered trademark of Jacob Perez. All rights reserved.

> **DRAFT — NON-OPERATIVE.** This document is a proposed explanatory replacement for `orch/DISTRIBUTION.md` only. It must not be published as current licensing guidance until OORM-1 is approved and applied, its examples and links are reconciled with the actual final EULA and release inventory, and all required legal and public-release approvals have been obtained.
