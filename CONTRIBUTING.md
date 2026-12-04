# Contributing to DPBO

Thank you for contributing to the Data Plant Biology Ontology (DPBO). This guide covers everything you need to add or modify terms, assign IDs, write definitions, and work with the CI pipelines.

---

## Table of contents

1. [Getting started](#getting-started)
2. [OBO format basics](#obo-format-basics)
3. [Adding a new term](#adding-a-new-term)
4. [Assigning a term ID](#assigning-a-term-id)
5. [Required term fields](#required-term-fields)
6. [Definition sources](#definition-sources)
7. [Deprecating a term](#deprecating-a-term)
8. [Branching and workflow](#branching-and-workflow)
9. [CI workflows](#ci-workflows)
10. [Running validation locally](#running-validation-locally)
11. [Opening an issue](#opening-an-issue)

---

## Getting started

Clone the repository and create a feature branch before making any changes (see [Branching and workflow](#branching-and-workflow)):

```bash
git clone https://github.com/usadellab/DPBO.git
cd DPBO
git checkout -b add-my-new-term
```

The canonical source file is `dpbo.obo` in the repository root. `DPBO.owl` is generated automatically by CI — do not edit it by hand.

---

## OBO format basics

DPBO uses the [OBO flat file format](https://owlcollab.github.io/oboformat/doc/GO.format.obo-1_4.html). Each term is a `[Term]` stanza:

```obo
[Term]
id: DPBO:0001234
name: my new concept
def: "A short, precise definition." [SOURCE]
is_a: DPBO:0000001 ! root concept
```

Stanzas are separated by blank lines. The file header defines global metadata such as the ontology IRI, namespace, and `idspace:` declarations.

---

## Adding a new term

1. Open `dpbo.obo` in a text editor.
2. Locate the appropriate section — terms are grouped by concept area — or append the new stanza after the last existing `[Term]` block.
3. Fill in all required fields (see [Required term fields](#required-term-fields)).
4. Run local validation before committing (see [Running validation locally](#running-validation-locally)).
5. Commit your changes and open a pull request against `main`.

---

## Assigning a term ID

DPBO term IDs follow the pattern `DPBO:NNNNNNN` — the namespace `DPBO` followed by **exactly 7 digits**.

| ✅ Valid       | ❌ Invalid                 |
| -------------- | -------------------------- |
| `DPBO:0001234` | `DPBO:1234` — too short    |
| `DPBO:0000001` | `DPBO:00012345` — too long |

To find the next available ID, list the highest existing IDs:

```bash
grep "^id: DPBO:" dpbo.obo | sort | tail -5
```

Increment the highest number by one. If you plan to add several terms at once, reserve a contiguous block.

**ID ranges** are assigned per contributor to prevent collisions. Current assignments are recorded in `dpbo-idranges.owl`. If you are a new contributor, open an issue to request a range before you start adding terms.

---

## Required term fields

Every `[Term]` stanza must contain the following fields:

| Field   | Example                                                    | Notes                                                                                              |
| ------- | ---------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `id:`   | `id: DPBO:0001234`                                         | 7-digit numeric ID; must be unique across the file                                                 |
| `name:` | `name: sample volume`                                      | Short, lowercase label                                                                             |
| `def:`  | `def: "The volume of a collected sample." [PMID:12345678]` | Quoted definition followed by a source in brackets — see [Definition sources](#definition-sources) |
| `is_a:` | `is_a: DPBO:0000001 ! root`                                | At least one parent class                                                                          |

The following fields are optional but strongly recommended:

| Field      | Example                                         | Notes                                                                |
| ---------- | ----------------------------------------------- | -------------------------------------------------------------------- |
| `synonym:` | `synonym: "sample amount" EXACT []`             | Alternative label; specify scope: EXACT, NARROW, BROAD, or RELATED   |
| `xref:`    | `xref: EFO:0004205`                             | Cross-reference to an equivalent or related term in another ontology |
| `comment:` | `comment: Added in v2.1 for MIAPPE compliance.` | Free-text note visible in ontology browsers                          |

---

## Definition sources

The source bracket in `def: "..." [SOURCE]` records where a definition came from. It must never be left empty (`[]`).

| Situation                              | Format                               | Example                                        |
| -------------------------------------- | ------------------------------------ | ---------------------------------------------- |
| Taken from a published paper           | PubMed ID                            | `[PMID:12345678]`                              |
| Taken from another ontology            | CURIE of the source term             | `[EFO:0004205]`                                |
| Taken from a web page or specification | Full URL                             | `[https://www.w3.org/TR/owl2-overview/]`       |
| Written by a DPBO curator              | Author ORCID                         | `[ORCID:0000-0001-9951-6765]`                  |
| Written collectively by the team       | GitHub permalink to the PR or commit | `[https://github.com/usadellab/DPBO/pull/NNN]` |

**Do not leave the brackets empty.** The CI validation workflow flags empty `[]` sources on native DPBO terms.

---

## Deprecating a term

Never delete an existing term — data that references its ID would break. Instead, mark it obsolete:

```obo
[Term]
id: DPBO:0000123
name: obsolete old concept name
is_obsolete: true
replaced_by: DPBO:0000456
comment: Deprecated in favour of DPBO:0000456, which has a broader scope.
```

Follow these rules when deprecating:

- Keep the original `id:` and `name:` unchanged.
- Add `is_obsolete: true`.
- Add `replaced_by:` pointing to the preferred replacement. If there is no single replacement, use `consider:` instead.
- Remove `is_a:` and other class axioms.
- Never reuse a deprecated term's numeric ID.

---

## Branching and workflow

Always work on a **feature branch**, not directly on `main`:

```bash
git checkout -b fix/my-correction        # for a bug fix or small edit
git checkout -b add/new-metabolite-terms # for a group of new terms
```

When your changes are ready, open a pull request against `main`. Both CI workflows run automatically on the pull request.

---

## CI workflows

### `generate_OWL.yml` — OWL generation

Triggered on every push to any branch when `dpbo.obo` changes. It converts `dpbo.obo` to `DPBO.owl` using [ROBOT](http://robot.obolibrary.org/) and commits the result back to the same branch. As a result:

- You never need to generate or commit `DPBO.owl` manually.
- After the workflow commits the OWL file, your local branch will be one commit behind remote. Always run `git pull --rebase` before your next push.

### `auto_create_purls.yml` — PURL registration

Runs every Saturday at 00:01 UTC and can also be triggered manually. It checks all DPBO term IDs against `purl.archive.org` and registers any that are missing, using the helper scripts `verify_purls.py` and `create_purls.py`. This requires the `PURL_USERNAME` and `PURL_PASSWORD` repository secrets to be set.

### `validate_obo.yml` — OBO validation _(planned)_

Not yet in the repository. When added, it will run on every push and pull request that touches `dpbo.obo` and will check for:

- **Duplicate IDs** — hard failure if any `DPBO:NNNNNNN` appears more than once.
- **Malformed IDs** — hard failure if any ID does not match `DPBO:[0-9]{7}`.
- **Obsolete terms without `replaced_by:`** — warning until all existing cases are resolved.
- **OBO syntax errors** — reported via ROBOT's `validate-profile`.

---

## Running validation locally

### Check for duplicate or malformed IDs

```bash
# Duplicate IDs
grep "^id: DPBO:" dpbo.obo | sort | uniq -d

# Malformed IDs (must be exactly 7 digits)
grep "^id: DPBO:" dpbo.obo | grep -vE "^id: DPBO:[0-9]{7}$"
```

### Validate OBO syntax with ROBOT

Download ROBOT once into the repo root (it is listed in `.gitignore` and will not be committed):

```bash
curl -L https://github.com/ontodev/robot/releases/latest/download/robot.jar -o robot.jar
```

Run the syntax check:

```bash
java -jar robot.jar validate-profile --profile Full --input dpbo.obo --output validate-report.tsv
cat validate-report.tsv
```

### Generate OWL locally

```bash
java -jar robot.jar convert --input dpbo.obo --output DPBO.owl
```

---

## Opening an issue

Before submitting a request, please check whether the term already exists — either as a primary term or a synonym — by searching [TIB TS](https://terminology.tib.eu/ts/ontologies/dpbo?lang=en). This avoids duplicates and speeds up review.

Choose the template that best fits your request:

| Template                  | When to use                                                                                                                              |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Add new term**          | Propose a new native DPBO term. Include a name, definition, parent class, and at least one literature reference.                         |
| **Import term**           | Request that a term from an existing registered ontology be imported into DPBO instead of creating a new one.                            |
| **Import ontology**       | Request the import of a whole external ontology into SwateDB — use this when you need more than 60 % of its terms to annotate your data. |
| **Add synonym**           | Suggest a new synonym for an existing term, or flag a missing or incorrect one.                                                          |
| **Fix/add xref**          | Propose a new cross-reference (`xref:`) or report an incorrect one.                                                                      |
| **Custom issue template** | For anything else: broken workflows, ID conflicts, definition errors, or general questions.                                              |
| **Blank issue**           | Freeform — use when no template fits.                                                                                                    |

For questions about ID ranges or ontology architecture, tag `@usadellab` in your issue.
