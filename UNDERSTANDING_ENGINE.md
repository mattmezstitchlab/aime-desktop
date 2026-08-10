# AIME Understanding Engine — P0 implementation report

## What existed before

AIME already persisted originals, versions, hashes, jobs, OCR/parsing output, extracted content, classifications, basic embedded entities, simple relations, Magic Folders, tasks, budget items and feedback. Its analysis however went directly from extraction to effects in several cases.

## What P0 adds

The existing `AIMEObject` stays the source node. It now receives:

- `observations[]`: source facts with value, normalized value, evidence, extraction method, optional OCR location, confidence, source object/version and timestamp.
- `candidates[]`: explicit interpretations with a state (`PROPOSED`, `CONFIRMED`, `REJECTED`, `SUPERSEDED`), rationale and observation references.
- `entityIds[]`, `relationIds[]`, `suggestionIds[]`: links to the new understanding records.

The persistent repository additionally has:

- `entities[]`: canonical generic entities (`PERSON`, `ORGANIZATION`, `PLACE`, `PROJECT`, `EVENT`, `PRODUCT`).
- `relations[]`: graph edges with `OBSERVED`, `PROPOSED`, `CONFIRMED`, `REJECTED`, `SUPERSEDED` states.
- `suggestions[]`: explainable P0 suggestions.
- `actions[]`: reversible executions with a source suggestion and reversal payload.
- `timelineEvents[]`: confirmed timeline actions.
- `decisionMemory[]`: reserved persistent collection for the next stage of feedback learning.

Existing JSON data is migrated lazily by the repository reader: absent arrays are initialized and legacy objects receive the new embedded arrays. Existing originals and versions are untouched.

## P0 flow

```text
Source / original
→ observations
→ candidates
→ persistent suggestions
→ human decision
→ action record
→ confirmed entity/relation/budget/timeline/task/project projection
```

No financial, entity, timeline or task suggestion created by the new pipeline is applied before a validation action.

## P0 suggestion kinds

- `CLASSIFY_OBJECT`
- `CREATE_ENTITY`
- `CREATE_RELATION`
- `ADD_TO_PROJECT`
- `ADD_TO_BUDGET`
- `CREATE_TIMELINE_EVENT`
- `CREATE_TASK`

A suggestion carries WHAT, WHY, evidence, confidence, payload and candidate/relation provenance.

## Actions and undo

`POST /api/suggestions/:id/decision` accepts or rejects a suggestion.

Accepted suggestions create an `ActionRecord`. `POST /api/actions/:id/undo` reverses the resulting budget item, task, timeline event, relation state, classification or project membership without deleting the original source, observations, candidates, suggestion or history.

## Views connected to confirmed state

- **À réviser** reads pending suggestions plus technical review states.
- **Contacts** reads confirmed canonical entities.
- **Timeline** reads confirmed timeline events.
- **Budget** ignores inactive reversed budget items.
- **Projects** keeps Magic Folder membership and now creates a canonical PROJECT entity when a Magic Folder is created.

## Studio Lumière test executed

Input document contained:

```text
DEVIS N° DL-2026-04
Studio Lumière
Photographie mariage
Total TTC : 2 400 €
Acompte : 800 €
Solde : 1 600 €
Échéance : 15 septembre 2026
contact@studio-lumiere.fr
```

Observed result:

```text
Classification: Devis
Amount observations: 2 400 DOCUMENT_TOTAL, 800 DEPOSIT, 1 600 BALANCE
Date observation: 15 septembre 2026 / POTENTIAL_DEADLINE
```

Persistent suggestions were generated for classification, organization creation, total/deposit/balance budget actions, timeline event and project association.

The `ADD_TO_BUDGET 2 400` suggestion was approved. `/api/budget` returned `totalDocumented: 2400`. Its ActionRecord was then undone. `/api/budget` returned `totalDocumented: 0`. The source object and its observations remained present.

## Remaining limits

- Entity resolution/fusion UI and contradiction handling are P1; entity creation is P0 canonical but merging is not automatic.
- Active project context and direct URL/text/clipboard intake are P1.
- `decisionMemory[]` is a reserved model; repeated correction rule proposals are P3.
- Existing parsers are deterministic; an external semantic model remains optional and must remain explainable.
- The JSON repository and in-memory serialized queue are functional for this prototype but production needs transactional storage and durable workers.
