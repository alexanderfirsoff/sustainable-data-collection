# Project profile template

Start with a short operating brief, then fill in the remaining sections as the project takes shape. Label assumptions and draft contracts as provisional and update them as the user confirms decisions. Link to the tools, rules, and files that implement them. [Startup guide](start-a-collection.md) · [Collecting requirements](adoption.md#collecting-requirements) · [Project review checklist](project-review.md)

## Purpose, consumers, and scope

- Identify who approves requirements, who consumes the result, where they use it, and which task or decision it supports. Name the first usable deliverable and the later uses outside its scope.
- State what the dataset collects and why. Define the authoritative inventory, expected coverage, and completion criteria. Give exact criteria for what to collect, accept, omit, defer, or remove.
- Define record IDs, relationships, the unit of review, and the meaning of accepted, pending, and rejected values.
- Identify where canonical reviewed values and manual corrections are recorded.

## Sources and evidence

- Identify which sources define inventory, signal changes, and support particular claims. Document access and what evidence is sufficient for acceptance.
- Define how [untrusted source content](principles.md#untrusted-source-content) reaches extraction. Record which permissions and tools extraction can use, where outputs are validated, and how the pipeline handles instruction-like source content.
- If needed, document browser and proxy setup, any required region, and how to verify the response.
- Describe the raw document, extracted evidence, and reviewed data layers. Identify their locators and references.
- Record which extraction tools to use, when tables need their structure, and when to inspect the original or rendered page.
- Define retained evidence and raw-source retention by source class. Give commands to search retained evidence and reopen exact support. Specify the comparison baseline, expiry rule, and handling of unavailable sources, failed extraction, or retired captures. Explain how readers distinguish reviewed claim support from a request receipt or context reference.

## Inputs prepared by other projects

For each dependency, record the producer project and its output contract, the exact files or manifest, and the location or configuration needed to read them. Identify who prepares the input and how it is refreshed.

Record whether the input is required, the accepted format and freshness, the pinned release or current pointer, and what to do if checks fail. Identify where runs record the input used and how a new operator gets the current source.

## Storage map

| Workspace part | Suggested path | Actual path and contents |
| --- | --- | --- |
| Project | `project/` | Record the VCS-managed files, including setup, tools, authored rules, and manual overrides. A workspace can use its root for these files. |
| Collection | `collection/` | Record the one backup-managed state root for reviewed data, evidence, indexes, checkpoints, and history. |
| Work | `work/` | Record the disposable paths for downloads, temporary extraction, staging, and run logs. |
| Output | `output/` | Record the local handoff path if used, what generates it, and how long the generated files stay available. |

- Record the actual paths even if they differ from the [suggested layout](principles.md#storage-boundaries). Keep Collection, Work, and generated Output outside VCS. Work cleanup applies to run-owned temporary files. VCS administration and backup are handled outside the collection project.
- Record how a new operator starts collection with only the checkout, access to the sources, and empty state and scratch.
- Record the disk budget, free-space reserve, peak staging allowance, and who cleans run-owned files and caller inputs. For storage measurements, include logical size, allocated size where available, file count, peak scratch, scope, and method.
- Record supported Collection overrides and their path resolution. For a layout migration, record compatibility paths with their callers and link the dependency inventory, agreed gate for inherited evidence gaps, and verification and retirement checks.

## Workstation resource limits

- Operating environment and limits. Start with the [shared workstation defaults](principles.md#shared-workstation-defaults). Record that choice or give the user-specified limits and conditions. Cover simultaneous runs, processes, scripts, internal workers, browser activity, and in-flight requests.
- Identify CPU- or disk-heavy stages and how runs serialize them. Give waiting tasks their own bounded pool and keep heavy response processing within the heavy-work limit.
- Document how the run checks for contention, slows or pauses, and closes resources it owns. [Shared workstation limits](principles.md#shared-workstation-limits)

## Initial collection and ongoing runs

- Give the procedure and commands for a bounded initial run and a full collection from a clean checkout. Include setup, inventory coverage, checkpoints, resumption, review, and first publication.
- Give the procedure and commands for due checks, targeted refresh, and inventory reconciliation. Record the cadence or trigger for each, or record that collection is one-time.
- Identify the current run state and how to record success, partial coverage, failures, retries, and baseline updates. Define how removals are verified.
- Identify the versioned follow-up rules and queue format. Record where tools load the operational queue, find due items, and apply expiry conditions and expected changes.
- Link to the versioned records of [item exclusions](principles.md#item-exclusions-and-rechecks). Record how runs apply them, count excluded items in coverage, and find recheck and resumption criteria.

## Output contract and verification

- Link to the approved schema and ordinary and incomplete examples. Record the local artifact and the actual consumer handoff, including the receiver, delivery location or method, format identifier and version, constraints, and acceptance criteria.
- Give the commands to generate, validate, and publish output. Describe how publication handles invalid output and preserves the last valid result.
- Record what the bounded pilot demonstrated, such as evidence retrieval, resumed collection where applicable, and output validation. For a migration, record baseline and new results for reproducibility, contract checks, and coverage separately.

## Decisions and shared reference

- Record open decisions, what each one affects, and when it needs an answer. Record what each pilot clarified and who confirmed each material decision and when.
- Record the reference location, last reviewed revision, and adopted sections or techniques.
- Record approved local differences and deferred proposals with their rationale. Use the future plan for any scheduled follow-up.
