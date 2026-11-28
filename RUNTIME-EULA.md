# Orch Runtime End-User License Agreement (EULA)

## OORM-1 — Counsel Draft v4

> **DRAFT — FOR PROJECT-OWNER AND QUALIFIED LEGAL COUNSEL REVIEW ONLY. NOT EFFECTIVE; NOT APPROVED FOR PUBLICATION.**
>
> **Status:** Proposed integrated legal terms only, incorporating the project owner's no-fee publicly available, proprietary-binary business direction. This draft is not an operative offer or grant; a license takes effect only following exact-text legal and owner approval, an approved release-specific inventory, and authorized publication. It does not modify any currently applicable Orch Runtime EULA.
>
> **Unresolved before legal approval:** Qualified counsel's classification and enforceability review of copyright-license conditions, contract-only restrictions, and distribution channels; patent rights (§2.6); corporate succession (§7.5); liability allocation (§13); feedback submission and assent mechanics (§6); legal-notice destinations (§17); registered-mark usage; and verified release-specific Schedule A, technical behavior, and publication prerequisites. No bracketed term is adopted merely by inclusion here.
>
> **Draft date:** October 20, 2026  
> **Proposed effective date:** [TO BE SET UPON APPROVAL AND PUBLICATION]  
> **Licensor:** Jacob Perez (“Licensor”)  
> **License identifier/version:** [APPROVED LICENSE IDENTIFIER AND VERSION; SELECT BEFORE PUBLICATION]  
> **Covered release:** Each specific Official Release identified in a completed **Schedule A** distributed with that release.

This End-User License Agreement (“Agreement”) is intended to govern only the proprietary, sealed Orch WebAssembly runtime binaries and specifically designated accompanying files identified in the applicable completed Schedule A (the “Runtime Artifact Set”). Materials expressly licensed under Apache License 2.0 or another distinct license remain subject to those terms. **The intended model makes exact official executable binaries available to the public without a runtime license fee, including for ordinary commercial and production use, while keeping the underlying implementation and source code proprietary.** This is a **no-fee proprietary-binary license**, not an open-source or open-weight license.

**Direct public copyright permission; separate contractual obligations.** If and when an Official Release and this Agreement are lawfully approved and published, Section 2 is intended to grant eligible recipients—including lawful downstream recipients—direct, no-fee copyright permissions for specified exact binaries and specified acts of reproduction and distribution. These permissions are limited by the objectively stated artifact, copying, and distribution boundaries of Section 2. Distributors do not sublicense Orch's proprietary Runtime. Terms that regulate conduct beyond those copyright permissions, or impose independent personal promises, liabilities, or forum obligations, bind a recipient contractually only if a legally effective agreement exists. Receipt, download, installation, or execution alone is not represented as conclusive proof of assent. Nor does labeling a restriction a “license condition” automatically make its violation copyright infringement.

**Assent and enforcement design (counsel review required).** Section 2 identifies the proposed boundaries for the public copyright grant. Sections 4, 7, 9, 11–13, and 17 distinguish copyright scope, independent legal restrictions, and obligations that may require contractual assent. Counsel must validate this division for each relevant distribution route; this document cannot itself create an acceptance interface or prove assent. Where Licensor relies on additional contractual duties in a controlled distribution flow, use conspicuous terms and an unambiguous affirmative acceptance with lawfully maintained evidence. Authorized downstream recipients should not be required to register or click through merely to exercise the public copyright permissions. Distribution mechanics, release identification, and notice accessibility must be independently verified before publication.

---

## 1. Definitions

1. **“You,” “Recipient,” or “Licensee”** means an individual or legal entity exercising the permissions offered by this Agreement in a manner permitted by law. Where a person purports to assent for an entity, that person must have authority to bind the entity; absent such authority, any purported entity assent has only the effect provided by applicable law.

2. **“Official Release”** means a Runtime release expressly identified by Licensor as official through its authorized release designation and a completed, verified Schedule A associated with that release. Schedule A may accompany this Agreement in an approved release without establishing an additional license family. A similar name, interoperable implementation, third-party repackaging, or unauthorized mirror does not make a binary official.

3. **“Official Runtime” or “Runtime”** means an exact, unmodified, sealed Orch WebAssembly binary whose filename and cryptographic digest are identified as proprietary Runtime artifacts in that Official Release's Schedule A. This definition does not include independently compiled, reconstructed, modified, or purportedly compatible runtimes.

4. **“Covered Sidecar”** means an accompanying manifest, provenance record, integrity or attestation file, notice, or other specific file individually designated in Schedule A as governed by this Agreement. Mere co-location with an Official Runtime does not make a file a Covered Sidecar.

5. **“Runtime Artifact Set”** means the Official Runtime binaries and Covered Sidecars listed as EULA-governed in the completed Schedule A for the same Official Release.

6. **“Separately Licensed Materials”** means integration files, SDK shims, loaders, examples, documentation, utilities, dependencies, notices, or other components explicitly identified in Schedule A or their own files as governed by Apache License 2.0 or other distinct terms. This Agreement does not supersede those licenses.

7. **“Ordinary Application or SaaS”** means a product or hosted service that uses the Official Runtime to perform the provider's own application-specific functionality, including customer-defined workflows or extensions bounded by that application's functional domain. A service can remain an Ordinary Application or SaaS even if it is proprietary, public, multi-tenant, paid, embedded, cloud-hosted, or used in production.

