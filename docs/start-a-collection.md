# Start a collection project

Start with a short operating brief in the [project profile](project-profile-template.md) and link it from the project's README. Use it to agree what the project is for, where the data will be used, and what a useful first delivery looks like. Start from the user's brief and any existing consumer, sample files, or previous process. Ask only for material answers that those sources leave open.

## Write the operating brief

| Define | Questions for the project owner |
| --- | --- |
| Goal and intended use | What problem should this collection solve? Who uses it, for which task or decision, and where in a page, application, report, or pipeline does it appear? Is there an existing source or workflow to replace? |
| First deliverable | What should the first usable delivery enable? What later uses are outside this phase? What result would tell the owner that the first delivery is ready? |
| Inventory and selection | What defines the universe of items? What is the unit of review? Give one example each of an item to include, omit, or leave pending. What evidence supports an accepted value? |
| Input and authority | Which inputs define scope, which sources supply evidence, and which existing data can be used as leads? Who supplies the required inputs and how does a run identify the version it used? |
| Untrusted source content | What external text will agents see, what actions can those agents take, and how will the pipeline keep source instructions from directing them? [Untrusted source content](principles.md#untrusted-source-content) |
| Output specification | Where and how does the consumer receive the data? Sketch the artifact, format version, required fields, IDs, units, and handling of missing or pending values. Include one ordinary example and one incomplete example. Identify who accepts the output and how to verify that the intended consumer can use it. |
| Collection lifecycle | Is the job a one-time collection, a rebuild on demand, or an ongoing collection? What distinguishes an initial full run from an update? What should trigger a recheck, and who owns it? |
| Storage and resource budget | Where do Project, Collection, and Work live, and where will generated Output be available? What disk budget is available? Which stages are CPU- or disk-heavy? Record the shared defaults in the profile and ask about local operating conditions only where they change the limits. [Shared workstation defaults](principles.md#shared-workstation-defaults) |

Mark material choices as confirmed, provisional, or open. For an open choice, state who can resolve it, the phase it affects, and what would help answer it. A concrete consumer example often settles several questions together. For example, showing the form in which a name appears can establish whether the data needs a display label, grammatical attributes, or both. Let the use determine which fields are worth collecting.

## Decide what each phase needs

1. **Before the pilot**, agree the intended use, the pilot's scope and boundaries, a plausible input, an illustrative output, and what the sample should prove. Set the profile's workstation limits before running the sample. Use a bounded sample to test inclusion rules, missing or pending values, and a failure case. Record what remains provisional.
2. **Before collecting at scale**, use the pilot to settle the scope, evidence and retention criteria, coverage target, and the main output shape. Record full-run instructions, resource limits, how to resume, and how to distinguish an incomplete run from a completed assessment. Use the [review checklist](project-review.md) to check the profile against actual behavior.
3. **Before handing off the output**, agree the versioned contract, exact delivery location, validation and release criteria, and receiving owner. If the dataset feeds software, exercise a representative import or use in the intended consumer, including one incomplete case. Record the status of local generation and downstream acceptance separately.
4. **Before starting routine refresh**, define how changes are detected, how stale or missing input is handled, who reviews and republishes, and what advances the successful baseline. A manual trigger can meet the refresh requirement. Record a one-time lifecycle when ongoing refresh is outside scope.

Keep the brief short. Expand the linked profile, output contract, and run instructions as the pilot resolves material questions. Use [Airport Places](city-localization-case-study.md#startup-decisions-and-remaining-definitions) as a worked example.
