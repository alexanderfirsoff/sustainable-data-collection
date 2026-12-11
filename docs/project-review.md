# Review a collection project

Check whether another person or agent can understand, run, and update the collection. Apply this checklist during setup, after a pilot, and when the scope, source, output, or layout changes. Start with the project profile, maintained entry points, and a representative run or fixture. A documented plan establishes intent. Measurements and command results establish behavior. Use the [decision hierarchy](charter.md#decision-hierarchy) when the usual practice does not fit.

## Required definitions and boundaries

| Check | What to establish |
| --- | --- |
| Purpose and boundaries | Who uses the result, where and for what, what is out of scope, and what counts as a usable first delivery or a completed run. |
| Inventory and selection | The authority for inventory, the unit of review, stable record IDs, and rules for collecting, accepting, omitting, deferring, or removing values. |
| Inputs and evidence | How to obtain current inputs, recognize failures or stale input, bind accepted values to evidence, and locate retained support. Define what survives processing and how records and evidence are searched. |
| Source instruction protection | How the workflow treats web and other source content as untrusted data, limits what the extraction step can do, and prevents source text from authorizing tool calls, disclosures, or writes. [Untrusted source content](principles.md#untrusted-source-content) |
| Workspace parts | Map Project, Collection, and Work to their VCS-managed, backup-managed, and disposable paths. Document Output if used and check that the consumer handoff survives routine Work cleanup. A clean checkout with access to the sources must be enough to start fresh. Ordinary operation must work with empty Work. [Storage boundaries](principles.md#storage-boundaries) |
| Disk and cleanup | The project's disk budget, peak staging and free-space needs, ownership of disposable and caller-supplied files, and what gets cleared after a run or a crash. State the scope and method for any reported size comparison. |
| Shared workstation | Limits for processes, workers and scripts, browser instances, windows and tabs, and in-flight requests. Heavy CPU or disk jobs run one at a time, with bounds on internal workers. Waiting work may overlap within its own cap. Check that the profile records the [shared workstation defaults](principles.md#shared-workstation-defaults) or the user-specified limits and operating conditions. |
| Initial collection and refresh | How to collect from scratch, tell when a full assessment is complete, and resume unfinished work when needed. Define the refresh trigger or the one-time lifecycle. For ongoing work, specify how a failed check affects the baseline and how removals are confirmed. |
| Output contract | A versioned format, agreed handoff, normal validation before publication, and explicit treatment of pending or missing values. |

## Migration and retirement checks

Before staging, state whether the task changes only paths or also changes retention or evidence requirements. Agree the evidence gate for inherited values with gaps. [Migration procedure](migrate-existing-collection.md) Before deleting superseded storage, account for the affected material and check its dependencies, including unindexed files, embedded locators, pending cases, and history. Verify exact claim support separately from successful request lookup. Prove that ordinary commands run with the old paths unavailable. Document compatibility paths and their callers. Report data and export equivalence, contract validity, and coverage separately. [Retiring superseded storage](principles.md#retiring-superseded-storage)

## Highly recommended practices

- Inspect actual consumer usage and run a small end-to-end pilot with an accepted item, a deferred item, and a source or output failure. Exercise the affected normal entry points.
- Measure logical and allocated size where available, file count, peak scratch, and CPU or disk contention before scaling. Verify that a burst of completed requests stays within the processing limit.
- Test intake with a benign source fixture that includes an instruction-like passage. Check that its text cannot cause actions and that valid fields can still be reviewed.
- Demonstrate request lookup after originals are unavailable. Include a usable artifact, a receipt-only outcome, and a failed request and retry where those paths exist. Verify the scope of the evidence and that failure preserves the prior successful state.
- Test the maintained file set from a clean checkout with documented inputs. Check byte-pinned files under the checkout's line-ending configuration when applicable.
- Test a configurable Collection from another parent and verify the normal entry points and documented overrides. For substantial migrations, pin the dependencies of independent verification checks so a local change only reruns the affected checks. Verify the final selected candidate with the maintained launcher, helpers, and rules.

## Optional implementation choices

- Sorted text files can serve a small collection. SQLite and indexed packs can help when volume, queries, or resumable work justify them.
- Retain exact originals when a documented review or re-extraction need calls for them. Parsed evidence can suffice where it supports the claims.
- Choose refresh automation, browser tooling, proxies, OCR, transaction coordination, and history depth for the workload. Document each material choice in the profile.

## Report findings

Cover the required aspects and say which are defined, demonstrated, open, or inapplicable. Identify new decisions and implemented practices, using a local example only where it supports the review. For each proposed shared practice, explain whether it should be required, highly recommended, or a local option and why. Highlight issues that need the owner's attention, including the practical impact and the smallest decision or change that resolves them. [Contributing and reviewing feedback](adoption.md#contributing-and-reviewing-feedback)