8. **“General-Purpose Runtime Platform”** means an independently offered service that **both** (a) provides third parties with independently provisioned or controlled Orch runtime environments, general-purpose execution endpoints, or workload-hosting capacity **and** (b) permits those third parties to run arbitrary or substantially general-purpose workloads outside the provider's identifiable application-specific product domain. The actual functionality and principal customer offering govern; independently advertising runtime execution or hosted Orch capacity, rather than application outcomes, is relevant evidence. Charging money, multi-tenancy, cloud deployment, ordinary application APIs, customer-configurable workflows within an application domain, or using the Runtime as an implementation detail are insufficient by themselves. A mixed offering is evaluated separately for its ordinary application component and any independently offered general-purpose platform component.

9. **“Permitted Application Distribution”** means distribution of exact Official Runtime binaries solely as components of an identifiable larger software application or application-specific device deployment, including an installer, container, deployment image, appliance, or associated lawful delivery chain through distributors, resellers, registries, and service intermediaries, in compliance with Section 2. The fact that the application, appliance, or device is sold or made by an OEM does not alone convert this distribution into a reserved OEM right. An independently marketed standalone Runtime binary service, catalog, or mirror is not a Permitted Application Distribution.

10. **“Release Materials”** means the completed Schedule A and the specific legal notices, licenses, artifact-identification information, and mandatory verification files that Schedule A identifies for that Official Release. Separately licensed files continue under their separate licenses.

11. **“Auxiliary Module” or “Custom Module”** means an independently developed plugin, adapter, accelerator, helper, external WASM module, or integration that uses lawful published or host interfaces to communicate with an Official Runtime.

12. **“Reserved Platform Rights”** means rights to operate a General-Purpose Runtime Platform or to engage in other activities reserved by Section 16 and not granted by Section 2.

13. **“Separate Agreement”** means a written agreement with Licensor granting identified rights or services beyond those conferred by this Agreement. Ordinary permitted commercial production use does not alone require a Separate Agreement.

14. **“Applicable Release Terms”** means this license version and the completed Schedule A lawfully associated with a specific Official Release at the time the relevant permission is obtained. A subsequently published license cannot retroactively amend these terms merely by being posted.

## 2. No-Fee License Grant; Permitted Use and Distribution

**Copyright permission scope.** This Section offers copyright permissions only for the specific Official Runtime artifacts identified by an approved Official Release and the copying and distribution activities expressly described in Sections 2.1–2.4. Conditions relevant to those acts include exact-binary integrity, required release materials, preservation of notices, and the permitted distribution context. Permission to execute an authorized copy is expressly included as a commercial assurance, but this Agreement does not assume that every execution-only or operational restriction implicates a copyright owner's exclusive rights. Activities not granted here may require separate authorization **where a copyright permission is legally required**, a legally effective contract **where a covenant is being enforced**, or an independent legal basis. Counsel must validate this classification before publication.

### 2.1 Direct no-fee copyright permission

For an approved and published Official Release, subject to applicable law and the expressly stated limits and conditions on the copyright permissions, Licensor grants directly to each eligible Recipient a worldwide, non-exclusive, royalty-free permission to obtain the exact Official Runtime binaries from official Orch sources or a lawful Permitted Application Distribution, install them, reproduce them as authorized in Sections 2.2–2.4, and execute them for personal, educational, research, evaluation, development, testing, internal-business, production, commercial, proprietary, customer-facing, embedded, and Ordinary Application or SaaS uses. This permission does not transfer ownership of a binary's protected intellectual property or grant access to proprietary source code.

**Official binary downloads and ordinary execution are intended to be publicly accessible at no runtime-license charge and without a mandatory paid account, per-execution royalty, commercial production agreement, or Orch-operated subscription.** This remains true when the otherwise permitted application is proprietary, revenue-generating, cloud-hosted, customer-facing, included in a product, or operated in production. A distinct General-Purpose Runtime Platform or independently reserved right is not included in this grant.

### 2.2 Internal copying and application deployment

You may make exact copies of the applicable Runtime Artifact Set as reasonably necessary for permitted installation, execution, application-specific deployment, storage, backup, internal testing, internal mirroring, caching, disaster recovery, and environments under Your control. Including an unchanged Runtime binary inside a larger application, installation package, container, device, or image is not a modification of that binary merely because its packaging changes.

### 2.3 Distribution as part of an application delivery chain

You may distribute exact, unmodified Official Runtime binaries and their necessary Release Materials as part of a Permitted Application Distribution to customers, deployment operators, resellers, OEM application/device distributors, registries, content-delivery networks, and intermediaries delivering that application, without a separate runtime license fee or specialized OEM permission **solely because the binaries accompany a sold application, container, device, or appliance**. This permission is subject to all of the following conditions:

1. The distributed proprietary binary is byte-for-byte identical to the corresponding binary designated in Schedule A, and any mandatory identity, verification, and integrity files identified there are preserved.
2. You include or make reasonably accessible **before or with delivery** the applicable Agreement version, completed Schedule A, copyright notices, relevant third-party notices, and mandatory Release Materials identified in Schedule A, including for offline delivery.
3. The application and distribution materials distinguish the distributor's marks and products from Orch and do not claim certification, endorsement, partnership, or authorization not actually granted.
4. No distributor purports to grant a sublicense, source-code access, modification right, or broader official-runtime rights than Licensor grants. An application distributor may impose separate terms on its own product but may not characterize those terms as superseding the direct license for the Official Runtime.
5. The delivery chain preserves separately licensed components' license terms, notices, and legally required third-party attributions.
6. An intermediary distributing the Runtime does so solely in the context of delivering a permitted application or pursuant to another express authorization, and not as an independently marketed general-purpose Runtime product or service.

