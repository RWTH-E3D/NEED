# NEED4prov


## Provenance

Collecting information on the origin of data is an important task to evaluate the results of data processing pipelines. The NEED4prov ontology is built on [P-Plan](https://www.opmw.org/model/p-plan/) and [PROV-O](https://www.w3.org/TR/prov-o/) to capture information on the primary source of the data set and the "severity" of data processing steps involved. Schema modeling has been done using [LinkML](https://linkml.io), an OWL ontology can be generated from the YAML representation with:

```gen-owl need4prov.yaml --ontology-uri-suffix '' --metadata-profile rdfs```

This ontology can be used to annotate the data processing applied to different amounts of data. Each processing `Pipeline` is comprised of one or more `Step` using one or more `DataSet` for input and output data. This information currently needs to be provided by the author of the data processing pipeline, outlining the steps and datasets used.

```mermaid
erDiagram
direction LR

Provenance { }

Pipeline {
    uriorcurie id  
    string description  
}

DataSet {
    uriorcurie id  
    string description  
    string reference  
    date modification_date  
    ProvenanceCategory hasProvenanceCategory  
}

Step {
    uriorcurie id  
    integer sequenceNumber  
    string description  
    string reference  
    ProcessingCategory hasProcessingCategory  
}

Pipeline ||--}o Step : "steps"
Provenance ||--}o DataSet : "datasets"
Provenance ||--}o Pipeline : "pipelines"
Step ||--}o DataSet : "hasInput"
Step ||--}o DataSet : "hasOutput"
```


### DataSets

Each `DataSet` must have a unique ID and should also contain a short, human readable `description` to explain the origin and purpose, especially for external datasets that were not generated within the platform. In additino to that, it is possible to set a `reference`, which might contain internal processing data as well as a `date` to signify the last change or modification date.

It should also be tagged with a a `ProvenanceCategory` to describe its origin:

- `internal`: Data from within the platform, usually a result from other steps within the pipeline.
- `publicsectorinformation`: Data officially published, maintained, or authorized by government bodies or agencies, e.g. ALKIS or cadastre information
- `opensciencedata`: Data published by universities or from research projects, e.g. the TABULA data sets.
- `commercial`: Licensed data sets available from business entities or the platform operator.
- `crowdsourced`: Data collected by volunteers and made available as open data, e.g. Open Streetmap (OSM).

An entry for an external dataset might look like this:

```yaml
  - id: https://zensus.need.energy/collections/zensus2022
    description:
      Open Data from "Statistisches Bundesamt" for the 2022 zensus.
    reference: https://ergebnisse.zensus2022.de/datenbank/online/
    modification_date: 2022-05-15
    hasProvenanceCategory: publicsectorinformation
```

For internal NEED data tables, a long description can be omitted. The ID should reference a URI matched with concepts from the NEED taxonomy, it usually describes data on a table column granularity. A dataset (using a `prefix` of `buildings:` for the URI where singular tables can be found) could be:

```yaml
  - id: buildings:objectid
    hasProvenanceCategory: internal
```

Using the column uri from the schema graph enables the automatic generation of a metadata knowledge graph that is consistent with the infdb tables. Consistency might be checked using linkML or SPARQL.

### Steps

Each `Step` implements a unique idenfier, it should also state the `sequenceNumber` within the pipeline and a human readable description to explain what's happening. It's possible ta add a reference to a script (e.g. with a script name or a link to a version control system) within the `reference` field . Then `hasInput` and `hasOutput` are defined, using the datasets defined before (which then might be traced back to the tables and columns in infdb).

The data processing within each `Step` can be described with a `ProcessingCategory`:

- `copy`: Data is copied without modification from another source.
- `filter`: Data is filtered, so only a part of the dataset is used, e.g. strip off all values below a threshold.
- `modify`: Some modifier is applied to the data, e.g. a conversion factor or an offset.
- `evaluate`: Data is used as an input for an (external) transformation process, the computed results are returned, e.g. a simulation run.

An example for a step in the basedata processing pipeline would be:

```yaml
  - id: steps:03_fill_id_object_id_building_use
    sequenceNumber: 1
    description:
      From table 'buildings_lod2' all buildings classified with a building_function code starting 
      with 31001_ are copied, excluding garages (31001_2463) and water containers (31001_2513).
    hasInput:
      - opendata:buildings_lod2
    hasOutput:
      - buildings:id
      - buildings:feature_id
      - buildings:objectid
      - buildings:building_use
      - buildings:building_use_id
      - buildings:street
      - buildings:house_number
    hasProcessingCategory: filter
```

### Artifact generation

From the YAML files, individual knowledge graphs can be generated. To create an RDF artifact from the examples using Turtle notation, these command line can be used:

```linkml-convert -s n4prov.yaml example/20260901_heatlinedensity_tool.yaml -t ttl```

```linkml-convert -s n4prov.yaml example/20260901_building_basedata.yaml -t ttl```

## Namespaces

In order to generate "guaranteed unique" URIs, we will use a defined Subdomain within the NEED project for all identifiers within the semantic web context:

**kg.need.energy**

This enables us to generate and use URI prefixes like https://kg.need.energy/vocab/provenance/ to describe concepts of the NEED Provenance ontology N4prov.


## License
This code is available under MIT license.
