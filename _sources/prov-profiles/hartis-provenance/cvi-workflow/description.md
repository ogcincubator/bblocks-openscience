# HARTIS CVI Workflow Provenance

This candidate Building Block describes provenance for the complete HARTIS
Coastal Vulnerability Index workflow. It is deliberately workflow-specific:
the profile connects the workflow definition and planned processing steps to
the runtime activities and their input and output entities.

The candidate covers the following chain:

1. configuration and source data preparation;
2. coastline extraction;
3. transect generation;
4. land-cover, slope, erosion and elevation calculations; and
5. final CVI calculation and GeoJSON result generation.

The profile is developed locally in the HARTIS repository first. It is not an
official OGC Register entry or a mature shared Building Block until reviewed
and accepted through the relevant OGC contribution process.

## Relationship to shared provenance

The candidate is intended to align with the common OGC PROV Building Block and
the shared processing-step profile. Its additional value is the explicit
representation of the complete CVI workflow, including design-time plans,
runtime activities, data entities and the links between them.

### Conformance to the Workflow Provenance Graph profile

This block profiles the [Workflow Provenance Graph](bblock://ogc.osc.prov-profiles.workflow-graph)
in its bundle form, so every activity in the bundle, including `runtime` and each of
`runtime.activities`, must be a
[Registered Processing Step](bblock://ogc.osc.prov-profiles.processing-step).
Every node states its PROV class in `provType` (`Entity` or `Activity`); the specific
types are IRIs or CURIEs in `entityType` (`prov:Bundle`, `prov:Plan`, `ospd:VectorDataset`)
or `activityType`. Each runtime activity carries its process type in `activityType`;
the design-time `plans` keep theirs in `processType` (`dct:type`).
Each node references its PROV building block (the bundle, workflow definition, plans and
entities are PROV entities; `runtime` is a PROV activity; each step is a Registered Processing
Step), so identifiers, `provType`, `entityType`/`activityType` and all PROV relations, together
with their JSON-LD mappings, are inherited. This block's schema and `context.jsonld` hold only
what HARTIS adds:

- the `ospd`, `hartis` and `p-plan` prefixes;
- `processType` (`dct:type`) on plans;
- `workflowDefinition` (`hartis:workflowDefinition`), linking the bundle to the workflow plan;
- `plan` (`p-plan:correspondsToStep`), linking each step activity to its step of the plan;
- `activities`, the steps of the run, each `dcterms:isPartOf` the run (a reverse property);
- `runtime` (`dcterms:hasPart`), the run contained in the bundle;
- `plans` and `entities` as `@included`, so the nested nodes are part of the graph.

The workflow, its execution and the executor are kept apart with the generic workflow classes of
the [activity type register profile](https://w3id.org/ogc/rim/activity-type/):

- the workflow definition is the `acttype:WorkflowPlan` (a `prov:Plan` and `p-plan:Plan`); each
  design-time plan is a `p-plan:Step` of it (`p-plan:isStepOfPlan`);
- `runtime` is the `acttype:WorkflowRun` (a `prov:Activity`); its `qualifiedAssociation` names the
  plan it follows (`hadPlan`) and the agent that executed it;
- that agent, the CVI workflow container, is an `acttype:WorkflowRunner` and `prov:SoftwareAgent`.

The workflow run reports its own inputs and output by reference only: it uses the inputs of
each step that no other step generated, and generates the output of the last step.
The example conforms to the JSON schema and the SHACL shapes.