### 2.4 Downstream direct rights and onward distribution

A downstream Recipient lawfully receiving an exact Official Runtime through a Permitted Application Distribution receives its relevant Section 2 copyright permissions directly from Licensor and may execute and copy the Runtime within Sections 2.1–2.2. The recipient may further distribute exact copies **only** as part of another Permitted Application Distribution meeting Section 2.3, or under a Separate Agreement or other permission provided by law. These direct rights do not depend on the distributor sublicensing, assigning, or possessing more rights than those granted to it.

A CDN, registry, reseller, or similar intermediary may make incidental copies and deliveries reasonably necessary to facilitate an identified Permitted Application Distribution. Such delivery does not itself become a General-Purpose Runtime Platform or a prohibited standalone mirror. An intermediary may not grant runtime source, modification, altered-binary distribution, independent standalone-mirror, certification, or other rights reserved by Licensor. Each delivery chain must include or reasonably provide the applicable EULA, Schedule A, and required notices; **receipt by itself is not proof of a separate contract with Licensor**. Any additional assent-dependent obligations must be supported by a legally effective process where they are intended to apply.

### 2.5 Exclusions and reservation

The Section 2 grant **does not authorize reproduction, preparation or distribution of altered proprietary runtime binaries**, independent standalone public runtime mirroring or catalogs, runtime-only resale outside approved delivery channels, or copying/distribution of Official Runtime artifacts to supply an independently marketed General-Purpose Runtime Platform outside Permitted Application Distribution. These are scope limitations on the **proposed copyright permissions for protected acts**, not a claim that all operation of a service without a copyright-relevant act is infringement. The permitted incidental copies of Sections 2.2–2.4 remain permitted. Licensor controls official source, official release designation, and official distribution channels.

Separately, the business model reserves the right to authorize a General-Purpose Runtime Platform, official certification, proprietary source access, and other additional rights under Section 16. Whether and how a prohibition on an otherwise lawfully possessed binary's **execution-only use** in a particular service can bind a nonassenting user must be determined under applicable law; the contractual covenant in Section 4.2 cannot be presumed to bind that user. Nothing here removes rights supplied independently by law. **[COUNSEL/OWNER DECISION: approve an enforceable implementation of this platform boundary without broadening the definition of ordinary SaaS or weakening the public grant.]**

### 2.6 Patent rights — **open owner/patent-counsel decision; proposed narrow grant, NOT APPROVED**

> **[OPEN LEGAL DECISION — DO NOT PUBLISH WITH THIS NOTE. Counsel must confirm whether to adopt a patent grant, delete it, or replace it with approved language; evaluate patent portfolio, third-party rights, beneficiaries, combinations, and termination.]**
>
> **[PROPOSED CLAUSE, IF APPROVED:]** To the extent Licensor owns or controls patent claims and has the right to license them, Licensor grants each compliant Recipient a worldwide, non-exclusive, royalty-free patent license under only those claims necessarily infringed by the Recipient's authorized reproduction, distribution, or execution of the unmodified Official Runtime **as furnished by Licensor and used as permitted under Section 2**. The grant does not extend to third-party patent claims, independently modified runtimes, or combinations whose infringement is not necessarily caused by the Official Runtime as furnished. No representation is made that any third-party patent rights are cleared. Any patent-specific termination or defensive-termination terms require separate counsel approval.

## 3. Ownership; Applications, Data, and Intellectual Property

The Runtime Artifact Set is licensed, not sold. Licensor and applicable third parties retain ownership of their respective proprietary intellectual property. This Agreement does not transfer title to, disclose, or license proprietary source code, nor does it grant Orch trademarks except for lawful, truthful identification and any separately authorized use.

Using the Official Runtime does not, merely through that use, assign to Licensor ownership of a Recipient's independently created software, applications, workflows, graphs, configurations, prompts, business logic, models, integrations, Auxiliary Modules, customer data, or outputs. Those rights remain governed by the relevant parties' rights, third-party licenses, and law.

This Agreement by itself does not authorize Licensor to collect, sell, train on, or reuse a Recipient's private data, prompts, or outputs merely because the Recipient installs or runs the Runtime. Any separately provided service that processes such material must be governed by its own applicable disclosures, agreements, and laws.

Use of public compatibility information or truthful identification of interoperability does not amount to Licensor certification or endorsement.

## 4. Restrictions; Proprietary Integrity and Official Identity

### 4.1 Boundaries of the public copyright permission

Subject to applicable statutory exceptions and separately granted rights, **Section 2 does not grant copyright permissions** to:

1. Reproduce or distribute a modified, patched, reconstructed, or derivative binary incorporating protected Orch Runtime implementation material, or distribute a binary falsely described as the byte-identical Official Runtime.
2. Reproduce or distribute official binaries outside the activity, delivery, artifact-integrity, and notice conditions expressly stated in Section 2, including intentional removal of mandatory copyright and license notices from copies being distributed.
3. Reproduce or distribute the Runtime independently as a standalone public Runtime mirror, marketplace, runtime-only product, or as the licensed artifact component of a separately offered General-Purpose Runtime Platform outside the express Section 2 scope.

These limitations identify activities **not affirmatively licensed by Section 2**, rather than deciding in advance whether a particular act infringes copyright. The legal effect of any condition depends on the conduct and controlling law. Section 2 still permits ordinary applications, application-specific SaaS, application-delivery intermediaries, exact-artifact redistribution within application delivery chains, and authorized internal copying.

### 4.2 Separate contractual covenants and independent legal protections

