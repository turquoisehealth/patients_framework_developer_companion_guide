# SSP recipes

Worked examples for common questions about the Standard Service Package (SSP) data. Each recipe has
Python code and the expected answer for the current release. Every recipe is tested against
`open_payment_system/generated/`.

The code calls `load(path)`, with paths relative to `open_payment_system/generated/`. Define it once,
either against the published files or a local checkout:

```python
import json
import urllib.request

BASE = "https://raw.githubusercontent.com/turquoisehealth/patients_framework_developer_companion_guide/main/open_payment_system/generated/"


def load(path):
    with urllib.request.urlopen(BASE + path) as f:
        text = f.read().decode()
    if path.endswith(".jsonl"):
        return [json.loads(line) for line in text.splitlines()]
    return json.loads(text)
```

## Which SSP does a billed code roll into?

Look the code up in `code_index.json`. `sub_variant_ids` says which complexity tier it places the
claim in.

```python
codes = load("code_index.json")["codes"]
answer = codes["99214"]
```

```json
{"code_type": "CPT", "ssp_id": "AE02Z", "sub_variant_ids": ["AE022"]}
```

## What is in one SSP?

Each SSP has one file in `ssp/` with its description, sub-variants, anchor codes and bundled contents.

```python
ssp = load("ssp/AE02Z.json")
answer = {
    "title": ssp["title"],
    "type": ssp["type"]["code"],
    "sub_variants": {sv["id"]: sv["name"] for sv in ssp["sub_variants"]},
}
```

```json
{
  "title": "Outpatient clinic visit",
  "type": "item_service",
  "sub_variants": {
    "AE021": "Low complexity (new or established)",
    "AE022": "Moderate complexity (new or established)",
    "AE023": "High complexity (new or established)"
  }
}
```

## Which SSPs exist for a disease area and type?

`ssp_index.json` is a small summary of every SSP; filter it instead of loading every record.

```python
index = load("ssp_index.json")["ssps"]
answer = [s["id"] for s in index if s["disease_area"] == "Neurology" and s["type"] == "encounter"]
```

```json
["NP03Z", "NP04Z"]
```

## Which SSPs does a claim roll into?

Find the SSPs whose anchor codes are on the claim. A matched encounter also absorbs any claim line in
its bundled contents, even when that line is an anchor of its own item & service SSP (pathology
`88304` below is an anchor of `L003Z` and a content line of appendectomy `GP01Z`).

```python
codes = load("code_index.json")["codes"]
claim = ["0370", "44970", "J1100", "88304", "99214"]

matched = {codes[c]["ssp_id"] for c in claim if c in codes}
records = {ssp_id: load(f"ssp/{ssp_id}.json") for ssp_id in sorted(matched)}

packages, assigned = {}, set()
for ssp_id, ssp in records.items():
    if ssp["type"]["code"] == "encounter":
        bundled = {line["code"] for line in ssp["contents"]}
        packages[ssp_id] = [c for c in claim if c in bundled]
        assigned.update(packages[ssp_id])
for ssp_id, ssp in records.items():
    if ssp["type"]["code"] != "encounter":
        own = [c for c in claim if c not in assigned and codes.get(c, {}).get("ssp_id") == ssp_id]
        if own:
            packages[ssp_id] = own
            assigned.update(own)

answer = {"packages": packages, "unassigned": [c for c in claim if c not in assigned]}
```

```json
{
  "packages": {"GP01Z": ["0370", "44970", "J1100", "88304"], "AE02Z": ["99214"]},
  "unassigned": []
}
```

## What is usually billed with an SSP?

`association_rate` is the share of historical anchor claims that included the line. This lists the
professional lines on at least half of appendectomies.

```python
ssp = load("ssp/GP01Z.json")
answer = sorted(
    line["code"]
    for line in ssp["contents"]
    if line["fee_type"] == "professional" and (line["association_rate"] or 0) >= 0.5
)
```

```json
["00840"]
```

## Which SSPs are the most shoppable?

`ssp.jsonl` has every full record, one per line. Many SSPs share the top score, so this lists all of them.

```python
ssps = load("ssp.jsonl")
top = max(s["shoppability"] for s in ssps)
answer = sorted(s["id"] for s in ssps if s["shoppability"] == top)
```

```json
["BE010", "BT03Z", "CP10Z", "KP010", "KP350", "OE010", "QE01Z", "QP090", "R0050", "R0090", "VE010", "WT010"]
```

## Which SSPs are inpatient, and what MS-DRG do they map to?

Outpatient SSPs carry an `apc`; inpatient SSPs carry an `ms_drg` instead.

```python
ssps = load("ssp.jsonl")
answer = [{"id": s["id"], "ms_drg": s["ms_drg"]} for s in ssps if s["place_of_service"] == "inpatient"]
```

```json
[{"id": "OP54Z", "ms_drg": "788"}]
```

## What is the average gross charge for an SSP?

`average_gross_charges` splits the billed charge by component. A component is `null` when it was not
exported. These are list prices, not negotiated rates or what a patient pays.

```python
charges = load("ssp/AE02Z.json")["average_gross_charges"]
answer = {name: amount for name, amount in charges.items() if amount is not None}
```

```json
{"facility": 253.85, "professional": 125.58}
```
