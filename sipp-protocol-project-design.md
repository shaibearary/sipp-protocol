# SIPP: Sensory Interoperability & Perception Protocol

**Git repository:** `sipp-protocol`

**Repository description:** A protocol and data model for structured observation of human sensory perception across cultural contexts, including participant consent, anonymized records, and reproducible field procedures.

**Project type:** Consent-first, cross-cultural sensory protocol

**Status:** Discovery complete / protocol ready for first field run

**Environment:** Madeira Island, with culturally distinct food and drink inputs

## Abstract

SIPP is a small protocol for observing how different people interpret the same unfamiliar sensory inputs.

The initial field kit contains Chinese baijiu found in Madeira, latiao, and wasabi beans. The project treats these products as protocol inputs rather than as a competition or a taste-ranking exercise. Each participant may produce a different interpretation, while the protocol provides a common structure for recording those interpretations.

The project is deliberately playful, but its design language is technical: defined inputs, explicit consent, anonymous event records, repeatable sampling, and transparent limitations.

## Completed work

The following work has already been completed:

1. **Local discovery:** Chinese baijiu was found in Madeira Island.
2. **Input acquisition:** The initial field kit was assembled with three contrasting inputs:
   - 62% baijiu (`BJ-62`)
   - Latiao (`LT-01`)
   - Wasabi beans (`WB-01`)
3. **Input classification:** The baijiu was identified as the high-intensity input; latiao and wasabi beans provide contrasting spice, texture, crunch, and nasal heat signals.
4. **Project direction:** The discovery was converted into a cross-cultural sensory interoperability project rather than a simple product tasting.
5. **Protocol design:** The first version of the SIPP data model, participation states, measurement fields, safety constraints, and success criteria has been defined.

No participant reaction data has been collected yet. The next phase is the first consent-based field run.

## Current state

```text
[COMPLETE] Find baijiu in Madeira
[COMPLETE] Assemble baijiu / latiao / wasabi input set
[COMPLETE] Define SIPP/0.1 protocol
[NEXT]    Run voluntary participant session
[NEXT]    Collect anonymous reaction records
[NEXT]    Analyse convergence and divergence
[NEXT]    Preserve final field notes and residual reference sample
```

## Design thesis

Cross-cultural exchange is an interoperability problem.

Two people can receive the same input and produce different outputs because their expectations, cultural references, sensory memory, and personal preferences differ. A useful protocol does not force those outputs into a single “correct” value. It preserves the difference while creating a shared interface for comparison.

SIPP therefore models tasting as a human-scale protocol layer:

```text
Input artifact -> participant perception -> verbal encoding -> anonymous event record
```

The project demonstrates that interoperability does not require identical experiences. It requires a mutually understandable method for exchanging observations.

## Scope

### In scope

- Discovery and documentation of Chinese baijiu in Madeira.
- Informal comparison of baijiu, latiao, and wasabi beans.
- Anonymous first-impression and preference data.
- Cross-cultural interpretation of flavour, aroma, texture, intensity, and familiarity.
- A repeatable protocol that can be run with different groups.

### Out of scope

- Scientific claims about national or cultural taste preferences.
- Medical, nutritional, or psychological research.
- Ranking one culture’s food as better than another’s.
- Collecting personally identifiable or sensitive participant data.
- Treating alcohol consumption as a requirement for participation.

## Input matrix

| Input ID | Artifact | Primary signal | Expected protocol value |
|---|---|---|---|
| `BJ-62` | Chinese baijiu, 62% ABV | Aroma, heat, intensity, unfamiliarity | High-variance perception input |
| `LT-01` | Latiao | Spice, chewiness, seasoning, texture | Texture and spice contrast |
| `WB-01` | Wasabi beans | Crunch, sharpness, nasal heat | Short, high-intensity signal |

The baijiu is treated as a high-intensity input. The project goal is shared sampling and observation, not bottle depletion. A small residual amount should remain as a reference sample so the original input state is not completely consumed.

## Protocol objectives

1. Establish a common vocabulary for describing unfamiliar sensory inputs.
2. Capture how the same input is interpreted by different participants.
3. Compare convergence and divergence across the three artifacts.
4. Demonstrate a practical model of agency: participation, abstention, and data contribution are all explicit choices.
5. Produce a small, inspectable dataset that can be discussed without exposing personal identity.

## Participant state model

Each participant can move independently through the following states:

```text
INVITED
  |  decline
  v
OPTED_OUT

INVITED -> CONSENTED -> OBSERVER
                    \-> SENSORY_SAMPLE -> RECORDED
```

`OBSERVER` is a complete participation mode. A person may inspect the packaging, discuss the items, smell an input, or review the results without consuming anything.

The protocol must never infer consent from presence in the room, social pressure, or participation in conversation.

## Measurement model

Each opted-in participant contributes a compact observation record. The preferred scale is 1–5, supported by free-text descriptors.