**Only if a Recipient is bound by legally effective contractual assent**, and subject to non-waivable law and express separate permissions, that Recipient additionally agrees not to:

1. Intentionally defeat documented runtime-integrity, authorization, security, or applicable policy-enforcement mechanisms, except where applicable law protects the particular conduct.
2. Use the Runtime as a direct safety-critical control component in violation of Section 11.
3. Operate the reserved General-Purpose Runtime Platform business described in Section 16 without the necessary Separate Agreement, insofar as this is an independent use-related covenant rather than an act of unauthorized copying or distribution.
4. Deliberately falsify protected release identity or claim official Orch certification, endorsement, or partnership without authorization.

Separate trademark, copyright, anti-circumvention, confidentiality, competition, consumer, and other laws may supply remedies for particular conduct independently of contract; no such remedy is presumed merely because this Section describes it. **An unassented recipient is not deemed contractually bound by this Section simply because it lawfully received the Runtime.** Counsel must determine the exact enforcement and remedy basis for each covenant in the intended jurisdictions and delivery routes.

### 4.3 Lawful interoperability and truthful reporting

No provision expands Orch's ownership to independent, noninfringing implementations, independently developed Auxiliary Modules, or third-party applications. Statutory rights and applicable non-waivable reverse-engineering and interoperability exceptions remain unaffected. Truthful descriptions of compatibility and nonmisleading benchmarks or performance reporting are not categorically prohibited. Neither public binary availability nor truthful compatibility constitutes official Orch certification, admission, or endorsement.

## 5. Third-Party Components; License Separation; Release Identity

Each Official Release must be associated with a **completed and verified Schedule A** identifying the exact filenames, artifact digests, and license designations of (i) proprietary Official Runtime binaries, (ii) EULA-governed Covered Sidecars, (iii) Separately Licensed Materials present in the release, and (iv) notices and verification materials required for permitted redistribution. Runtime-binary SHA-256 digests are required to identify exact official artifacts. The approved release process must maintain a stable, independently verifiable association of the license text/version, Schedule A, release identifier, and distributed bytes. **No document or schedule may be required to contain its own final digest within the bytes over which that digest is calculated.** A full-document digest, when used, must be recorded in an independently maintained approved release record or equivalent existing release evidence rather than inserted circularly into that same document.

Any particular file expressly licensed under Apache License 2.0 or another third-party license remains governed by that license. The mere presence of such a file alongside a Runtime does not convert it into proprietary licensed material. If this Agreement conflicts with the express separate license for such a file, the separate license governs that file; this Agreement continues to apply to the designated proprietary Runtime Artifact Set.

**An incomplete, contradictory, or unpublished Schedule A must not be treated as a completed legal inventory or as proof that all release artifacts are covered.** Before publication, the project owner, legal reviewer, and release owner must reconcile the schedule against approved release bytes. **Proposed good-faith-recipient safeguard:** if a legitimately authorized Official Release is publicly identified and distributed with a clerical error in its otherwise completed schedule, a later correction should not, solely because of that clerical error, retroactively deprive a compliant recipient of the no-fee permissions lawfully obtained for the correctly identifiable Official Runtime. The error must be corrected in a verifiable release record, with an accurate notice of the correction. This proposed safeguard does **not** classify an unauthorized binary as official, authorize unlisted proprietary components, or waive other legal requirements. **[COUNSEL DECISION: validate and finalize the effect of schedule errors and corrections.]**

## 6. Voluntary Feedback

Feedback is optional and is never a condition of obtaining or exercising the Section 2 no-fee Runtime permissions. “Feedback” means suggestions, improvements, or bug reports knowingly submitted for Orch through a channel that clearly identifies their intended feedback status; it does not include data generated by ordinary runtime operation.

**Proposed feedback permission—subject to a legally effective submission mechanism:** When a submitter who has the necessary rights knowingly submits Feedback through a channel with conspicuous applicable feedback terms and effectively grants the stated permission, Licensor receives a non-exclusive, worldwide, perpetual, irrevocable, royalty-free license to use, reproduce, adapt, incorporate, and distribute that Feedback in Orch products and services. The existence of this clause alone, or Licensor's mere receipt of information, does not prove consent to this grant. Where no such permission is established, Licensor may use the submission only to the extent otherwise authorized by law or agreement. **[OWNER/COUNSEL/OPERATIONS DECISION: approve and implement the applicable feedback intake and assent route before relying on this grant.]**

Feedback excludes customer or application data, prompts, outputs, confidential information, and material processed solely because the Runtime was used. Security-vulnerability reports covered by coordinated-disclosure terms and materials governed by a separate nondisclosure agreement are not automatically unrestricted Feedback. Do not submit third-party protected confidential material without authority.

## 7. Term; Material Breach; Cure; Downstream Continuity

### 7.1 Duration and independent sources of rights

For each Official Release, Section 2's direct copyright permissions are intended to continue for recipients who lawfully obtain the identified artifacts and remain within the granted scope and applicable conditions. Lawful prior use is not retroactively unauthorized by publication of later terms. A separate contractual covenant applies only where the relevant Recipient effectively assented; a contract's existence or breach must not be inferred merely from downloading or running an Official Runtime. The status and enforceability of all rights remain subject to controlling law.

### 7.2 Conduct beyond the copyright grant

