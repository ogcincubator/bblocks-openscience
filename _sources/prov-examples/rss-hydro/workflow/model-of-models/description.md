## Model of Models workflow

Provenance of three activities of the RSS-Hydro Model of Models (MoM) flood workflow.

| Activity | Activity type | Uses | Generates |
|---|---|---|---|
| Per-watershed aggregation | `pt:ZonalStatistics` | gridded source file, watershed shapefile, parameters | per-watershed aggregates |
| Hazard score accumulation | `pt:WeightedScoringAndClassification` | aggregates, previous summary, extra model inputs (optional), static tables, parameters | summary with duration, hazard score (`Final_Attributes`), `Attributes_Clean` |
| Final alert | `pt:ScoringAndProgressTracking` | hazard score of the accumulation, hazard scores of any other sources, previous final alert (optional), admin table | final alert with status per watershed |

The three activities are steps of one workflow run, described with the generic workflow classes of the activity type register (`acttype:` is `https://w3id.org/ogc/rim/activity-type/`), which keep the workflow, its execution and the executor apart:

| Role | Node | Type | Links |
|---|---|---|---|
| Workflow (what can be run) | `mom:workflow`, defined with its steps in the MoM ontology | `acttype:WorkflowPlan` (a `prov:Plan`, so a `prov:Entity`) | its steps are `p-plan:Step`s, `p-plan:isStepOfPlan` it |
| Execution | the run, e.g. `run:workflow-run` | `acttype:WorkflowRun` (a `prov:Activity`) | `prov:qualifiedAssociation` with `prov:agent` the runner and `prov:hadPlan` `mom:workflow` |
| Executor | the MoM software, `run:mom` | `acttype:WorkflowRunner` and `prov:SoftwareAgent` (a `prov:Agent`) | `prov:wasAssociatedWith` the run |
| Each step's execution | the three activities above | their activity type | `dcterms:isPartOf` the run, `p-plan:correspondsToStep` their step of `mom:workflow` |

In the examples, GFMS is the aggregated source and GloFAS an extra model input.

Each watershed is masked from the raster in every run; nothing is reused between runs except the previous summary and the previous final alert, which point to the earlier run that made them. Parameters and static tables ship with the software version (`dcterms:hasVersion`, `dcterms:isPartOf`).

Source files state `mom:dataType`, `dcterms:format`, `mom:dataTime` (time the values refer to) and `generatedAtTime` (time the file was produced). Each `mom:HazardScore` also states the `mom:dataTime` of its cycle and `wasDerivedFrom` the data it was computed from, so the final alert shows which time of each source it combined. The schema enforces the entries; `rules.shacl` checks the links between activities and that every hazard score derives from dated model data.