| Field | Type | Description |
|---|---|---|
| `participant_id` | pseudonymous string | `P01`, `P02`, etc.; never a real name |
| `input_id` | enum | `BJ-62`, `LT-01`, or `WB-01` |
| `mode` | enum | `observe`, `smell`, or `taste` |
| `intensity` | integer 1–5 | Perceived sensory intensity |
| `familiarity` | integer 1–5 | How familiar the input feels |
| `preference` | integer 1–5 | Personal enjoyment, if the participant wants to rate it |
| `descriptor` | short text | One or two words describing the experience |
| `context_note` | optional text | Cultural or personal reference offered voluntarily |

Example record:

```json
{
  "participant_id": "P01",
  "input_id": "BJ-62",
  "mode": "smell",
  "intensity": 5,
  "familiarity": 1,
  "preference": null,
  "descriptor": "fruity, intense",
  "context_note": "Compared it with a strong local spirit"
}
```

`null` is a valid value. It means the participant did not want to rate preference or did not consume the input.

## Data model

The project can be represented as an append-only observation log:

```text
ObservationLog {
  protocol_version: "SIPP/0.1",
  location: "Madeira Island",
  inputs: [BJ-62, LT-01, WB-01],
  observations: [ObservationRecord...],
  residual_reference_sample: true
}
```

The dataset should remain local to the project unless participants explicitly agree to broader sharing. Any published summary should contain aggregate counts, distributions, and anonymised descriptors only.

## Derived metrics

The first version does not need sophisticated statistics. The following metrics are sufficient for a useful prototype:

### Participation metrics

- Number invited.
- Number opted out.
- Number of observers.
- Number of sensory samples.
- Number of usable anonymous records.

### Perception metrics

- Mean and median intensity per input.
- Mean familiarity per input.
- Preference distribution per input.
- Descriptor frequency by input.
- Agreement versus disagreement between participants.

### Interoperability metrics

- **Vocabulary overlap:** how often participants use similar descriptors.
- **Interpretation divergence:** how wide the reaction range is for the same input.
- **Context translation rate:** how often participants explain an unfamiliar input using a familiar cultural reference.
- **Agency integrity:** whether every record can be traced to an explicit observe, smell, taste, or decline choice.

These metrics describe the protocol’s observations. They do not generalise to entire cultures or populations.

## Execution constraints

- Participation is voluntary and may stop at any time.
- Alcohol samples are limited to very small portions for consenting legal-age adults only.
- No one is expected or encouraged to finish the baijiu.
- Keep a residual baijiu sample at the bottom of the bottle as an input reference.
- Provide water and a non-alcoholic participation path.
- Do not serve alcohol to anyone who is driving, pregnant, unwell, taking alcohol-sensitive medication, or otherwise avoiding alcohol.
- Check product labels for allergens and dietary restrictions before serving latiao or wasabi beans.
- Do not record names, medical information, nationality, ethnicity, or other sensitive attributes unless there is a separately justified and explicitly consented research design.

## Threat model

SIPP is a human protocol, so its main failure modes are social and interpretive rather than technical.

| Threat | Failure mode | Mitigation |
|---|---|---|
| Social pressure | A participant tastes because others expect it | Make decline and observer states explicit |
| Sampling bias | The group is treated as representative of a culture | Describe results as local observations only |
| Intensity distortion | The 62% baijiu dominates every comparison | Use tiny samples, water, and separate observations |
| Data leakage | Reaction records reveal participant identity | Use pseudonymous IDs and aggregate reporting |
| Category collapse | Different reactions are reduced to one winner | Preserve descriptors and distribution, not only averages |
| Residual-input loss | The original artifact disappears during the session | Retain a small reference sample |

## Reproducibility checklist

For each run, record:

- Protocol version.
- Date and location at city/island level only.
- Input IDs and packaging details.
- Number of participants by participation mode.
- Serving order.
- Water or palate-reset method.
- Anonymous observation records.
- Any changes made to the protocol during the run.

The protocol is reproducible when another group can recreate the same input matrix and data fields without needing the original presenter’s memory.

## Expected output

The first SIPP run should produce:

1. A short README explaining the project and its boundaries.
2. An input inventory for `BJ-62`, `LT-01`, and `WB-01`.
3. An anonymised observation log.
4. A small summary of convergent and divergent reactions.
5. A residual reference sample of the baijiu.
6. A list of protocol changes for `SIPP/0.2`.

## Success criteria

The prototype is successful if it demonstrates all four of the following:

- A shared protocol can hold different personal and cultural interpretations.
- Participation and abstention are both first-class states.
- Reaction data can be collected without collecting identity.
- The final result preserves ambiguity instead of manufacturing a universal preference.

## Versioning

Current version: `SIPP/0.1`

Potential `SIPP/0.2` extensions:

- Blind versus labelled presentation modes.
- More precise aroma, texture, and aftertaste vocabularies.
- A small visualisation of reaction distributions.
- A comparison between local Madeira references and imported product references.
- A signed, append-only observation log for provenance.

## Open questions

- How much of a reaction is driven by flavour, and how much by expectation?
- Does explanation before tasting change the response distribution?
- Which descriptors travel well across languages and cultures?
- Can a protocol preserve cultural difference without turning it into a fixed category?

## Final field notes