A reproduction, distribution, or preparation of a protected derivative artifact that falls outside Section 2 and lacks another legal authorization is **not licensed by Section 2**. Licensor may pursue available statutory remedies for such conduct, subject to the facts, statutory exceptions, and applicable law. This statement is not an automatic cancellation of all previously granted permissions for other compliant acts, and a dispute or allegation alone does not establish infringement. **[COUNSEL DECISION: identify any further enforceable loss-of-permission rule for nonassenting recipients; do not imply that use-only covenants alone supply copyright termination.]**

### 7.3 Contractual material breach; notice and opportunity to cure

For a Recipient who is subject to an enforceable contract incorporating the applicable terms, Licensor may terminate **that Recipient's applicable contractual rights** for material breach only if the breach remains uncured **30 calendar days after the Recipient actually or legally effectively receives** reasonably specific written notice under Section 17, except where controlling law or a separately approved enforceable clause authorizes a different result. The notice should identify the affected conduct and release, reasonably available cure actions, and how to respond. A timely complete cure, to the extent reasonably possible, prevents termination solely because of that cured breach. Whether termination of a particular contractual right also affects independent public copyright permissions is a separate counsel-reviewed legal question and is not assumed here.

If a breach cannot be fully reversed, remedies depend on the conduct and law. Licensor may pursue lawful immediate judicial or statutory relief for ongoing infringement, identity falsification, protected-source misuse, or irreparable harm without presenting the request as an automatic waiver of this contractual notice-and-cure rule. No mandatory recipient registration, telemetry, or address-collection system is created.

### 7.4 Effects and downstream continuity

After legally effective termination of a specific right, the affected Recipient must cease conduct no longer authorized by that right. An enforceable contract may require deletion or return of copies where applicable; no provision requires destruction of material the Recipient is independently entitled to retain by law or another valid license. Previously lawful conduct does not become retroactively unauthorized, and accrued remedies are preserved only to the extent available under law.

A distributor's breach or termination does **not automatically end** separately obtained direct Section 2 permissions of compliant downstream recipients who lawfully obtained an Official Runtime and its Applicable Release Terms. A downstream recipient's own rights, legal basis, and conduct must be evaluated separately. A distributor must stop its own unauthorized acts but may not purport to revoke independent rights granted by Licensor.

### 7.5 Corporate succession — **owner and counsel approval required**

**[OPEN OWNER/COUNSEL DECISION — Proposed continuity rule, not approved:]** A compliant company may transfer lawfully held copies of exact Official Runtime artifacts in an authorized sale of the relevant application or business, merger, or reorganization. A successor lawfully receiving those copies may independently exercise the direct copyright permissions available to it under the Applicable Release Terms, without obtaining ownership of the proprietary Runtime or inheriting any non-transferable contractual service, source, trademark, or certification right. Counsel must reconcile corporate successors, affiliates, asset sales, assignments of contract obligations, and recipients who never assented. The project owner must approve the final rule before publication.

### 7.6 Survival

Accrued lawful claims, applicable ownership protections, and provisions of an **enforceable contract** that necessarily survive to serve their lawful purpose—including effective confidentiality terms, warranty limitations, liability limits, disputes, and notices—survive only to the extent enforceable. Sections 2 and 15 govern continuing public copyright permissions and earlier-release stability; this survival clause does not convert unassented contractual terms into binding duties.

## 8. No Included Support; Optional Services

This no-fee Runtime permission does not include technical support, availability commitments, security maintenance, upgrades, patches, indemnification, service levels, certification, or a promise to provide future releases. Any such service may be separately offered under a Separate Agreement.

Buying, renewing, or continuing a support, verification, enterprise, or certification service is not a precondition to the no-fee rights already granted for otherwise permitted uses. A separate service's expiration does not itself terminate independently acquired Runtime permissions. Mandatory rights that cannot lawfully be disclaimed remain unaffected.

## 9. Runtime Integrity; Technical Preconditions; Local Operation

As conditions of **copying and distributing** an Official Runtime under Section 2, preserve the exact proprietary binary and mandatory notices, identity material, and verification files specifically listed in the completed Schedule A. A recipient exercising the grant should be able to identify the applicable release and independently obtain its public release documentation. Any technical reference imposing a new licensing condition must be expressly identified in the approved Applicable Release Terms and cannot silently change Section 2 through a later URL edit or undocumented implementation detail.

Separately, documentation may describe operational compatibility, host capabilities, serialization, authentication, runtime policy, provenance, and verification behavior that **actually exists** in the identified official release. The fact that such a requirement is documented does not, without more, establish an independent enforceable contractual duty for an unassented recipient; obligations not connected to the copyright grant are subject to Section 4.2 and applicable law. No new ABI, CBOR schema, policy-signing system, mandatory managed attestation, or control plane is created by this license.

**The no-fee copyright grant is not conditioned merely on a paid Orch account, paid subscription, or separately purchased Orch-managed service.** That is not a promise that each artifact functions without the documented host, operating system, local verification, or other verified technical prerequisites. Any claimed fully offline functionality or absence of mandatory remote verification must be supported by actual engineering evidence. Optional trust, certification, and managed verification offerings remain optional for otherwise permitted ordinary use.

**[TECHNICAL/COUNSEL GATE:** Before publication, validate the public versions of each incorporated technical reference, exact artifact behavior, local/remote dependencies, and legal role of the referenced requirements. **]**

## 10. Commercial Auxiliary Modules

You may independently create, operate, license, sell, and distribute Auxiliary Modules that use authorized published or host interfaces and comply with applicable third-party rights and actual public technical requirements.

An Auxiliary Module may perform allowed computation, I/O, and observation within documented host capability and serialization boundaries. This grant does not confer proprietary source access, direct unauthorized graph mutation, signing authority, certification status, or circumvention of host-enforced policies. An independent Auxiliary Module is not a modified proprietary Runtime merely because it interoperates with Orch.

