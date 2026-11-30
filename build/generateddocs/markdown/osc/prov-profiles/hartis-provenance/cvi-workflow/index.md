
# HARTIS CVI Workflow Provenance (Schema)

`ogc.osc.prov-profiles.hartis-provenance.cvi-workflow` *v0.1.0*

A provenance profile for the complete HARTIS Coastal Vulnerability Index workflow, from configuration and source data through coastline extraction, transect generation, indicator calculations and the final CVI result.

[*Status*](http://www.opengis.net/def/status): Under development

## Description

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

## Examples

### HARTIS full CVI workflow provenance candidate
A complete design-time and runtime provenance representation for the HARTIS CVI workflow, including plans, activities, inputs and outputs.
#### json
```json
{
  "id": "hartis:cvi-run-example-001",
  "provType": "Entity",
  "entityType": "prov:Bundle",
  "label": "HARTIS CVI workflow design-time and runtime provenance skeleton",
  "status": "illustrative-candidate",
  "workflowDefinition": {
    "id": "hartis:cvi-workflow",
    "provType": "Entity",
    "entityType": [
      "prov:Plan",
      "p-plan:Plan",
      "acttype:WorkflowPlan"
    ],
    "label": "HARTIS Coastal Vulnerability Index workflow",
    "sourceWorkflow": "cvi_workflow.cwl",
    "executionImage": "ghcr.io/hartis-org/cvi-workflow:latest"
  },
  "plans": [
    {
      "id": "hartis:cvi-workflow/step/setup-env",
      "provType": "Entity",
      "entityType": ["prov:Plan", "p-plan:Step"],
      "p-plan:isStepOfPlan": "hartis:cvi-workflow",
      "label": "Validate CVI configuration and initialize output workspace",
      "processType": "https://w3id.org/ogc/ospd/activity-type/cvi-configuration-validation",
      "sourceCode": "steps/setup_env.py"
    },
    {
      "id": "hartis:cvi-workflow/step/extract-coastline",
      "provType": "Entity",
      "entityType": ["prov:Plan", "p-plan:Step"],
      "p-plan:isStepOfPlan": "hartis:cvi-workflow",
      "label": "Extract coastline geometry for selected AOI",
      "processType": "https://w3id.org/ogc/ospd/activity-type/cvi-coastline-extraction",
      "sourceCode": "steps/extract_coastline.py"
    },
    {
      "id": "hartis:cvi-workflow/step/generate-transects",
      "provType": "Entity",
      "entityType": ["prov:Plan", "p-plan:Step"],
      "p-plan:isStepOfPlan": "hartis:cvi-workflow",
      "label": "Generate cross-shore transects from coastline",
      "processType": "https://w3id.org/ogc/ospd/activity-type/cvi-transect-generation",
      "sourceCode": "steps/generate_transects.py"
    },
    {
      "id": "hartis:cvi-workflow/step/compute-landcover",
      "provType": "Entity",
      "entityType": ["prov:Plan", "p-plan:Step"],
      "p-plan:isStepOfPlan": "hartis:cvi-workflow",
      "label": "Compute land-cover vulnerability score per transect",
      "processType": "https://w3id.org/ogc/ospd/activity-type/cvi-land-cover-analysis",
      "sourceCode": "steps/compute_landcover.py"
    },
    {
      "id": "hartis:cvi-workflow/step/compute-slope",
      "provType": "Entity",
      "entityType": ["prov:Plan", "p-plan:Step"],
      "p-plan:isStepOfPlan": "hartis:cvi-workflow",
      "label": "Compute slope vulnerability score per transect",
      "processType": "https://w3id.org/ogc/ospd/activity-type/GA021",
      "sourceCode": "steps/compute_slope.py"
    },
    {
      "id": "hartis:cvi-workflow/step/compute-erosion",
      "provType": "Entity",
      "entityType": ["prov:Plan", "p-plan:Step"],
      "p-plan:isStepOfPlan": "hartis:cvi-workflow",
      "label": "Compute erosion vulnerability score per transect",
      "processType": "https://w3id.org/ogc/ospd/activity-type/cvi-erosion-data-integration",
      "sourceCode": "steps/compute_erosion.py"
    },
    {
      "id": "hartis:cvi-workflow/step/compute-elevation",
      "provType": "Entity",
      "entityType": ["prov:Plan", "p-plan:Step"],
      "p-plan:isStepOfPlan": "hartis:cvi-workflow",
      "label": "Compute coastal elevation vulnerability score per transect",
      "processType": "https://w3id.org/ogc/ospd/activity-type/cvi-elevation-analysis",
      "sourceCode": "steps/compute_elevation.py"
    },
    {
      "id": "hartis:cvi-workflow/step/compute-cvi",
      "provType": "Entity",
      "entityType": ["prov:Plan", "p-plan:Step"],
      "p-plan:isStepOfPlan": "hartis:cvi-workflow",
      "label": "Compute final Coastal Vulnerability Index classification",
      "processType": "https://w3id.org/ogc/ospd/activity-type/cvi-vulnerability-index-scoring",
      "sourceCode": "steps/compute_cvi.py"
    }
  ],
  "runtime": {
    "id": "hartis:cvi-run-example-001/runtime",
    "provType": "Activity",
    "activityType": "acttype:WorkflowRun",
    "label": "Illustrative CVI workflow execution",
    "qualifiedAssociation": {
      "provType": "Association",
      "agent": "hartis:cvi-workflow/container/cvi-workflow-latest",
      "hadPlan": "hartis:cvi-workflow"
    },
    "used": [
      "hartis:cvi-run-example-001/entity/cvi-scoring-config",
      "hartis:cvi-run-example-001/entity/med-coastal-aois",
      "hartis:cvi-run-example-001/entity/nominatim-response",
      "hartis:cvi-run-example-001/entity/overpass-coastline-response",
      "hartis:cvi-run-example-001/entity/esa-worldcover-2021",
      "hartis:cvi-run-example-001/entity/copernicus-dem",
      "hartis:cvi-run-example-001/entity/deltares-chw-erosion-wfs"
    ],
    "generated": "hartis:cvi-run-example-001/entity/transects-with-cvi-equal",
    "wasAssociatedWith": [
      {
        "id": "hartis:cvi-workflow/container/cvi-workflow-latest",
        "provType": "Agent",
        "agentType": ["prov:SoftwareAgent", "acttype:WorkflowRunner"],
        "label": "CVI workflow container (ghcr.io/hartis-org/cvi-workflow:latest)"
      }
    ],
    "activities": [
      {
        "id": "hartis:cvi-run-example-001/activity/setup-env",
        "provType": "Activity",
        "activityType": "https://w3id.org/ogc/ospd/activity-type/cvi-configuration-validation",
        "plan": "hartis:cvi-workflow/step/setup-env",
        "used": ["hartis:cvi-run-example-001/entity/cvi-scoring-config"],
        "generated": ["hartis:cvi-run-example-001/entity/validated-config"],
        "qualifiedUsage": [{
          "entity": "hartis:cvi-run-example-001/entity/cvi-scoring-config",
          "hadRole": "hartis:role/workflowConfiguration"
        }],
        "wasAssociatedWith": [
          "hartis:cvi-workflow/software/setup-env-py",
          "hartis:cvi-workflow/container/cvi-workflow-latest"
        ],
        "parameters": {"outputDirectory": "output_data", "expectedConfigKeys": ["weights"]}
      },
      {
        "id": "hartis:cvi-run-example-001/activity/extract-coastline",
        "provType": "Activity",
        "activityType": "https://w3id.org/ogc/ospd/activity-type/cvi-coastline-extraction",
        "plan": "hartis:cvi-workflow/step/extract-coastline",
        "used": [
          "hartis:cvi-run-example-001/entity/med-coastal-aois",
          "hartis:cvi-run-example-001/entity/nominatim-response",
          "hartis:cvi-run-example-001/entity/overpass-coastline-response"
        ],
        "generated": ["hartis:cvi-run-example-001/entity/coastline-gpkg"],
        "qualifiedUsage": [
          {"entity": "hartis:cvi-run-example-001/entity/med-coastal-aois", "hadRole": "hartis:role/aoiCandidateSource"},
          {"entity": "hartis:cvi-run-example-001/entity/nominatim-response", "hadRole": "hartis:role/aoiGeocodingResponse"},
          {"entity": "hartis:cvi-run-example-001/entity/overpass-coastline-response", "hadRole": "hartis:role/sourceCoastlineFeatures"}
        ],
        "wasAssociatedWith": [
          "hartis:cvi-workflow/software/extract-coastline-py",
          "hartis:cvi-workflow/container/cvi-workflow-latest"
        ],
        "wasInformedBy": ["hartis:cvi-run-example-001/activity/setup-env"],
        "parameters": {
          "osmFilter": "natural=coastline",
          "maxAoiAttempts": 5,
          "outputFormat": "GeoPackage"
        }
      },
      {
        "id": "hartis:cvi-run-example-001/activity/generate-transects",
        "provType": "Activity",
        "activityType": "https://w3id.org/ogc/ospd/activity-type/cvi-transect-generation",
        "plan": "hartis:cvi-workflow/step/generate-transects",
        "used": ["hartis:cvi-run-example-001/entity/coastline-gpkg"],
        "generated": ["hartis:cvi-run-example-001/entity/transects-geojson"],
        "qualifiedUsage": [{
          "entity": "hartis:cvi-run-example-001/entity/coastline-gpkg",
          "hadRole": "hartis:role/sourceCoastline"
        }],
        "wasAssociatedWith": [
          "hartis:cvi-workflow/software/generate-transects-py",
          "hartis:cvi-workflow/container/cvi-workflow-latest"
        ],
        "wasInformedBy": ["hartis:cvi-run-example-001/activity/extract-coastline"],
        "parameters": {
          "spacingMeters": 50,
          "transectLengthMeters": 400,
          "maxProcessedCoastlineMeters": 15000,
          "processingCrs": "EPSG:3857",
          "outputCrs": "EPSG:4326"
        }
      },
      {
        "id": "hartis:cvi-run-example-001/activity/compute-landcover",
        "provType": "Activity",
        "activityType": "https://w3id.org/ogc/ospd/activity-type/cvi-land-cover-analysis",
        "plan": "hartis:cvi-workflow/step/compute-landcover",
        "used": [
          "hartis:cvi-run-example-001/entity/transects-geojson",
          "hartis:cvi-run-example-001/entity/validated-config",
          "hartis:cvi-run-example-001/entity/esa-worldcover-2021"
        ],
        "generated": ["hartis:cvi-run-example-001/entity/transects-with-land-cover"],
        "qualifiedUsage": [
          {"entity": "hartis:cvi-run-example-001/entity/transects-geojson", "hadRole": "hartis:role/analysisUnits"},
          {"entity": "hartis:cvi-run-example-001/entity/validated-config", "hadRole": "hartis:role/classificationConfiguration"},
          {"entity": "hartis:cvi-run-example-001/entity/esa-worldcover-2021", "hadRole": "hartis:role/sourceLandCoverRaster"}
        ],
        "wasAssociatedWith": [
          "hartis:cvi-workflow/software/compute-landcover-py",
          "hartis:cvi-workflow/container/cvi-workflow-latest"
        ],
        "wasInformedBy": ["hartis:cvi-run-example-001/activity/generate-transects"],
        "parameters": {"derivedMeasure": "dominant land-cover class and CVI score"}
      },
      {
        "id": "hartis:cvi-run-example-001/activity/compute-slope",
        "provType": "Activity",
        "activityType": "https://w3id.org/ogc/ospd/activity-type/GA021",
        "plan": "hartis:cvi-workflow/step/compute-slope",
        "used": [
          "hartis:cvi-run-example-001/entity/transects-geojson",
          "hartis:cvi-run-example-001/entity/validated-config",
          "hartis:cvi-run-example-001/entity/copernicus-dem"
        ],
        "generated": ["hartis:cvi-run-example-001/entity/transects-with-slope"],
        "qualifiedUsage": [
          {"entity": "hartis:cvi-run-example-001/entity/transects-geojson", "hadRole": "hartis:role/analysisUnits"},
          {"entity": "hartis:cvi-run-example-001/entity/validated-config", "hadRole": "hartis:role/classificationConfiguration"},
          {"entity": "hartis:cvi-run-example-001/entity/copernicus-dem", "hadRole": "hartis:role/sourceElevationRaster"}
        ],
        "wasAssociatedWith": [
          "hartis:cvi-workflow/software/compute-slope-py",
          "hartis:cvi-workflow/container/cvi-workflow-latest"
        ],
        "wasInformedBy": ["hartis:cvi-run-example-001/activity/generate-transects"],
        "parameters": {"processingCrs": "EPSG:3035", "derivedMeasure": "slope percent"}
      },
      {
        "id": "hartis:cvi-run-example-001/activity/compute-erosion",
        "provType": "Activity",
        "activityType": "https://w3id.org/ogc/ospd/activity-type/cvi-erosion-data-integration",
        "plan": "hartis:cvi-workflow/step/compute-erosion",
        "used": [
          "hartis:cvi-run-example-001/entity/transects-geojson",
          "hartis:cvi-run-example-001/entity/validated-config",
          "hartis:cvi-run-example-001/entity/deltares-chw-erosion-wfs"
        ],
        "generated": ["hartis:cvi-run-example-001/entity/transects-with-erosion"],
        "qualifiedUsage": [
          {"entity": "hartis:cvi-run-example-001/entity/transects-geojson", "hadRole": "hartis:role/analysisUnits"},
          {"entity": "hartis:cvi-run-example-001/entity/validated-config", "hadRole": "hartis:role/classificationConfiguration"},
          {"entity": "hartis:cvi-run-example-001/entity/deltares-chw-erosion-wfs", "hadRole": "hartis:role/sourceErosionClasses"}
        ],
        "wasAssociatedWith": [
          "hartis:cvi-workflow/software/compute-erosion-py",
          "hartis:cvi-workflow/container/cvi-workflow-latest"
        ],
        "wasInformedBy": ["hartis:cvi-run-example-001/activity/generate-transects"],
        "parameters": {"derivedMeasure": "erosion class and CVI score", "rescale": {"1": 1, "2": 3, "3": 5}}
      },
      {
        "id": "hartis:cvi-run-example-001/activity/compute-elevation",
        "provType": "Activity",
        "activityType": "https://w3id.org/ogc/ospd/activity-type/cvi-elevation-analysis",
        "plan": "hartis:cvi-workflow/step/compute-elevation",
        "used": [
          "hartis:cvi-run-example-001/entity/transects-geojson",
          "hartis:cvi-run-example-001/entity/validated-config",
          "hartis:cvi-run-example-001/entity/copernicus-dem"
        ],
        "generated": ["hartis:cvi-run-example-001/entity/transects-with-elevation"],
        "qualifiedUsage": [
          {"entity": "hartis:cvi-run-example-001/entity/transects-geojson", "hadRole": "hartis:role/analysisUnits"},
          {"entity": "hartis:cvi-run-example-001/entity/validated-config", "hadRole": "hartis:role/classificationConfiguration"},
          {"entity": "hartis:cvi-run-example-001/entity/copernicus-dem", "hadRole": "hartis:role/sourceElevationRaster"}
        ],
        "wasAssociatedWith": [
          "hartis:cvi-workflow/software/compute-elevation-py",
          "hartis:cvi-workflow/container/cvi-workflow-latest"
        ],
        "wasInformedBy": ["hartis:cvi-run-example-001/activity/generate-transects"],
        "parameters": {"derivedMeasure": "maximum elevation per transect"}
      },
      {
        "id": "hartis:cvi-run-example-001/activity/compute-cvi",
        "provType": "Activity",
        "activityType": "https://w3id.org/ogc/ospd/activity-type/cvi-vulnerability-index-scoring",
        "plan": "hartis:cvi-workflow/step/compute-cvi",
        "used": [
          "hartis:cvi-run-example-001/entity/transects-with-land-cover",
          "hartis:cvi-run-example-001/entity/transects-with-slope",
          "hartis:cvi-run-example-001/entity/transects-with-erosion",
          "hartis:cvi-run-example-001/entity/transects-with-elevation",
          "hartis:cvi-run-example-001/entity/validated-config"
        ],
        "generated": ["hartis:cvi-run-example-001/entity/transects-with-cvi-equal"],
        "qualifiedUsage": [
          {"entity": "hartis:cvi-run-example-001/entity/transects-with-land-cover", "hadRole": "hartis:role/landCoverScore"},
          {"entity": "hartis:cvi-run-example-001/entity/transects-with-slope", "hadRole": "hartis:role/slopeScore"},
          {"entity": "hartis:cvi-run-example-001/entity/transects-with-erosion", "hadRole": "hartis:role/erosionScore"},
          {"entity": "hartis:cvi-run-example-001/entity/transects-with-elevation", "hadRole": "hartis:role/elevationScore"},
          {"entity": "hartis:cvi-run-example-001/entity/validated-config", "hadRole": "hartis:role/classificationConfiguration"}
        ],
        "wasAssociatedWith": [
          "hartis:cvi-workflow/software/compute-cvi-py",
          "hartis:cvi-workflow/container/cvi-workflow-latest"
        ],
        "wasInformedBy": [
          "hartis:cvi-run-example-001/activity/compute-landcover",
          "hartis:cvi-run-example-001/activity/compute-slope",
          "hartis:cvi-run-example-001/activity/compute-erosion",
          "hartis:cvi-run-example-001/activity/compute-elevation"
        ],
        "parameters": {
          "indexMethod": "equal geometric CVI",
          "formula": "sqrt(product(scores) / number_of_scores)"
        }
      }
    ]
  },
  "entities": [
    {"id": "hartis:cvi-run-example-001/entity/cvi-scoring-config", "provType": "Entity", "label": "CVI scoring configuration", "path": "config/cvi_scoring_simple.json"},
    {"id": "hartis:cvi-run-example-001/entity/validated-config", "provType": "Entity", "label": "Validated CVI configuration", "path": "output_data/config_validated.json", "wasGeneratedBy": "hartis:cvi-run-example-001/activity/setup-env"},
    {"id": "hartis:cvi-run-example-001/entity/med-coastal-aois", "provType": "Entity", "label": "Mediterranean coastal AOI candidates", "format": "text/csv", "path": "input_data/med_coastal_aois.csv"},
    {"id": "hartis:cvi-run-example-001/entity/nominatim-response", "provType": "Entity", "label": "Nominatim AOI geocoding response", "source": "OpenStreetMap Nominatim"},
    {"id": "hartis:cvi-run-example-001/entity/overpass-coastline-response", "provType": "Entity", "label": "Overpass coastline feature response", "source": "OpenStreetMap Overpass API"},
    {"id": "hartis:cvi-run-example-001/entity/coastline-gpkg", "provType": "Entity", "entityType": "ospd:VectorDataset", "label": "Extracted coastline geometry", "format": "application/geopackage+sqlite3", "path": "output_data/coastline.gpkg", "wasGeneratedBy": "hartis:cvi-run-example-001/activity/extract-coastline"},
    {"id": "hartis:cvi-run-example-001/entity/transects-geojson", "provType": "Entity", "entityType": "ospd:VectorDataset", "label": "Generated CVI transects", "format": "application/geo+json", "path": "output_data/transects.geojson", "wasGeneratedBy": "hartis:cvi-run-example-001/activity/generate-transects"},
    {"id": "hartis:cvi-run-example-001/entity/esa-worldcover-2021", "provType": "Entity", "label": "ESA WorldCover 2021 source", "source": "Copernicus Dataspace"},
    {"id": "hartis:cvi-run-example-001/entity/copernicus-dem", "provType": "Entity", "label": "Copernicus DEM source", "source": "Copernicus Dataspace"},
    {"id": "hartis:cvi-run-example-001/entity/deltares-chw-erosion-wfs", "provType": "Entity", "label": "Deltares Coastal Hazard Wheel erosion response", "source": "Deltares WFS"},
    {"id": "hartis:cvi-run-example-001/entity/transects-with-land-cover", "provType": "Entity", "entityType": "ospd:VectorDataset", "label": "Transects with land-cover scores", "path": "output_data/transects_with_land_cover.geojson", "wasGeneratedBy": "hartis:cvi-run-example-001/activity/compute-landcover"},
    {"id": "hartis:cvi-run-example-001/entity/transects-with-slope", "provType": "Entity", "entityType": "ospd:VectorDataset", "label": "Transects with slope scores", "path": "output_data/transects_with_slope.geojson", "wasGeneratedBy": "hartis:cvi-run-example-001/activity/compute-slope"},
    {"id": "hartis:cvi-run-example-001/entity/transects-with-erosion", "provType": "Entity", "entityType": "ospd:VectorDataset", "label": "Transects with erosion scores", "path": "output_data/transects_with_erosion.geojson", "wasGeneratedBy": "hartis:cvi-run-example-001/activity/compute-erosion"},
    {"id": "hartis:cvi-run-example-001/entity/transects-with-elevation", "provType": "Entity", "entityType": "ospd:VectorDataset", "label": "Transects with elevation scores", "path": "output_data/transects_with_elevation.geojson", "wasGeneratedBy": "hartis:cvi-run-example-001/activity/compute-elevation"},
    {"id": "hartis:cvi-run-example-001/entity/transects-with-cvi-equal", "provType": "Entity", "entityType": "ospd:VectorDataset", "label": "Final CVI classification", "path": "output_data/transects_with_cvi_equal.geojson", "wasGeneratedBy": "hartis:cvi-run-example-001/activity/compute-cvi"}
  ],
  "notes": [
    "This is a normalized HARTIS workflow skeleton, not a final OSPD serialization.",
    "The runtime activities are part of the run (dcterms:isPartOf) and correspond to the steps of the workflow plan (p-plan:correspondsToStep).",
    "External data sources are represented as entities; the exact representation of service calls remains open.",
    "All processType URIs are provisional and are not official Register identifiers.",
    "Credentials are intentionally not represented as values."
  ]
}

```

#### jsonld
```jsonld
{
  "@context": "https://ogcincubator.github.io/bblocks-openscience/build/annotated/osc/prov-profiles/hartis-provenance/cvi-workflow/context.jsonld",
  "id": "hartis:cvi-run-example-001",
  "provType": "Entity",
  "entityType": "prov:Bundle",
  "label": "HARTIS CVI workflow design-time and runtime provenance skeleton",
  "status": "illustrative-candidate",
  "workflowDefinition": {
    "id": "hartis:cvi-workflow",
    "provType": "Entity",
    "entityType": [
      "prov:Plan",
      "p-plan:Plan",
      "acttype:WorkflowPlan"
    ],
    "label": "HARTIS Coastal Vulnerability Index workflow",
    "sourceWorkflow": "cvi_workflow.cwl",
    "executionImage": "ghcr.io/hartis-org/cvi-workflow:latest"
  },
  "plans": [
    {
      "id": "hartis:cvi-workflow/step/setup-env",
      "provType": "Entity",
      "entityType": [
        "prov:Plan",
        "p-plan:Step"
      ],
      "p-plan:isStepOfPlan": "hartis:cvi-workflow",
      "label": "Validate CVI configuration and initialize output workspace",
      "processType": "https://w3id.org/ogc/ospd/activity-type/cvi-configuration-validation",
      "sourceCode": "steps/setup_env.py"
    },
    {
      "id": "hartis:cvi-workflow/step/extract-coastline",
      "provType": "Entity",
      "entityType": [
        "prov:Plan",
        "p-plan:Step"
      ],
      "p-plan:isStepOfPlan": "hartis:cvi-workflow",
      "label": "Extract coastline geometry for selected AOI",
      "processType": "https://w3id.org/ogc/ospd/activity-type/cvi-coastline-extraction",
      "sourceCode": "steps/extract_coastline.py"
    },
    {
      "id": "hartis:cvi-workflow/step/generate-transects",
      "provType": "Entity",
      "entityType": [
        "prov:Plan",
        "p-plan:Step"
      ],
      "p-plan:isStepOfPlan": "hartis:cvi-workflow",
      "label": "Generate cross-shore transects from coastline",
      "processType": "https://w3id.org/ogc/ospd/activity-type/cvi-transect-generation",
      "sourceCode": "steps/generate_transects.py"
    },
    {
      "id": "hartis:cvi-workflow/step/compute-landcover",
      "provType": "Entity",
      "entityType": [
        "prov:Plan",
        "p-plan:Step"
      ],
      "p-plan:isStepOfPlan": "hartis:cvi-workflow",
      "label": "Compute land-cover vulnerability score per transect",
      "processType": "https://w3id.org/ogc/ospd/activity-type/cvi-land-cover-analysis",
      "sourceCode": "steps/compute_landcover.py"
    },
    {
      "id": "hartis:cvi-workflow/step/compute-slope",
      "provType": "Entity",
      "entityType": [
        "prov:Plan",
        "p-plan:Step"
      ],
      "p-plan:isStepOfPlan": "hartis:cvi-workflow",
      "label": "Compute slope vulnerability score per transect",
      "processType": "https://w3id.org/ogc/ospd/activity-type/GA021",
      "sourceCode": "steps/compute_slope.py"
    },
    {
      "id": "hartis:cvi-workflow/step/compute-erosion",
      "provType": "Entity",
      "entityType": [
        "prov:Plan",
        "p-plan:Step"
      ],
      "p-plan:isStepOfPlan": "hartis:cvi-workflow",
      "label": "Compute erosion vulnerability score per transect",
      "processType": "https://w3id.org/ogc/ospd/activity-type/cvi-erosion-data-integration",
      "sourceCode": "steps/compute_erosion.py"
    },
    {
      "id": "hartis:cvi-workflow/step/compute-elevation",
      "provType": "Entity",
      "entityType": [
        "prov:Plan",
        "p-plan:Step"
      ],
      "p-plan:isStepOfPlan": "hartis:cvi-workflow",
      "label": "Compute coastal elevation vulnerability score per transect",
      "processType": "https://w3id.org/ogc/ospd/activity-type/cvi-elevation-analysis",
      "sourceCode": "steps/compute_elevation.py"
    },
    {
      "id": "hartis:cvi-workflow/step/compute-cvi",
      "provType": "Entity",
      "entityType": [
        "prov:Plan",
        "p-plan:Step"
      ],
      "p-plan:isStepOfPlan": "hartis:cvi-workflow",
      "label": "Compute final Coastal Vulnerability Index classification",
      "processType": "https://w3id.org/ogc/ospd/activity-type/cvi-vulnerability-index-scoring",
      "sourceCode": "steps/compute_cvi.py"
    }
  ],
  "runtime": {
    "id": "hartis:cvi-run-example-001/runtime",
    "provType": "Activity",
    "activityType": "acttype:WorkflowRun",
    "label": "Illustrative CVI workflow execution",
    "qualifiedAssociation": {
      "provType": "Association",
      "agent": "hartis:cvi-workflow/container/cvi-workflow-latest",
      "hadPlan": "hartis:cvi-workflow"
    },
    "used": [
      "hartis:cvi-run-example-001/entity/cvi-scoring-config",
      "hartis:cvi-run-example-001/entity/med-coastal-aois",
      "hartis:cvi-run-example-001/entity/nominatim-response",
      "hartis:cvi-run-example-001/entity/overpass-coastline-response",
      "hartis:cvi-run-example-001/entity/esa-worldcover-2021",
      "hartis:cvi-run-example-001/entity/copernicus-dem",
      "hartis:cvi-run-example-001/entity/deltares-chw-erosion-wfs"
    ],
    "generated": "hartis:cvi-run-example-001/entity/transects-with-cvi-equal",
    "wasAssociatedWith": [
      {
        "id": "hartis:cvi-workflow/container/cvi-workflow-latest",
        "provType": "Agent",
        "agentType": [
          "prov:SoftwareAgent",
          "acttype:WorkflowRunner"
        ],
        "label": "CVI workflow container (ghcr.io/hartis-org/cvi-workflow:latest)"
      }
    ],
    "activities": [
      {
        "id": "hartis:cvi-run-example-001/activity/setup-env",
        "provType": "Activity",
        "activityType": "https://w3id.org/ogc/ospd/activity-type/cvi-configuration-validation",
        "plan": "hartis:cvi-workflow/step/setup-env",
        "used": [
          "hartis:cvi-run-example-001/entity/cvi-scoring-config"
        ],
        "generated": [
          "hartis:cvi-run-example-001/entity/validated-config"
        ],
        "qualifiedUsage": [
          {
            "entity": "hartis:cvi-run-example-001/entity/cvi-scoring-config",
            "hadRole": "hartis:role/workflowConfiguration"
          }
        ],
        "wasAssociatedWith": [
          "hartis:cvi-workflow/software/setup-env-py",
          "hartis:cvi-workflow/container/cvi-workflow-latest"
        ],
        "parameters": {
          "outputDirectory": "output_data",
          "expectedConfigKeys": [
            "weights"
          ]
        }
      },
      {
        "id": "hartis:cvi-run-example-001/activity/extract-coastline",
        "provType": "Activity",
        "activityType": "https://w3id.org/ogc/ospd/activity-type/cvi-coastline-extraction",
        "plan": "hartis:cvi-workflow/step/extract-coastline",
        "used": [
          "hartis:cvi-run-example-001/entity/med-coastal-aois",
          "hartis:cvi-run-example-001/entity/nominatim-response",
          "hartis:cvi-run-example-001/entity/overpass-coastline-response"
        ],
        "generated": [
          "hartis:cvi-run-example-001/entity/coastline-gpkg"
        ],
        "qualifiedUsage": [
          {
            "entity": "hartis:cvi-run-example-001/entity/med-coastal-aois",
            "hadRole": "hartis:role/aoiCandidateSource"
          },
          {
            "entity": "hartis:cvi-run-example-001/entity/nominatim-response",
            "hadRole": "hartis:role/aoiGeocodingResponse"
          },
          {
            "entity": "hartis:cvi-run-example-001/entity/overpass-coastline-response",
            "hadRole": "hartis:role/sourceCoastlineFeatures"
          }
        ],
        "wasAssociatedWith": [
          "hartis:cvi-workflow/software/extract-coastline-py",
          "hartis:cvi-workflow/container/cvi-workflow-latest"
        ],
        "wasInformedBy": [
          "hartis:cvi-run-example-001/activity/setup-env"
        ],
        "parameters": {
          "osmFilter": "natural=coastline",
          "maxAoiAttempts": 5,
          "outputFormat": "GeoPackage"
        }
      },
      {
        "id": "hartis:cvi-run-example-001/activity/generate-transects",
        "provType": "Activity",
        "activityType": "https://w3id.org/ogc/ospd/activity-type/cvi-transect-generation",
        "plan": "hartis:cvi-workflow/step/generate-transects",
        "used": [
          "hartis:cvi-run-example-001/entity/coastline-gpkg"
        ],
        "generated": [
          "hartis:cvi-run-example-001/entity/transects-geojson"
        ],
        "qualifiedUsage": [
          {
            "entity": "hartis:cvi-run-example-001/entity/coastline-gpkg",
            "hadRole": "hartis:role/sourceCoastline"
          }
        ],
        "wasAssociatedWith": [
          "hartis:cvi-workflow/software/generate-transects-py",
          "hartis:cvi-workflow/container/cvi-workflow-latest"
        ],
        "wasInformedBy": [
          "hartis:cvi-run-example-001/activity/extract-coastline"
        ],
        "parameters": {
          "spacingMeters": 50,
          "transectLengthMeters": 400,
          "maxProcessedCoastlineMeters": 15000,
          "processingCrs": "EPSG:3857",
          "outputCrs": "EPSG:4326"
        }
      },
      {
        "id": "hartis:cvi-run-example-001/activity/compute-landcover",
        "provType": "Activity",
        "activityType": "https://w3id.org/ogc/ospd/activity-type/cvi-land-cover-analysis",
        "plan": "hartis:cvi-workflow/step/compute-landcover",
        "used": [
          "hartis:cvi-run-example-001/entity/transects-geojson",
          "hartis:cvi-run-example-001/entity/validated-config",
          "hartis:cvi-run-example-001/entity/esa-worldcover-2021"
        ],
        "generated": [
          "hartis:cvi-run-example-001/entity/transects-with-land-cover"
        ],
        "qualifiedUsage": [
          {
            "entity": "hartis:cvi-run-example-001/entity/transects-geojson",
            "hadRole": "hartis:role/analysisUnits"
          },
          {
            "entity": "hartis:cvi-run-example-001/entity/validated-config",
            "hadRole": "hartis:role/classificationConfiguration"
          },
          {
            "entity": "hartis:cvi-run-example-001/entity/esa-worldcover-2021",
            "hadRole": "hartis:role/sourceLandCoverRaster"
          }
        ],
        "wasAssociatedWith": [
          "hartis:cvi-workflow/software/compute-landcover-py",
          "hartis:cvi-workflow/container/cvi-workflow-latest"
        ],
        "wasInformedBy": [
          "hartis:cvi-run-example-001/activity/generate-transects"
        ],
        "parameters": {
          "derivedMeasure": "dominant land-cover class and CVI score"
        }
      },
      {
        "id": "hartis:cvi-run-example-001/activity/compute-slope",
        "provType": "Activity",
        "activityType": "https://w3id.org/ogc/ospd/activity-type/GA021",
        "plan": "hartis:cvi-workflow/step/compute-slope",
        "used": [
          "hartis:cvi-run-example-001/entity/transects-geojson",
          "hartis:cvi-run-example-001/entity/validated-config",
          "hartis:cvi-run-example-001/entity/copernicus-dem"
        ],
        "generated": [
          "hartis:cvi-run-example-001/entity/transects-with-slope"
        ],
        "qualifiedUsage": [
          {
            "entity": "hartis:cvi-run-example-001/entity/transects-geojson",
            "hadRole": "hartis:role/analysisUnits"
          },
          {
            "entity": "hartis:cvi-run-example-001/entity/validated-config",
            "hadRole": "hartis:role/classificationConfiguration"
          },
          {
            "entity": "hartis:cvi-run-example-001/entity/copernicus-dem",
            "hadRole": "hartis:role/sourceElevationRaster"
          }
        ],
        "wasAssociatedWith": [
          "hartis:cvi-workflow/software/compute-slope-py",
          "hartis:cvi-workflow/container/cvi-workflow-latest"
        ],
        "wasInformedBy": [
          "hartis:cvi-run-example-001/activity/generate-transects"
        ],
        "parameters": {
          "processingCrs": "EPSG:3035",
          "derivedMeasure": "slope percent"
        }
      },
      {
        "id": "hartis:cvi-run-example-001/activity/compute-erosion",
        "provType": "Activity",
        "activityType": "https://w3id.org/ogc/ospd/activity-type/cvi-erosion-data-integration",
        "plan": "hartis:cvi-workflow/step/compute-erosion",
        "used": [
          "hartis:cvi-run-example-001/entity/transects-geojson",
          "hartis:cvi-run-example-001/entity/validated-config",
          "hartis:cvi-run-example-001/entity/deltares-chw-erosion-wfs"
        ],
        "generated": [
          "hartis:cvi-run-example-001/entity/transects-with-erosion"
        ],
        "qualifiedUsage": [
          {
            "entity": "hartis:cvi-run-example-001/entity/transects-geojson",
            "hadRole": "hartis:role/analysisUnits"
          },
          {
            "entity": "hartis:cvi-run-example-001/entity/validated-config",
            "hadRole": "hartis:role/classificationConfiguration"
          },
          {
            "entity": "hartis:cvi-run-example-001/entity/deltares-chw-erosion-wfs",
            "hadRole": "hartis:role/sourceErosionClasses"
          }
        ],
        "wasAssociatedWith": [
          "hartis:cvi-workflow/software/compute-erosion-py",
          "hartis:cvi-workflow/container/cvi-workflow-latest"
        ],
        "wasInformedBy": [
          "hartis:cvi-run-example-001/activity/generate-transects"
        ],
        "parameters": {
          "derivedMeasure": "erosion class and CVI score",
          "rescale": {
            "1": 1,
            "2": 3,
            "3": 5
          }
        }
      },
      {
        "id": "hartis:cvi-run-example-001/activity/compute-elevation",
        "provType": "Activity",
        "activityType": "https://w3id.org/ogc/ospd/activity-type/cvi-elevation-analysis",
        "plan": "hartis:cvi-workflow/step/compute-elevation",
        "used": [
          "hartis:cvi-run-example-001/entity/transects-geojson",
          "hartis:cvi-run-example-001/entity/validated-config",
          "hartis:cvi-run-example-001/entity/copernicus-dem"
        ],
        "generated": [
          "hartis:cvi-run-example-001/entity/transects-with-elevation"
        ],
        "qualifiedUsage": [
          {
            "entity": "hartis:cvi-run-example-001/entity/transects-geojson",
            "hadRole": "hartis:role/analysisUnits"
          },
          {
            "entity": "hartis:cvi-run-example-001/entity/validated-config",
            "hadRole": "hartis:role/classificationConfiguration"
          },
          {
            "entity": "hartis:cvi-run-example-001/entity/copernicus-dem",
            "hadRole": "hartis:role/sourceElevationRaster"
          }
        ],
        "wasAssociatedWith": [
          "hartis:cvi-workflow/software/compute-elevation-py",
          "hartis:cvi-workflow/container/cvi-workflow-latest"
        ],
        "wasInformedBy": [
          "hartis:cvi-run-example-001/activity/generate-transects"
        ],
        "parameters": {
          "derivedMeasure": "maximum elevation per transect"
        }
      },
      {
        "id": "hartis:cvi-run-example-001/activity/compute-cvi",
        "provType": "Activity",
        "activityType": "https://w3id.org/ogc/ospd/activity-type/cvi-vulnerability-index-scoring",
        "plan": "hartis:cvi-workflow/step/compute-cvi",
        "used": [
          "hartis:cvi-run-example-001/entity/transects-with-land-cover",
          "hartis:cvi-run-example-001/entity/transects-with-slope",
          "hartis:cvi-run-example-001/entity/transects-with-erosion",
          "hartis:cvi-run-example-001/entity/transects-with-elevation",
          "hartis:cvi-run-example-001/entity/validated-config"
        ],
        "generated": [
          "hartis:cvi-run-example-001/entity/transects-with-cvi-equal"
        ],
        "qualifiedUsage": [
          {
            "entity": "hartis:cvi-run-example-001/entity/transects-with-land-cover",
            "hadRole": "hartis:role/landCoverScore"
          },
          {
            "entity": "hartis:cvi-run-example-001/entity/transects-with-slope",
            "hadRole": "hartis:role/slopeScore"
          },
          {
            "entity": "hartis:cvi-run-example-001/entity/transects-with-erosion",
            "hadRole": "hartis:role/erosionScore"
          },
          {
            "entity": "hartis:cvi-run-example-001/entity/transects-with-elevation",
            "hadRole": "hartis:role/elevationScore"
          },
          {
            "entity": "hartis:cvi-run-example-001/entity/validated-config",
            "hadRole": "hartis:role/classificationConfiguration"
          }
        ],
        "wasAssociatedWith": [
          "hartis:cvi-workflow/software/compute-cvi-py",
          "hartis:cvi-workflow/container/cvi-workflow-latest"
        ],
        "wasInformedBy": [
          "hartis:cvi-run-example-001/activity/compute-landcover",
          "hartis:cvi-run-example-001/activity/compute-slope",
          "hartis:cvi-run-example-001/activity/compute-erosion",
          "hartis:cvi-run-example-001/activity/compute-elevation"
        ],
        "parameters": {
          "indexMethod": "equal geometric CVI",
          "formula": "sqrt(product(scores) / number_of_scores)"
        }
      }
    ]
  },
  "entities": [
    {
      "id": "hartis:cvi-run-example-001/entity/cvi-scoring-config",
      "provType": "Entity",
      "label": "CVI scoring configuration",
      "path": "config/cvi_scoring_simple.json"
    },
    {
      "id": "hartis:cvi-run-example-001/entity/validated-config",
      "provType": "Entity",
      "label": "Validated CVI configuration",
      "path": "output_data/config_validated.json",
      "wasGeneratedBy": "hartis:cvi-run-example-001/activity/setup-env"
    },
    {
      "id": "hartis:cvi-run-example-001/entity/med-coastal-aois",
      "provType": "Entity",
      "label": "Mediterranean coastal AOI candidates",
      "format": "text/csv",
      "path": "input_data/med_coastal_aois.csv"
    },
    {
      "id": "hartis:cvi-run-example-001/entity/nominatim-response",
      "provType": "Entity",
      "label": "Nominatim AOI geocoding response",
      "source": "OpenStreetMap Nominatim"
    },
    {
      "id": "hartis:cvi-run-example-001/entity/overpass-coastline-response",
      "provType": "Entity",
      "label": "Overpass coastline feature response",
      "source": "OpenStreetMap Overpass API"
    },
    {
      "id": "hartis:cvi-run-example-001/entity/coastline-gpkg",
      "provType": "Entity",
      "entityType": "ospd:VectorDataset",
      "label": "Extracted coastline geometry",
      "format": "application/geopackage+sqlite3",
      "path": "output_data/coastline.gpkg",
      "wasGeneratedBy": "hartis:cvi-run-example-001/activity/extract-coastline"
    },
    {
      "id": "hartis:cvi-run-example-001/entity/transects-geojson",
      "provType": "Entity",
      "entityType": "ospd:VectorDataset",
      "label": "Generated CVI transects",
      "format": "application/geo+json",
      "path": "output_data/transects.geojson",
      "wasGeneratedBy": "hartis:cvi-run-example-001/activity/generate-transects"
    },
    {
      "id": "hartis:cvi-run-example-001/entity/esa-worldcover-2021",
      "provType": "Entity",
      "label": "ESA WorldCover 2021 source",
      "source": "Copernicus Dataspace"
    },
    {
      "id": "hartis:cvi-run-example-001/entity/copernicus-dem",
      "provType": "Entity",
      "label": "Copernicus DEM source",
      "source": "Copernicus Dataspace"
    },
    {
      "id": "hartis:cvi-run-example-001/entity/deltares-chw-erosion-wfs",
      "provType": "Entity",
      "label": "Deltares Coastal Hazard Wheel erosion response",
      "source": "Deltares WFS"
    },
    {
      "id": "hartis:cvi-run-example-001/entity/transects-with-land-cover",
      "provType": "Entity",
      "entityType": "ospd:VectorDataset",
      "label": "Transects with land-cover scores",
      "path": "output_data/transects_with_land_cover.geojson",
      "wasGeneratedBy": "hartis:cvi-run-example-001/activity/compute-landcover"
    },
    {
      "id": "hartis:cvi-run-example-001/entity/transects-with-slope",
      "provType": "Entity",
      "entityType": "ospd:VectorDataset",
      "label": "Transects with slope scores",
      "path": "output_data/transects_with_slope.geojson",
      "wasGeneratedBy": "hartis:cvi-run-example-001/activity/compute-slope"
    },
    {
      "id": "hartis:cvi-run-example-001/entity/transects-with-erosion",
      "provType": "Entity",
      "entityType": "ospd:VectorDataset",
      "label": "Transects with erosion scores",
      "path": "output_data/transects_with_erosion.geojson",
      "wasGeneratedBy": "hartis:cvi-run-example-001/activity/compute-erosion"
    },
    {
      "id": "hartis:cvi-run-example-001/entity/transects-with-elevation",
      "provType": "Entity",
      "entityType": "ospd:VectorDataset",
      "label": "Transects with elevation scores",
      "path": "output_data/transects_with_elevation.geojson",
      "wasGeneratedBy": "hartis:cvi-run-example-001/activity/compute-elevation"
    },
    {
      "id": "hartis:cvi-run-example-001/entity/transects-with-cvi-equal",
      "provType": "Entity",
      "entityType": "ospd:VectorDataset",
      "label": "Final CVI classification",
      "path": "output_data/transects_with_cvi_equal.geojson",
      "wasGeneratedBy": "hartis:cvi-run-example-001/activity/compute-cvi"
    }
  ],
  "notes": [
    "This is a normalized HARTIS workflow skeleton, not a final OSPD serialization.",
    "The runtime activities are part of the run (dcterms:isPartOf) and correspond to the steps of the workflow plan (p-plan:correspondsToStep).",
    "External data sources are represented as entities; the exact representation of service calls remains open.",
    "All processType URIs are provisional and are not official Register identifiers.",
    "Credentials are intentionally not represented as values."
  ]
}
```

#### ttl
```ttl
@prefix acttype: <https://w3id.org/ogc/rim/activity-type/> .
@prefix dcterms: <http://purl.org/dc/terms/> .
@prefix hartis: <https://hartis.org/ospd2026/> .
@prefix ospd: <https://www.opengis.net/def/ospd/2026/> .
@prefix p-plan: <http://purl.org/net/p-plan#> .
@prefix prov: <http://www.w3.org/ns/prov#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .

hartis:cvi-run-example-001 a prov:Bundle,
        prov:Entity ;
    rdfs:label "HARTIS CVI workflow design-time and runtime provenance skeleton" ;
    dcterms:hasPart <https://hartis.org/ospd2026/cvi-run-example-001/runtime> ;
    prov:type prov:Bundle ;
    hartis:workflowDefinition hartis:cvi-workflow .

<https://hartis.org/ospd2026/cvi-run-example-001/activity/compute-cvi> a prov:Activity ;
    dcterms:isPartOf <https://hartis.org/ospd2026/cvi-run-example-001/runtime> ;
    p-plan:correspondsToStep <https://hartis.org/ospd2026/cvi-workflow/step/compute-cvi> ;
    prov:generated <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-cvi-equal> ;
    prov:qualifiedUsage [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-slope> ;
            prov:hadRole <https://hartis.org/ospd2026/role/slopeScore> ],
        [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-land-cover> ;
            prov:hadRole <https://hartis.org/ospd2026/role/landCoverScore> ],
        [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/validated-config> ;
            prov:hadRole <https://hartis.org/ospd2026/role/classificationConfiguration> ],
        [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-erosion> ;
            prov:hadRole <https://hartis.org/ospd2026/role/erosionScore> ],
        [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-elevation> ;
            prov:hadRole <https://hartis.org/ospd2026/role/elevationScore> ] ;
    prov:type <https://w3id.org/ogc/ospd/activity-type/cvi-vulnerability-index-scoring> ;
    prov:used <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-elevation>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-erosion>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-land-cover>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-slope>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/validated-config> ;
    prov:wasAssociatedWith <https://hartis.org/ospd2026/cvi-workflow/container/cvi-workflow-latest>,
        <https://hartis.org/ospd2026/cvi-workflow/software/compute-cvi-py> ;
    prov:wasInformedBy <https://hartis.org/ospd2026/cvi-run-example-001/activity/compute-elevation>,
        <https://hartis.org/ospd2026/cvi-run-example-001/activity/compute-erosion>,
        <https://hartis.org/ospd2026/cvi-run-example-001/activity/compute-landcover>,
        <https://hartis.org/ospd2026/cvi-run-example-001/activity/compute-slope> .

<https://hartis.org/ospd2026/cvi-workflow/step/compute-cvi> a prov:Entity,
        prov:Plan ;
    rdfs:label "Compute final Coastal Vulnerability Index classification" ;
    p-plan:isStepOfPlan hartis:cvi-workflow ;
    prov:type p-plan:Step,
        prov:Plan .

<https://hartis.org/ospd2026/cvi-workflow/step/compute-elevation> a prov:Entity,
        prov:Plan ;
    rdfs:label "Compute coastal elevation vulnerability score per transect" ;
    p-plan:isStepOfPlan hartis:cvi-workflow ;
    prov:type p-plan:Step,
        prov:Plan .

<https://hartis.org/ospd2026/cvi-workflow/step/compute-erosion> a prov:Entity,
        prov:Plan ;
    rdfs:label "Compute erosion vulnerability score per transect" ;
    p-plan:isStepOfPlan hartis:cvi-workflow ;
    prov:type p-plan:Step,
        prov:Plan .

<https://hartis.org/ospd2026/cvi-workflow/step/compute-landcover> a prov:Entity,
        prov:Plan ;
    rdfs:label "Compute land-cover vulnerability score per transect" ;
    p-plan:isStepOfPlan hartis:cvi-workflow ;
    prov:type p-plan:Step,
        prov:Plan .

<https://hartis.org/ospd2026/cvi-workflow/step/compute-slope> a prov:Entity,
        prov:Plan ;
    rdfs:label "Compute slope vulnerability score per transect" ;
    p-plan:isStepOfPlan hartis:cvi-workflow ;
    prov:type p-plan:Step,
        prov:Plan .

<https://hartis.org/ospd2026/cvi-workflow/step/extract-coastline> a prov:Entity,
        prov:Plan ;
    rdfs:label "Extract coastline geometry for selected AOI" ;
    p-plan:isStepOfPlan hartis:cvi-workflow ;
    prov:type p-plan:Step,
        prov:Plan .

<https://hartis.org/ospd2026/cvi-workflow/step/generate-transects> a prov:Entity,
        prov:Plan ;
    rdfs:label "Generate cross-shore transects from coastline" ;
    p-plan:isStepOfPlan hartis:cvi-workflow ;
    prov:type p-plan:Step,
        prov:Plan .

<https://hartis.org/ospd2026/cvi-workflow/step/setup-env> a prov:Entity,
        prov:Plan ;
    rdfs:label "Validate CVI configuration and initialize output workspace" ;
    p-plan:isStepOfPlan hartis:cvi-workflow ;
    prov:type p-plan:Step,
        prov:Plan .

<https://hartis.org/ospd2026/cvi-run-example-001/activity/compute-elevation> a prov:Activity ;
    dcterms:isPartOf <https://hartis.org/ospd2026/cvi-run-example-001/runtime> ;
    p-plan:correspondsToStep <https://hartis.org/ospd2026/cvi-workflow/step/compute-elevation> ;
    prov:generated <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-elevation> ;
    prov:qualifiedUsage [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-geojson> ;
            prov:hadRole <https://hartis.org/ospd2026/role/analysisUnits> ],
        [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/validated-config> ;
            prov:hadRole <https://hartis.org/ospd2026/role/classificationConfiguration> ],
        [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/copernicus-dem> ;
            prov:hadRole <https://hartis.org/ospd2026/role/sourceElevationRaster> ] ;
    prov:type <https://w3id.org/ogc/ospd/activity-type/cvi-elevation-analysis> ;
    prov:used <https://hartis.org/ospd2026/cvi-run-example-001/entity/copernicus-dem>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-geojson>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/validated-config> ;
    prov:wasAssociatedWith <https://hartis.org/ospd2026/cvi-workflow/container/cvi-workflow-latest>,
        <https://hartis.org/ospd2026/cvi-workflow/software/compute-elevation-py> ;
    prov:wasInformedBy <https://hartis.org/ospd2026/cvi-run-example-001/activity/generate-transects> .

<https://hartis.org/ospd2026/cvi-run-example-001/activity/compute-erosion> a prov:Activity ;
    dcterms:isPartOf <https://hartis.org/ospd2026/cvi-run-example-001/runtime> ;
    p-plan:correspondsToStep <https://hartis.org/ospd2026/cvi-workflow/step/compute-erosion> ;
    prov:generated <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-erosion> ;
    prov:qualifiedUsage [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/validated-config> ;
            prov:hadRole <https://hartis.org/ospd2026/role/classificationConfiguration> ],
        [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-geojson> ;
            prov:hadRole <https://hartis.org/ospd2026/role/analysisUnits> ],
        [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/deltares-chw-erosion-wfs> ;
            prov:hadRole <https://hartis.org/ospd2026/role/sourceErosionClasses> ] ;
    prov:type <https://w3id.org/ogc/ospd/activity-type/cvi-erosion-data-integration> ;
    prov:used <https://hartis.org/ospd2026/cvi-run-example-001/entity/deltares-chw-erosion-wfs>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-geojson>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/validated-config> ;
    prov:wasAssociatedWith <https://hartis.org/ospd2026/cvi-workflow/container/cvi-workflow-latest>,
        <https://hartis.org/ospd2026/cvi-workflow/software/compute-erosion-py> ;
    prov:wasInformedBy <https://hartis.org/ospd2026/cvi-run-example-001/activity/generate-transects> .

<https://hartis.org/ospd2026/cvi-run-example-001/activity/compute-landcover> a prov:Activity ;
    dcterms:isPartOf <https://hartis.org/ospd2026/cvi-run-example-001/runtime> ;
    p-plan:correspondsToStep <https://hartis.org/ospd2026/cvi-workflow/step/compute-landcover> ;
    prov:generated <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-land-cover> ;
    prov:qualifiedUsage [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-geojson> ;
            prov:hadRole <https://hartis.org/ospd2026/role/analysisUnits> ],
        [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/esa-worldcover-2021> ;
            prov:hadRole <https://hartis.org/ospd2026/role/sourceLandCoverRaster> ],
        [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/validated-config> ;
            prov:hadRole <https://hartis.org/ospd2026/role/classificationConfiguration> ] ;
    prov:type <https://w3id.org/ogc/ospd/activity-type/cvi-land-cover-analysis> ;
    prov:used <https://hartis.org/ospd2026/cvi-run-example-001/entity/esa-worldcover-2021>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-geojson>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/validated-config> ;
    prov:wasAssociatedWith <https://hartis.org/ospd2026/cvi-workflow/container/cvi-workflow-latest>,
        <https://hartis.org/ospd2026/cvi-workflow/software/compute-landcover-py> ;
    prov:wasInformedBy <https://hartis.org/ospd2026/cvi-run-example-001/activity/generate-transects> .

<https://hartis.org/ospd2026/cvi-run-example-001/activity/compute-slope> a prov:Activity ;
    dcterms:isPartOf <https://hartis.org/ospd2026/cvi-run-example-001/runtime> ;
    p-plan:correspondsToStep <https://hartis.org/ospd2026/cvi-workflow/step/compute-slope> ;
    prov:generated <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-slope> ;
    prov:qualifiedUsage [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/validated-config> ;
            prov:hadRole <https://hartis.org/ospd2026/role/classificationConfiguration> ],
        [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-geojson> ;
            prov:hadRole <https://hartis.org/ospd2026/role/analysisUnits> ],
        [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/copernicus-dem> ;
            prov:hadRole <https://hartis.org/ospd2026/role/sourceElevationRaster> ] ;
    prov:type <https://w3id.org/ogc/ospd/activity-type/GA021> ;
    prov:used <https://hartis.org/ospd2026/cvi-run-example-001/entity/copernicus-dem>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-geojson>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/validated-config> ;
    prov:wasAssociatedWith <https://hartis.org/ospd2026/cvi-workflow/container/cvi-workflow-latest>,
        <https://hartis.org/ospd2026/cvi-workflow/software/compute-slope-py> ;
    prov:wasInformedBy <https://hartis.org/ospd2026/cvi-run-example-001/activity/generate-transects> .

<https://hartis.org/ospd2026/cvi-run-example-001/activity/extract-coastline> a prov:Activity ;
    dcterms:isPartOf <https://hartis.org/ospd2026/cvi-run-example-001/runtime> ;
    p-plan:correspondsToStep <https://hartis.org/ospd2026/cvi-workflow/step/extract-coastline> ;
    prov:generated <https://hartis.org/ospd2026/cvi-run-example-001/entity/coastline-gpkg> ;
    prov:qualifiedUsage [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/nominatim-response> ;
            prov:hadRole <https://hartis.org/ospd2026/role/aoiGeocodingResponse> ],
        [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/med-coastal-aois> ;
            prov:hadRole <https://hartis.org/ospd2026/role/aoiCandidateSource> ],
        [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/overpass-coastline-response> ;
            prov:hadRole <https://hartis.org/ospd2026/role/sourceCoastlineFeatures> ] ;
    prov:type <https://w3id.org/ogc/ospd/activity-type/cvi-coastline-extraction> ;
    prov:used <https://hartis.org/ospd2026/cvi-run-example-001/entity/med-coastal-aois>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/nominatim-response>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/overpass-coastline-response> ;
    prov:wasAssociatedWith <https://hartis.org/ospd2026/cvi-workflow/container/cvi-workflow-latest>,
        <https://hartis.org/ospd2026/cvi-workflow/software/extract-coastline-py> ;
    prov:wasInformedBy <https://hartis.org/ospd2026/cvi-run-example-001/activity/setup-env> .

<https://hartis.org/ospd2026/cvi-run-example-001/activity/setup-env> a prov:Activity ;
    dcterms:isPartOf <https://hartis.org/ospd2026/cvi-run-example-001/runtime> ;
    p-plan:correspondsToStep <https://hartis.org/ospd2026/cvi-workflow/step/setup-env> ;
    prov:generated <https://hartis.org/ospd2026/cvi-run-example-001/entity/validated-config> ;
    prov:qualifiedUsage [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/cvi-scoring-config> ;
            prov:hadRole <https://hartis.org/ospd2026/role/workflowConfiguration> ] ;
    prov:type <https://w3id.org/ogc/ospd/activity-type/cvi-configuration-validation> ;
    prov:used <https://hartis.org/ospd2026/cvi-run-example-001/entity/cvi-scoring-config> ;
    prov:wasAssociatedWith <https://hartis.org/ospd2026/cvi-workflow/container/cvi-workflow-latest>,
        <https://hartis.org/ospd2026/cvi-workflow/software/setup-env-py> .

<https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-cvi-equal> a prov:Entity ;
    rdfs:label "Final CVI classification" ;
    prov:type ospd:VectorDataset ;
    prov:wasGeneratedBy <https://hartis.org/ospd2026/cvi-run-example-001/activity/compute-cvi> .

<https://hartis.org/ospd2026/cvi-run-example-001/entity/coastline-gpkg> a prov:Entity ;
    rdfs:label "Extracted coastline geometry" ;
    prov:type ospd:VectorDataset ;
    prov:wasGeneratedBy <https://hartis.org/ospd2026/cvi-run-example-001/activity/extract-coastline> .

<https://hartis.org/ospd2026/cvi-run-example-001/entity/cvi-scoring-config> a prov:Entity ;
    rdfs:label "CVI scoring configuration" .

<https://hartis.org/ospd2026/cvi-run-example-001/entity/deltares-chw-erosion-wfs> a prov:Entity ;
    rdfs:label "Deltares Coastal Hazard Wheel erosion response" .

<https://hartis.org/ospd2026/cvi-run-example-001/entity/esa-worldcover-2021> a prov:Entity ;
    rdfs:label "ESA WorldCover 2021 source" .

<https://hartis.org/ospd2026/cvi-run-example-001/entity/med-coastal-aois> a prov:Entity ;
    rdfs:label "Mediterranean coastal AOI candidates" .

<https://hartis.org/ospd2026/cvi-run-example-001/entity/nominatim-response> a prov:Entity ;
    rdfs:label "Nominatim AOI geocoding response" .

<https://hartis.org/ospd2026/cvi-run-example-001/entity/overpass-coastline-response> a prov:Entity ;
    rdfs:label "Overpass coastline feature response" .

<https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-elevation> a prov:Entity ;
    rdfs:label "Transects with elevation scores" ;
    prov:type ospd:VectorDataset ;
    prov:wasGeneratedBy <https://hartis.org/ospd2026/cvi-run-example-001/activity/compute-elevation> .

<https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-erosion> a prov:Entity ;
    rdfs:label "Transects with erosion scores" ;
    prov:type ospd:VectorDataset ;
    prov:wasGeneratedBy <https://hartis.org/ospd2026/cvi-run-example-001/activity/compute-erosion> .

<https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-land-cover> a prov:Entity ;
    rdfs:label "Transects with land-cover scores" ;
    prov:type ospd:VectorDataset ;
    prov:wasGeneratedBy <https://hartis.org/ospd2026/cvi-run-example-001/activity/compute-landcover> .

<https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-slope> a prov:Entity ;
    rdfs:label "Transects with slope scores" ;
    prov:type ospd:VectorDataset ;
    prov:wasGeneratedBy <https://hartis.org/ospd2026/cvi-run-example-001/activity/compute-slope> .

<https://hartis.org/ospd2026/cvi-run-example-001/activity/generate-transects> a prov:Activity ;
    dcterms:isPartOf <https://hartis.org/ospd2026/cvi-run-example-001/runtime> ;
    p-plan:correspondsToStep <https://hartis.org/ospd2026/cvi-workflow/step/generate-transects> ;
    prov:generated <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-geojson> ;
    prov:qualifiedUsage [ prov:entity <https://hartis.org/ospd2026/cvi-run-example-001/entity/coastline-gpkg> ;
            prov:hadRole <https://hartis.org/ospd2026/role/sourceCoastline> ] ;
    prov:type <https://w3id.org/ogc/ospd/activity-type/cvi-transect-generation> ;
    prov:used <https://hartis.org/ospd2026/cvi-run-example-001/entity/coastline-gpkg> ;
    prov:wasAssociatedWith <https://hartis.org/ospd2026/cvi-workflow/container/cvi-workflow-latest>,
        <https://hartis.org/ospd2026/cvi-workflow/software/generate-transects-py> ;
    prov:wasInformedBy <https://hartis.org/ospd2026/cvi-run-example-001/activity/extract-coastline> .

<https://hartis.org/ospd2026/cvi-run-example-001/entity/copernicus-dem> a prov:Entity ;
    rdfs:label "Copernicus DEM source" .

<https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-geojson> a prov:Entity ;
    rdfs:label "Generated CVI transects" ;
    prov:type ospd:VectorDataset ;
    prov:wasGeneratedBy <https://hartis.org/ospd2026/cvi-run-example-001/activity/generate-transects> .

<https://hartis.org/ospd2026/cvi-run-example-001/runtime> a prov:Activity,
        acttype:WorkflowRun ;
    rdfs:label "Illustrative CVI workflow execution" ;
    prov:generated <https://hartis.org/ospd2026/cvi-run-example-001/entity/transects-with-cvi-equal> ;
    prov:qualifiedAssociation [ a prov:Association ;
            prov:agent <https://hartis.org/ospd2026/cvi-workflow/container/cvi-workflow-latest> ;
            prov:hadPlan hartis:cvi-workflow ] ;
    prov:type acttype:WorkflowRun ;
    prov:used <https://hartis.org/ospd2026/cvi-run-example-001/entity/copernicus-dem>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/cvi-scoring-config>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/deltares-chw-erosion-wfs>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/esa-worldcover-2021>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/med-coastal-aois>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/nominatim-response>,
        <https://hartis.org/ospd2026/cvi-run-example-001/entity/overpass-coastline-response> ;
    prov:wasAssociatedWith <https://hartis.org/ospd2026/cvi-workflow/container/cvi-workflow-latest> .

hartis:cvi-workflow a prov:Entity,
        prov:Plan,
        acttype:WorkflowPlan ;
    rdfs:label "HARTIS Coastal Vulnerability Index workflow" ;
    prov:type p-plan:Plan,
        prov:Plan,
        acttype:WorkflowPlan .

<https://hartis.org/ospd2026/cvi-workflow/container/cvi-workflow-latest> a prov:Agent,
        prov:SoftwareAgent,
        acttype:WorkflowRunner ;
    rdfs:label "CVI workflow container (ghcr.io/hartis-org/cvi-workflow:latest)" ;
    prov:type prov:SoftwareAgent,
        acttype:WorkflowRunner .

<https://hartis.org/ospd2026/cvi-run-example-001/entity/validated-config> a prov:Entity ;
    rdfs:label "Validated CVI configuration" ;
    prov:wasGeneratedBy <https://hartis.org/ospd2026/cvi-run-example-001/activity/setup-env> .


```

## Schema

```yaml
$schema: https://json-schema.org/draft/2020-12/schema
$id: https://github.com/hartis-org/cvi-workflow/tree/ospd2026-d100/ospd2026/building-block/_sources/hartis-provenance/cvi-workflow/schema.yaml
title: HARTIS CVI Workflow Provenance
description: 'HARTIS profile of the Workflow Provenance Graph (bundle form) for the
  complete CVI workflow. PROV structure, identifiers, provType and entityType/activityType
  come from the PROV building blocks; this schema only adds what HARTIS requires:
  a workflow definition, design-time plans with process types, a runtime activity
  whose steps link to their plans, and the entities they use and generate.'
allOf:
- $ref: https://ogcincubator.github.io/bblocks-openscience/build/annotated/osc/prov-profiles/workflow-graph/schema.yaml
- $ref: https://ogcincubator.github.io/bblock-prov-schema/build/annotated/ogc-utils/prov-entity/schema.yaml
type: object
required:
- id
- provType
- entityType
- workflowDefinition
- plans
- runtime
- entities
properties:
  entityType:
    description: The bundle's entityType must include prov:Bundle.
    anyOf:
    - const: prov:Bundle
    - type: array
      contains:
        const: prov:Bundle
  status:
    type: string
  workflowDefinition:
    description: The workflow as a whole, as a PROV Plan.
    allOf:
    - $ref: https://ogcincubator.github.io/bblock-prov-schema/build/annotated/ogc-utils/prov-entity/schema.yaml
    required:
    - id
    - provType
    - entityType
    properties:
      sourceWorkflow:
        type: string
      executionImage:
        type: string
    x-jsonld-id: https://hartis.org/ospd2026/workflowDefinition
    x-jsonld-type: '@id'
  plans:
    description: 'Design-time plans, one per processing step: the p-plan:Steps of
      the workflow definition (p-plan:isStepOfPlan).'
    type: array
    minItems: 1
    items:
      allOf:
      - $ref: https://ogcincubator.github.io/bblock-prov-schema/build/annotated/ogc-utils/prov-entity/schema.yaml
      required:
      - id
      - provType
      - entityType
      - processType
      properties:
        processType:
          description: The process type this plan describes.
          $ref: https://opengeospatial.github.io/bblocks/annotated-schemas/ogc-utils/iri-or-curie/schema.yaml#/$defs/Single
          x-jsonld-id: dct:type
          x-jsonld-type: '@id'
        sourceCode:
          type: string
    x-jsonld-id: '@included'
  runtime:
    description: The workflow execution as a whole (an acttype:WorkflowRun), containing
      the step activities, each dcterms:isPartOf it.
    allOf:
    - $ref: https://ogcincubator.github.io/bblock-prov-schema/build/annotated/ogc-utils/prov-activity/schema.yaml
    required:
    - id
    - provType
    - qualifiedAssociation
    - activities
    properties:
      qualifiedAssociation:
        description: The run follows the workflow definition (prov:hadPlan), executed
          by its workflow runner (prov:agent).
        required:
        - agent
        - hadPlan
      activities:
        type: array
        minItems: 1
        items:
          $ref: '#/$defs/activity'
        x-jsonld-reverse: dcterms:isPartOf
    x-jsonld-id: dcterms:hasPart
    x-jsonld-type: '@id'
  entities:
    description: Data used and generated by the run.
    type: array
    minItems: 1
    items:
      allOf:
      - $ref: https://ogcincubator.github.io/bblock-prov-schema/build/annotated/ogc-utils/prov-entity/schema.yaml
      required:
      - id
      - provType
    x-jsonld-id: '@included'
$defs:
  activity:
    description: 'A runtime step: a Registered Processing Step that names its design-time
      plan and lists its inputs and outputs explicitly.'
    allOf:
    - $ref: https://ogcincubator.github.io/bblocks-openscience/build/annotated/osc/prov-profiles/processing-step/schema.yaml
    required:
    - provType
    - plan
    - used
    - generated
    properties:
      plan:
        description: The step of the workflow plan this activity executes (p-plan:correspondsToStep).
        type: string
        x-jsonld-id: http://purl.org/net/p-plan#correspondsToStep
        x-jsonld-type: '@id'
      used:
        type: array
        minItems: 1
      generated:
        type: array
        minItems: 1
      qualifiedUsage:
        type: array
      wasAssociatedWith:
        type: array
x-jsonld-extra-terms:
  p-plan:isStepOfPlan:
    x-jsonld-type: '@id'
x-jsonld-prefixes:
  hartis: https://hartis.org/ospd2026/
  p-plan: http://purl.org/net/p-plan#
  ospd: https://www.opengis.net/def/ospd/2026/
x-bblocks-metadata:
  itemIdentifier: ogc.osc.prov-profiles.hartis-provenance.cvi-workflow
  register: https://ogcincubator.github.io/bblocks-openscience/build/register.json
  version: 0.1.0
  dateOfLastChange: '2026-11-30'

```

Links to the schema:

* YAML version: [schema.yaml](https://ogcincubator.github.io/bblocks-openscience/build/annotated/osc/prov-profiles/hartis-provenance/cvi-workflow/schema.json)
* JSON version: [schema.json](https://ogcincubator.github.io/bblocks-openscience/build/annotated/osc/prov-profiles/hartis-provenance/cvi-workflow/schema.yaml)


# JSON-LD Context

```jsonld
{
  "@context": {
    "wasInfluencedBy": {
      "@context": {
        "href": {
          "@type": "@id",
          "@id": "oa:hasTarget"
        },
        "rel": {
          "@context": {
            "@base": "http://www.iana.org/assignments/relation/"
          },
          "@id": "http://www.iana.org/assignments/relation",
          "@type": "@id"
        },
        "type": "dct:type",
        "hreflang": "dct:language",
        "title": "rdfs:label",
        "length": "dct:extent"
      },
      "@id": "prov:wasInfluencedBy",
      "@type": "@id"
    },
    "qualifiedInfluence": {
      "@context": {
        "influencer": {
          "@context": {
            "href": {
              "@type": "@id",
              "@id": "oa:hasTarget"
            },
            "rel": {
              "@context": {
                "@base": "http://www.iana.org/assignments/relation/"
              },
              "@id": "http://www.iana.org/assignments/relation",
              "@type": "@id"
            },
            "type": "dct:type",
            "hreflang": "dct:language",
            "title": "rdfs:label",
            "length": "dct:extent"
          },
          "@id": "prov:influencer",
          "@type": "@id"
        },
        "agent": {
          "@context": {
            "href": {
              "@type": "@id",
              "@id": "oa:hasTarget"
            },
            "rel": {
              "@context": {
                "@base": "http://www.iana.org/assignments/relation/"
              },
              "@id": "http://www.iana.org/assignments/relation",
              "@type": "@id"
            },
            "type": "dct:type",
            "hreflang": "dct:language",
            "title": "rdfs:label",
            "length": "dct:extent"
          },
          "@id": "prov:agent",
          "@type": "@id"
        }
      },
      "@id": "prov:qualifiedInfluence",
      "@type": "@id"
    },
    "hadMember": {
      "@id": "prov:hadMember",
      "@type": "@id"
    },
    "id": "@id",
    "provType": "@type",
    "entityType": {
      "@id": "prov:type",
      "@type": "@id"
    },
    "name": "rdfs:label",
    "wasGeneratedBy": {
      "@id": "prov:wasGeneratedBy",
      "@type": "@id"
    },
    "wasAttributedTo": {
      "@context": {
        "href": {
          "@type": "@id",
          "@id": "oa:hasTarget"
        },
        "rel": {
          "@context": {
            "@base": "http://www.iana.org/assignments/relation/"
          },
          "@id": "http://www.iana.org/assignments/relation",
          "@type": "@id"
        },
        "type": "dct:type",
        "hreflang": "dct:language",
        "title": "rdfs:label",
        "length": "dct:extent"
      },
      "@id": "prov:wasAttributedTo",
      "@type": "@id"
    },
    "wasDerivedFrom": {
      "@id": "prov:wasDerivedFrom",
      "@type": "@id"
    },
    "alternateOf": {
      "@id": "prov:alternateOf",
      "@type": "@id"
    },
    "hadPrimarySource": {
      "@id": "prov:hadPrimarySource",
      "@type": "@id"
    },
    "specializationOf": {
      "@id": "prov:specializationOf",
      "@type": "@id"
    },
    "wasInvalidatedBy": {
      "@id": "prov:wasInvalidatedBy",
      "@type": "@id"
    },
    "wasQuotedFrom": {
      "@id": "prov:wasQuotedFrom",
      "@type": "@id"
    },
    "wasRevisionOf": {
      "@id": "prov:wasRevisionOf",
      "@type": "@id"
    },
    "atLocation": {
      "@id": "prov:atLocation",
      "@type": "@id"
    },
    "links": {
      "@context": {
        "href": {
          "@type": "@id",
          "@id": "oa:hasTarget"
        },
        "rel": {
          "@context": {
            "@base": "http://www.iana.org/assignments/relation/"
          },
          "@id": "http://www.iana.org/assignments/relation",
          "@type": "@id"
        },
        "type": "dct:type",
        "hreflang": "dct:language",
        "title": "rdfs:label",
        "length": "dct:extent"
      },
      "@id": "rdfs:seeAlso"
    },
    "generatedAtTime": {
      "@id": "prov:generatedAtTime",
      "@type": "xsd:dateTime"
    },
    "invalidatedAtTime": {
      "@id": "prov:invalidatedAtTime",
      "@type": "xsd:dateTime"
    },
    "value": "prov:value",
    "qualifiedPrimarySource": {
      "@id": "prov:qualifiedPrimarySource",
      "@type": "@id"
    },
    "qualifiedQuotation": {
      "@id": "prov:qualifiedQuotation",
      "@type": "@id"
    },
    "qualifiedRevision": {
      "@id": "prov:qualifiedRevision",
      "@type": "@id"
    },
    "qualifiedGeneration": {
      "@id": "prov:qualifiedGeneration",
      "@type": "@id"
    },
    "qualifiedInvalidation": {
      "@id": "prov:qualifiedInvalidation",
      "@type": "@id"
    },
    "qualifiedDerivation": {
      "@id": "prov:qualifiedDerivation",
      "@type": "@id"
    },
    "qualifiedAttribution": {
      "@id": "prov:qualifiedAttribution",
      "@type": "@id"
    },
    "activityType": {
      "@id": "prov:type",
      "@type": "@id"
    },
    "startedAtTime": {
      "@id": "prov:startedAtTime",
      "@type": "xsd:dateTime"
    },
    "endedAtTime": {
      "@id": "prov:endedAtTime",
      "@type": "xsd:dateTime"
    },
    "wasAssociatedWith": {
      "@context": {
        "href": {
          "@type": "@id",
          "@id": "oa:hasTarget"
        },
        "rel": {
          "@context": {
            "@base": "http://www.iana.org/assignments/relation/"
          },
          "@id": "http://www.iana.org/assignments/relation",
          "@type": "@id"
        },
        "type": "dct:type",
        "hreflang": "dct:language",
        "title": "rdfs:label",
        "length": "dct:extent"
      },
      "@id": "prov:wasAssociatedWith",
      "@type": "@id"
    },
    "wasInformedBy": {
      "@id": "prov:wasInformedBy",
      "@type": "@id"
    },
    "used": {
      "@id": "prov:used",
      "@type": "@id"
    },
    "wasStartedBy": {
      "@id": "prov:wasStartedBy",
      "@type": "@id"
    },
    "wasEndedBy": {
      "@id": "prov:wasEndedBy",
      "@type": "@id"
    },
    "invalidated": {
      "@id": "prov:invalidated",
      "@type": "@id"
    },
    "generated": {
      "@id": "prov:generated",
      "@type": "@id"
    },
    "qualifiedUsage": {
      "@id": "prov:qualifiedUsage",
      "@type": "@id"
    },
    "qualifiedCommunication": {
      "@id": "prov:qualifiedCommunication",
      "@type": "@id"
    },
    "qualifiedStart": {
      "@id": "prov:qualifiedStart",
      "@type": "@id"
    },
    "qualifiedEnd": {
      "@id": "prov:qualifiedEnd",
      "@type": "@id"
    },
    "qualifiedAssociation": {
      "@id": "prov:qualifiedAssociation",
      "@type": "@id"
    },
    "agentType": {
      "@id": "prov:type",
      "@type": "@id"
    },
    "actedOnBehalfOf": {
      "@id": "prov:actedOnBehalfOf",
      "@type": "@id"
    },
    "qualifiedDelegation": {
      "@id": "prov:qualifiedDelegation",
      "@type": "@id"
    },
    "Activity": "prov:Activity",
    "ActivityInfluence": "prov:ActivityInfluence",
    "Agent": "prov:Agent",
    "AgentInfluence": "prov:AgentInfluence",
    "Association": "prov:Association",
    "Attribution": "prov:Attribution",
    "Bundle": "prov:Bundle",
    "Collection": "prov:Collection",
    "Communication": "prov:Communication",
    "Delegation": "prov:Delegation",
    "Derivation": "prov:Derivation",
    "EmptyCollection": "prov:EmptyCollection",
    "End": "prov:End",
    "Entity": "prov:Entity",
    "EntityInfluence": "prov:EntityInfluence",
    "Generation": "prov:Generation",
    "Influence": "prov:Influence",
    "InstantaneousEvent": "prov:InstantaneousEvent",
    "Invalidation": "prov:Invalidation",
    "Location": "prov:Location",
    "Organization": "prov:Organization",
    "Person": "prov:Person",
    "Plan": "prov:Plan",
    "PrimarySource": "prov:PrimarySource",
    "Quotation": "prov:Quotation",
    "Revision": "prov:Revision",
    "Role": "prov:Role",
    "SoftwareAgent": "prov:SoftwareAgent",
    "Start": "prov:Start",
    "Usage": "prov:Usage",
    "ServiceDescription": "prov:ServiceDescription",
    "DirectQueryService": "prov:DirectQueryService",
    "Accept": "prov:Accept",
    "Contribute": "prov:Contribute",
    "Contributor": "prov:Contributor",
    "Copyright": "prov:Copyright",
    "Create": "prov:Create",
    "Creator": "prov:Creator",
    "Modify": "prov:Modify",
    "Publish": "prov:Publish",
    "Publisher": "prov:Publisher",
    "Replace": "prov:Replace",
    "RightsAssignment": "prov:RightsAssignment",
    "RightsHolder": "prov:RightsHolder",
    "Submit": "prov:Submit",
    "Dictionary": "prov:Dictionary",
    "EmptyDictionary": "prov:EmptyDictionary",
    "KeyEntityPair": "prov:KeyEntityPair",
    "Insertion": "prov:Insertion",
    "Removal": "prov:Removal",
    "atTime": {
      "@id": "prov:atTime",
      "@type": "xsd:dateTime"
    },
    "provenanceUriTemplate": "prov:provenanceUriTemplate",
    "pairKey": {
      "@id": "prov:pairKey",
      "@type": "rdfs:Literal"
    },
    "removedKey": {
      "@id": "prov:removedKey",
      "@type": "rdfs:Literal"
    },
    "agent": {
      "@id": "prov:agent",
      "@type": "@id"
    },
    "entity": {
      "@id": "prov:entity",
      "@type": "@id"
    },
    "hadActivity": {
      "@id": "prov:hadActivity",
      "@type": "@id"
    },
    "activity": {
      "@id": "prov:activity",
      "@type": "@id"
    },
    "hadGeneration": {
      "@id": "prov:hadGeneration",
      "@type": "@id"
    },
    "hadPlan": {
      "@id": "prov:hadPlan",
      "@type": "@id"
    },
    "hadRole": {
      "@id": "prov:hadRole",
      "@type": "@id"
    },
    "hadUsage": {
      "@id": "prov:hadUsage",
      "@type": "@id"
    },
    "influenced": {
      "@id": "prov:influenced",
      "@type": "@id"
    },
    "influencer": {
      "@id": "prov:influencer",
      "@type": "@id"
    },
    "has_anchor": {
      "@id": "prov:has_anchor",
      "@type": "@id"
    },
    "has_query_service": {
      "@id": "prov:has_query_service",
      "@type": "@id"
    },
    "describesService": {
      "@id": "prov:describesService",
      "@type": "@id"
    },
    "pingback": {
      "@id": "prov:pingback",
      "@type": "@id"
    },
    "dictionary": {
      "@id": "prov:dictionary",
      "@type": "@id"
    },
    "derivedByInsertionFrom": {
      "@id": "prov:derivedByInsertionFrom",
      "@type": "@id"
    },
    "derivedByRemovalFrom": {
      "@id": "prov:derivedByRemovalFrom",
      "@type": "@id"
    },
    "insertedKeyEntityPair": {
      "@id": "prov:insertedKeyEntityPair",
      "@type": "@id"
    },
    "hadDictionaryMember": {
      "@id": "prov:hadDictionaryMember",
      "@type": "@id"
    },
    "pairEntity": {
      "@id": "prov:pairEntity",
      "@type": "@id"
    },
    "qualifiedInsertion": {
      "@id": "prov:qualifiedInsertion",
      "@type": "@id"
    },
    "qualifiedRemoval": {
      "@id": "prov:qualifiedRemoval",
      "@type": "@id"
    },
    "asInBundle": {
      "@id": "prov:asInBundle",
      "@type": "@id"
    },
    "mentionOf": {
      "@id": "prov:mentionOf",
      "@type": "@id"
    },
    "influenceType": {
      "@id": "prov:type",
      "@type": "@id"
    },
    "label": "rdfs:label",
    "dcterms:isPartOf": {
      "@type": "@id"
    },
    "p-plan:correspondsToStep": {
      "@type": "@id"
    },
    "p-plan:isStepOfPlan": {
      "@type": "@id"
    },
    "workflowDefinition": {
      "@id": "hartis:workflowDefinition",
      "@type": "@id"
    },
    "plans": {
      "@context": {
        "processType": {
          "@id": "dct:type",
          "@type": "@id"
        }
      },
      "@id": "@included"
    },
    "runtime": {
      "@context": {
        "activities": {
          "@context": {
            "plan": {
              "@id": "p-plan:correspondsToStep",
              "@type": "@id"
            }
          },
          "@reverse": "dcterms:isPartOf"
        }
      },
      "@id": "dcterms:hasPart",
      "@type": "@id"
    },
    "entities": "@included",
    "prov": "http://www.w3.org/ns/prov#",
    "xsd": "http://www.w3.org/2001/XMLSchema#",
    "rdfs": "http://www.w3.org/2000/01/rdf-schema#",
    "dct": "http://purl.org/dc/terms/",
    "rdf": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "foaf": "http://xmlns.com/foaf/0.1/",
    "schema": "https://schema.org/",
    "wfprov": "http://purl.org/wf4ever/wfprov#",
    "wfdesc": "http://purl.org/wf4ever/wfdesc#",
    "wf4ever": "http://purl.org/wf4ever/wf4ever#",
    "oa": "http://www.w3.org/ns/oa#",
    "dcterms": "http://purl.org/dc/terms/",
    "skos": "http://www.w3.org/2004/02/skos/core#",
    "acttype": "https://w3id.org/ogc/rim/activity-type/",
    "p-plan": "http://purl.org/net/p-plan#",
    "hartis": "https://hartis.org/ospd2026/",
    "ospd": "https://www.opengis.net/def/ospd/2026/",
    "@version": 1.1
  }
}
```

You can find the full JSON-LD context here:
[context.jsonld](https://ogcincubator.github.io/bblocks-openscience/build/annotated/osc/prov-profiles/hartis-provenance/cvi-workflow/context.jsonld)

## Sources

* [HARTIS CVI workflow repository](https://github.com/hartis-org/cvi-workflow)
* [HARTIS OSPD-2026 D001 contribution](https://github.com/hartis-org/cvi-workflow/blob/ospd2026-d100/ospd2026/report/d001-hartis-contribution.md)

# For developers

The source code for this Building Block can be found in the following repository:

* URL: [https://github.com/ogcincubator/bblocks-openscience](https://github.com/ogcincubator/bblocks-openscience)
* Path: `_sources/prov-profiles/hartis-provenance/cvi-workflow`

