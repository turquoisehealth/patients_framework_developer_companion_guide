# AGENTS.md

Open data and documentation for Turquoise's PATIENTS Framework. The main dataset is the Standard Service Package (SSP) library. Read `llms.txt` first: it defines the terms and links every file.

## Finding data

- Billed code to SSP: `open_payment_system/generated/code_index.json`.
- List or filter SSPs: `open_payment_system/generated/ssp_index.json`.
- One SSP in full: `open_payment_system/generated/ssp/<SSP_ID>.json`. All of them, one per line: `ssp.jsonl` in the same `generated/` directory.
- FHIR R4 CodeSystem, ValueSet and ConceptMap: `open_payment_system/generated/fhir/`.
- Field meanings: `open_payment_system/generated/data_dictionary.md`. JSON Schemas: `open_payment_system/schemas/`.
- Worked examples with expected answers: `docs/recipes.md`.

## Using it correctly

- Prefer the JSON over the CSVs in `open_payment_system/ssps/`. The JSON is typed and joins all three CSVs.
- Load the indexes first. `ssp.jsonl` and the FHIR CodeSystem are large.
- `null` means not available, not zero.
- `average_gross_charges` are list prices, not negotiated rates or what a patient pays.
- SSP IDs can be added, removed or reassigned between releases. Store the `version` field with any ID you save.
- The FHIR canonical URLs are identifiers. They do not resolve yet.
- `universal_clinical_coverage/` uses an older SSP ID scheme. Do not join it to the SSP library by ID.

## Changing this repo

Files here are published automatically and each release overwrites them, so edits and merged pull requests are lost.