If an Auxiliary Module package includes or arranges delivery of exact Official Runtime binaries, that delivery must itself be permitted by Section 2, including the application-specific redistribution limit, or authorized by a Separate Agreement. Distribution of a plugin alone does not create permission to distribute the Runtime as a standalone product.

## 11. High-Risk and Safety-Critical Uses

The Runtime is not represented under this Agreement as validated or certified for safety-critical or fail-safe control systems. Recipients are responsible for determining suitability, compliance, and appropriate independent safeguards.

**Contractual restriction for assenting Recipients:** Where a Recipient has legally effectively agreed to this restriction, it agrees not to deploy the Runtime without a Separate Agreement as a **direct safety-critical control component** whose reasonably foreseeable failure could cause death, serious bodily injury, or major physical/environmental damage. Examples include direct control of life-support equipment, flight-safety controls, nuclear plant safety systems, and industrial safeguards against catastrophic chemical releases. Ordinary use in healthcare, transportation, manufacturing, energy, or government is not disallowed solely because of the industry. **For an unassented recipient, this text states a safety warning and intended contractual boundary, not an independently proven copyright-infringement basis.** The final enforcement model requires qualified counsel review.

A Separate Agreement does not substitute for mandatory regulatory approvals, safety engineering, or certification.

## 12. Warranty Disclaimers

**TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, THE RUNTIME ARTIFACT SET IS PROVIDED “AS IS” AND “AS AVAILABLE,” WITHOUT ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, TITLE, NON-INFRINGEMENT, ACCURACY, AVAILABILITY, SECURITY, RELIABILITY, OR ERROR-FREE OPERATION.**

**YOU ARE RESPONSIBLE FOR EVALUATING ITS FITNESS FOR YOUR PERMITTED USE, TESTING IT, MAINTAINING APPROPRIATE BACKUPS, AND IMPLEMENTING SAFEGUARDS.**

Nothing in this Section excludes a warranty or remedy that cannot lawfully be disclaimed, nor overrides an express obligation validly undertaken by Licensor in a Separate Agreement. **A recipient is not assumed to have agreed contractually to these disclaimers merely because it downloaded, received, or executed the Runtime.** Any effect independent of contractual assent must be established under applicable law; no binding limitation is presumed from notice alone.

## 13. Limitation of Liability

**TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, LICENSOR WILL NOT BE LIABLE FOR INDIRECT, INCIDENTAL, CONSEQUENTIAL, SPECIAL, EXEMPLARY, PUNITIVE, OR ENHANCED DAMAGES, OR FOR LOST PROFITS, REVENUE, DATA, GOODWILL, BUSINESS OPPORTUNITIES, OR BUSINESS INTERRUPTION, EVEN IF ADVISED OF THEIR POSSIBILITY.**

**TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW, LICENSOR'S TOTAL AGGREGATE LIABILITY FOR ALL CLAIMS ARISING OUT OF OR RELATING TO THIS AGREEMENT OR THE RUNTIME ARTIFACT SET WILL NOT EXCEED USD $100.**

These limitations do not restrict liability, defenses, or remedies to the extent applicable law makes the restriction invalid, including as to legally non-excludable personal-injury claims or intentional misconduct where applicable. They do not amend obligations expressly superseded by an effective Separate Agreement.

**[OWNER AND COUNSEL DECISION REQUIRED BEFORE PUBLICATION:]** The USD $100 cap is a provisional draft choice, not approved risk allocation. Review its amount and legal effect for assenting and nonassenting recipients separately; no binding contractual limitation may be inferred merely from binary receipt. Confirm conspicuousness, non-excludable exceptions, applicable consumer and non-U.S. laws, and effects of any separate enterprise or indemnity agreement. No baseline indemnity is proposed.

## 14. Export; Government Acquisition; Legal Compliance

You must comply with export controls, sanctions, import restrictions, and other laws applicable to Your acquisition, use, and distribution of the Runtime Artifact Set. This Agreement does not authorize prohibited transactions.

Where a U.S. Government agency acquires the Runtime as commercial computer software, applicable acquisition rules, including FAR 12.212 and DFARS 227.7202 where relevant, may bear on its rights; the actual government contract, any valid license addendum, and controlling procurement law govern. This Agreement does not purport to override mandatory government rights or apply those provisions to transactions outside their scope.

## 15. Updates, Release-Specific Terms, and Stability

Licensor may release updated software, publish new terms for future Official Releases, change distribution channels, discontinue support, or cease offering downloads, subject to law and binding commitments.

For each Official Release, the Applicable Release Terms are the version and completed Schedule A lawfully associated with that release when rights were obtained. Subsequent posting of revised terms does not alone modify a Recipient's earlier-release permissions. Obtaining a later release may require accepting the license terms applicable to that later release.

A compliant Recipient may continue authorized use of a lawfully obtained earlier Official Runtime release under its Applicable Release Terms despite later revisions or the withdrawal of a download channel, subject to Section 7 and applicable law. Licensor does not promise future download access, patches, maintenance, compatibility, or security updates.

Licensor and its controlled channels should preserve a verifiable, immutable association of (i) release identifier, (ii) exact runtime-artifact digests, (iii) approved license text/version and completed Schedule A, and (iv) any legally relevant affirmative-assent events actually collected. Distributors must furnish the notices and release information required by Section 2; **an affirmative-assent log is required only for a channel or obligation that actually relies on assent**, and should be collected and retained in compliance with applicable privacy law. This is a prepublication operational design requirement, not a claim that any mechanism or evidence is already deployed.

