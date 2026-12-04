---
Version: 1
Created: 2026-12-04T20:49:23+00:00
Updated: 2026-12-04T20:49:23+00:00
Author: BionicCode
---
<!-- doc-metadata-presentation:start -->
<details>
<summary>Change History</summary>


</details>

---

<br>
<br>
<!-- doc-metadata-presentation:end -->

# Managed Package Platform charter and supersession baseline

[MP00](../../project-backlog/backlog.md#mp00) establishes the charter for the Managed Package Platform
in `BionicCode/workflows`. The project will give authorized operators a common way to create, register,
install, maintain, and run reusable packages across repositories.

## Purpose and completion

The platform will provide versioned package contracts, a registry and catalog, a registrar, an early
package factory, and common dependency resolution and lifecycle tooling. Installation should produce
one coherent proposal per destination. Runtime services should compose their changes in one working
tree and produce one validated maintenance proposal. Managed File Sync and Document Revisions will
use the same ownership interpreter.

The program succeeds when operators can create and register either package class, install compatible
packages with a thin runtime caller where needed, maintain and recover those installations, and operate
without the legacy orchestrator or specialized installers. Migration, compatibility, security, rollback,
hosted operation, and convergence each need accepted evidence. Release follows MP36 finalization and
separate release authorization. [Program outcomes and boundaries](../../project-backlog/backlog.md#2-program-outcomes-and-completion-definition)

## Authority boundaries

| Owner | Authority |
| --- | --- |
| `BionicCode/workflows` | Shared platform implementation, runtime and installation contracts, and preferred canonical package sources under `deployment/packages/`. |
| Approved package publishers | Canonical package content at approved repository paths and immutable revisions. External source ownership and migration remain subject to the roadmap decisions. |
| Destination repository owners | Local configuration, caller permissions, mutable project and installation state, and target-owned content. `BionicCode/template-visual-studio-repository` is the first planned consumer migration. MP32 follows with inventoried adopters, including `BionicCode/nextcloud-url-uploader`. |
| Maintainer | Approves scope, grants write authority through current task authorization, and accepts independently reviewed results. |

The [repository router](../../AGENTS.md) governs repository instructions. The project backlog defines the
pass contracts, and the evidence ledger records the lifecycle and accepted evidence. An Engineering
Evidence Archive, if later integrated, stores downstream artifacts.
[Authority and migration boundaries](../../project-backlog/backlog.md#authority-and-migration-boundaries)

## Approved architectural premises

These are approved requirements for future behavior. The full premises and their owning decisions are
in [D01–D11](../../project-backlog/backlog.md#4-decisions-and-supporting-specifications).

| Decision | Charter commitment |
| --- | --- |
| D01 · Canonical sources | Prefer central package sources and support explicitly approved external sources. Identify each source by repository, path, and immutable revision. Preserve package identity and provenance through relocation. Registration inspects metadata without executing package code. |
| D02 · Package classes | Asset packages supply a descriptor, manifest contribution, payload, and documentation. Runtime-service packages supply compatible `execute` and `validate` entry points and may also ship assets. Trusted capabilities are dependencies of services. |
| D03 · Package factory | Provide an early factory for central and approved external sources. Confirm creation, protect existing content, and propose the class-appropriate package for review. Registration, installation, and activation are separate operations. |
| D04 · Runtime and publication | Use Python and PowerShell service interfaces, a generic composition workflow, and thin caller workflows. Run services in order on one cumulative tree with attributable changes. Validate the frozen candidate, ownership, journal, and freshness before creating or safely reconciling one maintenance PR. Preserve user-modified proposals and keep merge under human control. |
| D05 · Shared ownership | Extract existing Sync behavior before extending it. Use one interpreter for whole-file and marker ownership, including protected regions and permitted writers. Keep service-specific validation with each service. |
| D06 · Lifecycle and receipts | Restore missing `enforce` and `ensure_exists` targets under their respective ownership rules. Use durable provisioning receipts for true `seed_once` so deliberate absence survives. Leave `disabled` entries unmanaged. Preserve legacy restoration via `ensure_exists` unless explicitly reclassified. Keep installs additive by default and require proven ownership, complete membership evidence, and approval before removing assets. |
| D07 · Document Revisions | Approve the protected revision-region contract and validate migration tooling before live conversion. Preserve unrelated YAML, lineage, timestamps, and history. Require Sync and Document Revisions to converge on an unchanged rerun. |
| D08 · Package migration | Inventory source-location dependencies in MP01 and approve the authority and rollback decisions in MP02 before moving Backlog Workflow or Code Style. Preserve backlog state and its separate skill boundary, existing Code Style behavior, and the Agent Instructions source/install and local companion boundaries. |
| D09 · Trust and recovery | Separate installation and runtime privileges. Verify immutable sources and source-read and destination-write permissions independently. Check path boundaries, concurrency, and recovery before publication. |
| D10 · Compatibility and retirement | Map public references and preserve working caller entry points during migration. Gate consumer changes and removal of legacy components on accepted replacements, certification, and rollback review. Deliver affected documentation with each change. |
| D11 · Evidence | Track current behavior, future commitments, historical records, and unresolved design outputs separately. Tie each validation claim to the revision and environment that support it. |

The reviewed legacy Sync code plans to restore a missing `seed_once` target and verifies its presence.
Receipt-backed `seed_once`, which preserves deliberate absence, is the approved future behavior under
D06. Descriptor details, CLI and format choices, protected-region delimiters, credential names, external
source revisions, and release versions belong to the designated later passes.
[Legacy lifecycle policy](../../.github/scripts/sync-files-from-manifest/documentation/types/lifecycle-policy.md) ·
[Legacy Sync implementation](../../.github/scripts/sync-files-from-manifest/sync_files.py) ·
[Deferred decisions](../../project-backlog/backlog.md#deferred-decisions)

## Supersession and retained recovery evidence

The admitted MP roadmap supersedes the W/T recovery roadmap as the plan for future package and
automation work in `BionicCode/workflows`. Existing workflows and callers remain under their current
contracts until their separately governed migration and removal gates are satisfied. MP01 inventories the
legacy implementation and evidence. MP35 owns accepted cutover and retirement after replacement
certification and rollback review. The W/T pass IDs, statuses, old leases, exceptions, and acceptance
evidence stay with the historical recovery record.

The recovery roadmap carries a historical review snapshot dated 2026-07-11 and retains the W/T ledger.
The following Git blobs pin the preserved records at the MP00 activation tree.

| Retained source | Git blob at activation |
| --- | --- |
| [Recovery roadmap and its ledger](../../.backup/repository-maintenance-orchestrator-recovery-backlog.md#9-evidence-ledger) | `1bb0ec4d34b4a50a40a976c185dc1001296f06d8` |
| [Recovery review protocol](../../.backup/repository-review-protocol.md) | `6d84bde026bedbb922f6c72821211fe6ec013e9c` |
| [Recovery ledger guidance](../../.backup/evidence-ledger-documentation.md) | `a9643f815d5333a11e0609bb2dcb92b838ce53f7` |
| [Recovery workflow guidance](../../.backup/backlog-workflow-documentation.md) | `1ebace778a61a5013d37db3ae273dbcbad68b62e` |

The [recovered W1 source register](../../.backup/claude-code-handoff/sources/README.md) and
[reconciliation notes](../../.backup/claude-code-handoff/context/10-recovered-w1-evidence-reconciliation.md)
retain the provenance and limits of the transferred reports. The source register distinguishes export
identity from verified authorship. Those qualifications carry forward with the archive.

## Verified governance and reference baseline

Workspace installation is recorded at `4d93a782ca93c894e97cc4afa822d650c5dbf467` and roadmap admission at
`4ad95406782e7f4ae385f98ff1886e05d4e239a7`. The reviewed backlog revision is
`bad5fe019292da09bb2f0cbfa5ea89d9268f8b85`. Its direct child,
`2cded47792c20e260d9b55688696bdd8797c83ca`, is the activation and execution baseline. The activation
diff changes only MP00's ledger status. Installation and admission satisfy the initial prerequisite.

| Installed file | Owning role |
| --- | --- |
| [Backlog workflow](../../project-backlog/backlog-workflow.md) | Publisher-managed orchestration and handoff rules. |
| [Review protocol](../../project-backlog/review-protocol.md) | Publisher-managed evidence, integrity, authorization, and acceptance gates. |
| [Evidence ledger protocol](../../project-backlog/evidence-ledger-protocol.md) | Publisher-managed lifecycle transitions and SHA semantics. |
| [Project backlog](../../project-backlog/backlog.md) | Project-owned pass identity, order, dependencies, and acceptance contracts. |
| [Evidence ledger](../../project-backlog/evidence-ledger.md) | Project-owned mutable state and accepted evidence for the single default lane. |

Git tree and status checks and a PowerShell table comparison confirmed the five files and 37 matching
pass IDs in order, MP00–MP36, across the backlog index, specifications, and ledger. MP00 has no
predecessor pass. At the activation snapshot MP00 is the sole pending row, the later rows are locked,
and all evidence cells are empty. Use the live ledger for current lifecycle state.

The [Claude bridge](../../CLAUDE.md) and [Copilot router](../../.github/copilot-instructions.md) route to
`AGENTS.md`. The [Workflows guardrails](../../.agent/instructions/custom/GUARDRAILS.md#historical-archives)
and current backlog classify the recovery sources as historical. The tracked reference scan found legacy
names in that policy, publisher migration notes, and test fixtures and assertions. Their context confirms
historical or validation use. No competing active authority appeared in the inspected routes.

At the activation SHA, `git ls-tree` and `git diff` confirmed archive identity and preservation against
the reviewed target. All 18 cross-file links in the canonical workspace resolved in the original
checkout. The reference checks were static on Windows with Git and PowerShell. Hosted behavior, runtime
compatibility, migration, convergence, and the authentication of transferred archival reports require
their own evidence. Independent MP00 result review and maintainer acceptance precede closure and
commit-preserving integration. MP01 eligibility requires verified reachability of the accepted commits,
full ledger finalization, and completion of any required inter-pass maintenance.
