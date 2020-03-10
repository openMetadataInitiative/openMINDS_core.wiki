The openMINDS schemas should be serialized using the [JSON-LD](https://json-ld.org/) format. For an automated digestion of openMINDS conform metadata into the Knowledge Graph (KG) database, the generated JSON-LD files should be organized in an openMINDS metadata collection and delivered as zip-archive to the HBP/EBRAINS curation team ([curation-support@ebrain.eu](curation-support@ebrain.eu)).

An individual JSON-LD openMINDS metadata file should be conform with the following generic syntax:
```json
{
  "@id": "<<openMINDS_JSON-Schema_@id>>",
  "@type": "<<openMINDS_JSON-Schema_@type>>",
  "<<property-label>>": "<<entry-value>>",
  "<<property-label>>": [
    {"@id": "<<openMINDS_JSON-Schema_@id>>"}
  ]
}
```
The expected entry value of `"@id"` and `"@type"`, as well as the expected property labels and entry values are defined in each openMINDS JSON-Schema (see [Implementation](https://github.com/HumanBrainProject/openMINDS/wiki/Implementation)).

In a valid openMINDS metadata collection, the generated JSON-LD metadata files should be organized in a hierarchical folder structure as defined in the `"@id"` of each file. For example:
> ....**minds/**  
> ........**core/**  
> ............**activity/**  
> ................**v1.0.0/**  
> ....................**activity-01.json**  
> ............**dataset/**  
> ................**v1.0.0/**  
> ....................**dataset-01.json**  
> ............**person/**  
> ................**v1.0.0/**  
> ....................**person-01.json**  
> ............**specimengroup/**  
> ................**v1.0.0/**  
> ....................**specimengroup-01.json**  
> ........**ethics/**  
> ............**approval/**  
> ................**v1.0.0/**  
> ....................**approval-01.json**  
> ............**authority/**  
> ................**v1.0.0/**  
> ....................**authority-01.json**  
> ........**experiment/**  
> ............**method/**  
> ................**v1.0.0/**  
> ....................**method-01.json**  
> ............**subject/**  
> ................**v1.0.0/**  
> ....................**subject-01.json**  
> ....................**subject-02.json**  