## 16. Separately Licensed Platform, OEM, Certification, and Premium Rights

**An Ordinary Application or SaaS does not need a paid Runtime execution license merely because it is a commercial, proprietary, production, cloud-hosted, multi-tenant, customer-facing, or revenue-generating application.**

The following require separate authorization to the extent not already permitted by Section 2 or law:

1. Operating a General-Purpose Runtime Platform offering independently provisioned runtime workloads as a separate service.
2. Representing a product, host, or service as officially operated, certified, approved, or endorsed by Orch.
3. Receiving proprietary source-code access, distributing modified official binaries, or commissioning authorized custom Runtime builds.
4. Independently marketed standalone runtime catalogs, mirror services, marketplaces, runtime-only resale, white-label runtime distributions, altered/custom runtime packages, or specialized OEM/runtime distribution **outside** Permitted Application Distribution. **An OEM's distribution of an ordinary application, appliance, or device containing an exact unmodified Runtime under Section 2.3 remains permitted without a separate OEM fee solely because of the OEM's business model.**
5. Obtaining official certification, managed attestation, managed verification, use of certification marks, or authorized official host/platform status.
6. Obtaining separately sold enterprise terms such as support SLAs, extended maintenance, source escrow, indemnification, certification support, security coordination, or special distribution services.

**Classification factors.** A service is a General-Purpose Runtime Platform only when the two functional elements in Section 1.8 are met: independent third-party runtime/execution provisioning **and** materially general-purpose workload execution beyond the provider's identifiable application domain. Supporting multiple tenants, selling subscriptions, exposing domain-specific APIs, or accepting customer-configurable workflows does **not** by itself satisfy either element. In a mixed business, separately offered general-purpose platform functionality requires the applicable authorization; the operator's independently qualifying Ordinary Application or SaaS retains the no-fee rights in Section 2. Any uncertain boundary is a licensing and counsel-review question, not authority to unilaterally expand the reserved category.

The following illustrations are **illustrative, not an expansion of Section 1.8**: a customer-service workflow SaaS using Orch internally is ordinarily an Ordinary Application or SaaS; a separately sold service offering arbitrary user-uploaded Orch programs for execution on independently provisioned runtime instances is ordinarily a General-Purpose Runtime Platform. Classification depends on the actual functionality and marketing of the specific offering.

Separate Agreements govern only the additional rights and services they expressly grant. Public explanatory documents such as `COMMERCIAL.md` or `DISTRIBUTION.md` do not expand, narrow, or override the actual license grant unless lawfully incorporated into a signed or otherwise enforceable agreement.

## 17. Governing Law; Disputes; Notices; General Terms

Subject to mandatory laws that cannot be displaced by contract, Texas law governs interpretation of this Agreement without reference to its conflicts principles. Where an enforceable venue agreement exists and mandatory law allows it, disputes arising out of or relating to this Agreement shall be brought in competent state or federal courts located in Austin, Travis County, Texas. This clause does not itself establish jurisdiction over a Recipient without a legally sufficient basis or bind an unassented Recipient to a contractual forum-selection promise, and it does not waive non-waivable consumer protections.

**Formal notices to Licensor:**  
Authorized legal-notice email: **[VERIFIED LEGAL-NOTICE EMAIL — REQUIRED BEFORE PUBLICATION]**  
Authorized postal destination: **[VERIFIED POSTAL ADDRESS — REQUIRED BEFORE PUBLICATION]**  
Optional authorized legal portal: **[VERIFY URL AND RECEIPT RULES OR REMOVE]**

A Recipient may send required legal notices to an authorized destination above. Licensor must send notices required by Section 7 to an address or electronic contact actually designated by the affected Recipient for legal notices, if supplied, or by another delivery method permitted by law that produces reasonably reliable evidence of receipt. A cure period begins upon actual or legally effective receipt, **not** merely because a notice was posted publicly or an unconfirmed message was transmitted. A notice may be electronic when its use is lawful and the required recipient agreement and delivery conditions exist. A GitHub profile or issue tracker is **not** a formal notice destination merely because it is publicly available.

If the affected Recipient supplied no reachable notice channel, Licensor may use a method of notice permitted by law or seek judicial relief; an unknown recipient, absent contact record, public posting, or unconfirmed message does not by itself establish receipt under Section 7. No mandatory Orch account or tracking/telemetry requirement is created merely to collect recipients' addresses. Any applicable alternative statutory service or notice rules control. Counsel must confirm an enforceable and operationally workable notice procedure for both contractually assenting and nonassenting recipients before publication.

If any provision is invalid or unenforceable, the remainder remains effective insofar as lawful and consistent with the Agreement's central purpose. A failure to enforce a term in one instance is not an automatic waiver of later enforcement. This Agreement does not create a partnership, agency, or employment relationship. Conflicts between this Agreement and a Separate Agreement are resolved only to the extent that Separate Agreement expressly governs the matter at issue.

---

© 2026 Jacob Perez. Orch is a trademark of Jacob Perez. All rights reserved.

> **Trademark review note (draft only):** The designation intentionally does not assert `®` pending verification of exact registration, ownership, jurisdiction, and goods/services coverage. Counsel and the project owner must select an appropriate final symbol before publication; this footer grants no certification or trademark permission.

> **DRAFT — NOT EFFECTIVE.** This OORM-1 Counsel Draft v4 incorporates the approved strategic no-fee proprietary-binary direction but still contains open owner, counsel, and release-specific decisions. No publication, execution-right grant, amendment to existing operative terms, or effective date is established by this draft.

