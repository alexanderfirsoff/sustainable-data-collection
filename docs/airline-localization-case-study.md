# Airline Catalog migration case study

Airline Catalog moved to physical `project/`, `collection/`, `work/`, and `output/` directories. The generated delivery lives at `output/airlines.json`. A root `airlines.json` serves the existing Aviability consumer. The compatibility path has a named caller and should be checked alongside the normal exporter. [Workspace parts](../../../aviability/airline-catalog/project/docs/project-profile.md#workspace-parts)

## Decisions and evidence

| Area | What the migration demonstrated |
| --- | --- |
| Retention | The owner chose to retain the latest successful parsed evidence under the airline policy. The migration resolved all 167 catalog file locators and reparsed 724 current IATA captures. It compared exact rows, response status, size, and source digest with the retained observations. Parsed FAA evidence remained searchable by page and line. This exercise covered these sources and the checked readers. |
| Cutover | The old stores were staged outside live paths. With those paths unavailable, the normal export matched byte for byte, the protected specification checks passed, and 79 regression tests passed. The strict schedule gate reproduced 402 unresolved references. The shared-code gate still required review. |
| Measurements | The retirement removed 15,162 obsolete files totaling 5.35 GB logical and 3.49 GB in stored file-content bytes. The Windows compressed-file-size API measured stored bytes and excludes directory metadata and allocation slack. The resulting Collection held about 90 MB of file contents. The retired set and final Collection cover different scopes, so these figures describe gross removal and final size. |

[Migration session and evidence](../../../aviability/airline-catalog/collection/history/workspace-migration/project/docs/sustainable-data-collection-session.md#physical-layout-and-latest-parsed-evidence) · [Machine-readable migration receipt](../../../aviability/airline-catalog/collection/history/workspace-migration/collection/current/migration-layout/latest-parsed.json)

## What carries forward

Require a dependency check and normal entry-point verification before retiring superseded files. Report output equivalence, contract validation, and coverage as distinct results. A latest-parsed policy can fit a collection when retained evidence and ordinary readers support it. Projects choose their retention policy, compatibility paths, and extraction method according to their claims and consumers. [Retiring superseded storage](principles.md#retiring-superseded-storage) · [Capture, extraction, and retention](principles.md#capture-extraction-and-retention)
