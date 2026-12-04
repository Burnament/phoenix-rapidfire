# PHOENIX RapidFire: model and integration guide

PHOENIX RapidFire integrates Australian bushfire knowledge with spatial fuel, weather and terrain information to simulate fire development and associated characteristics. Its development is associated with the University of Melbourne and Bushfire CRC.

## Formulation and scientific context

The technical reference describes a continuous, dynamic, empirically based fire-characterisation system, including fire spread and configurable ember, convection and suppression processes.

Tolhurst, Shields and Chong (2008), “Phoenix: Development and Application of a Bushfire Risk Management Tool,” is the foundational seed. Later technical guidance describes particular releases; it is not evidence that every feature existed in 2008.

## Inputs and outputs

**Inputs.** Spatial fuel and terrain; weather; ignition and fire history; selected suppression and asset information. Retain the fuel-specific relationships and all non-default settings.

**Outputs.** Progression, intensity, flame height, ember and asset-related products depending on configuration. Keep these products separate from the perimeter snapshots used in Burnament.

## Scope and limitations

Version-specific conceptual and empirical components require explicit configuration. Suppression and spotting can change growth materially; disclose whether they are active rather than assuming a universal baseline.

Published evaluation belongs to the scenario, implementation and observations tested.
The synthetic square example in this repository checks interchange mechanics; it is
not a PHOENIX RapidFire simulation or a measure of predictive accuracy.

## Obtain and verify the engine

Follow the PHOENIX technical reference and obtain an authorized distribution through its custodians. Pin the installed version and reference-guide version, prepare inputs as specified and verify a documented sample export.

**Access and rights.** Do not infer an open-source license from public papers or technical guidance. Confirm executable access, automation rights and redistribution with the distribution’s terms before packaging.

These are upstream setup requirements, not an automated installation supplied here.
Keep the simulator separate from the shared Python contract package. The baseline
container currently runs contract tools only.

## Burnament adapter boundary

Use `phoenix-rapidfire` as the `model_id` in a genuine PHOENIX RapidFire run manifest. Keep
`model_id: synthetic` in the shared example so that a fixture cannot be mistaken for
model evidence. Record the engine version/commit, executable checksum, complete
configuration, hardware, runtime and input provenance for real runs.

1. Prepare the native inputs described above; retain source, access method, format,
   license, required citations, units and checksums. No model data is downloaded by
   this documentation update.
2. Run a documented upstream reference case and preserve its logs before adapting
   a tournament scenario. Record numerical resolution and any configuration changes.
3. Convert the native output to cumulative burned-area polygons at the requested
   elapsed seconds. Declare CRS, no-data handling, threshold, holes and boundary
   clipping. Never substitute an intensity or probability map for burned area.
4. Validate the resulting manifest and polygons with the [shared contract](contract.md),
   then return a provenance-preserving bundle through [coordination](coordination.md).

**Current implementation:** shared validation, polygon normalization and request/return
handling exist. Native PHOENIX RapidFire execution and an end-to-end PHOENIX RapidFire adapter have not
been implemented or scientifically validated here.

The template also carried an [ELMFIRE historical importer](elmfire-import.md).
It is retained as inherited tooling and is not a native adapter for this model.

## Authoritative starting points

- [PHOENIX research group overview](https://www.flarewildfire.com/software/phoenix-rapidfire/)
- [Technical reference: fire behaviour](https://firepredictions.atlassian.net/wiki/spaces/PH/pages/406192171/TRG+Chapter+5+Fire+Behaviour)

[References and citing literature](literature.md) record the seed publications and
the scope of the citation search. Sources reviewed on 2026-12-04.