---

# Schedule A — Official Release License and Artifact Inventory

**MANDATORY RELEASE-SPECIFIC SCHEDULE — INCOMPLETE EXAMPLE; DO NOT PUBLISH UNFILLED**

| Required field | Value |
| --- | --- |
| Official Release name and unique ID | **[RELEASE NAME / ID]** |
| Release publication date | **[DATE]** |
| Approved EULA identifier/version | **[APPROVED IDENTIFIER / VERSION]** |
| License text, Schedule A, and release-byte digest association | **[REFERENCE TO APPROVED INDEPENDENT RELEASE EVIDENCE; DO NOT INSERT SELF-REFERENTIAL FULL-DOCUMENT HASH]** |
| Official download/distribution origin(s) | **[AUTHORIZED ORIGINS / URLs]** |
| Owner approving applicability inventory | **[ROLE / NAME]** |
| Engineering owner validating files and controls | **[ROLE / NAME]** |
| License availability and delivery evidence | **[VERIFIED REFERENCE FOR EULA/SCHEDULE A PRESENTATION IN OFFICIAL AND DOWNSTREAM FLOWS]** |
| Affirmative-assent evidence where contract obligations rely on assent | **[VERIFIED CHANNEL-SPECIFIC REFERENCE OR "NOT REQUIRED FOR DIRECT COPYRIGHT GRANT"]** |
| Correction/version-history policy for released Schedule A | **[VERIFIED ERROR CORRECTION PROCEDURE / GOOD-FAITH RELIANCE REVIEW]** |

## A.1 Proprietary Runtime binaries

| Exact file name/path | SHA-256 | License identifier | Required accompanying files / controls |
| --- | --- | --- | --- |
| **[ACTUAL orch*.wasm FILE #1]** | **[SHA-256]** | **[EULA VERSION]** | **[SPECIFIC FILENAMES]** |
| **[EACH ADDITIONAL OFFICIAL RUNTIME BINARY]** | **[SHA-256]** | **[EULA VERSION]** | **[SPECIFIC FILENAMES]** |

## A.2 EULA-governed Covered Sidecars

| Exact filename/path | SHA-256 or stable identifier | License identifier | Redistribute with which runtime? |
| --- | --- | --- | --- |
| **[ACTUAL COVERED SIDECAR OR "NONE"]** | **[DIGEST/ID]** | **[EULA VERSION]** | **[RUNTIME FILES]** |

## A.3 Separately licensed files and mandatory notices

| Exact file/component | Applicable license / provenance | Accompanying notices or obligations |
| --- | --- | --- |
| **[APACHE INTEGRATION FILE / GROUP]** | **[APACHE-2.0 / SPECIFIC LICENSE]** | **[NOTICE/ATTRIBUTION]** |
| **[THIRD-PARTY COMPONENT / GROUP]** | **[SPDX LICENSE OR OTHER TERMS]** | **[NOTICE/ATTRIBUTION]** |
| **[RELEASE NOTICES AND VERIFICATION MATERIALS]** | **[OWN LICENSE IDENTIFIER]** | **[REQUIRED WITH REDISTRIBUTION?]** |

## A.4 Release-specific technical and distribution references

- Permitted documented public/host interfaces: **[EXACT FILE OR URL + VERSION]**
- Serialization, capability, policy, and verification requirements (if applicable): **[EXACT FILE OR URL + VERSION]**
- Required online services, if any, and confirmed local/offline capabilities: **[VERIFIED TECHNICAL RESULT; DO NOT INFER]**
- Authorized distribution and download method(s): **[SPECIFIC CHANNELS]**
- Mandatory notices and directions for downstream distributors: **[FILES OR PUBLIC LOCATION]**
- Evidence that official and downstream EULA/Schedule A availability was checked: **[REFERENCE]**
- Evidence of affirmative assent in channels that rely on contractual assent; otherwise explicitly mark not required for the base copyright permission: **[REFERENCE OR NOT APPLICABLE]**
- Counsel-approved division of copyright-scope conditions, assented covenants, and other independent legal restrictions for direct and downstream channels: **[REVIEWED CLASSIFICATION / EVIDENCE]**
- Feedback intake mechanism and applicable explicit permission, if any: **[VERIFIED PROCESS OR NOT APPLICABLE]**
- Versioned schedule-correction method and treatment of good-faith authorized recipients: **[APPROVED POLICY / EVIDENCE]**
- Authorized no-fee official public download channel and independent standalone-mirror restrictions: **[VERIFIED ORIGIN / DELIVERY POLICY]**
- Confirmation that permitted application, container, appliance, OEM, and ordinary SaaS scenarios were tested against the actual release: **[LEGAL/RELEASE REVIEW REFERENCE]**
- Engineering baseline/source snapshot validated: **[EXACT PINNED ARCHIVE NAME AND SHA-256]**

**Schedule A approval:** **[PROJECT OWNER SIGN-OFF] / [LEGAL COUNSEL SIGN-OFF] / [RELEASE OWNER SIGN-OFF]**

**Schedule A rule:** A release is not represented as having a completed licensing inventory until every applicable field has been resolved, the exact distributed bytes and applicable notices verified, the approved EULA text/version and Schedule A associated with the release through independent release evidence, and all owner/legal/release approvals obtained. Placeholder fields do not grant rights, prove official artifact identity, or authorize public release. Corrections after publication require owner/counsel review and must preserve lawfully granted earlier-release rights.
