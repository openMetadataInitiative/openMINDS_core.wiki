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

In a valid openMINDS metadata collection, the generated JSON-LD metadata files should be organized using the corresponding `"@id"` as file paths. For example, a JSON-LD file generated according to the v1: MINDS specifications in [dataset.schema.json](https://github.com/HumanBrainProject/openMINDS/blob/master/v1.0/core/dataset.schema.json) has the `"@id": "minds/core/dataset/v1.0.0/dataset-01.json"` and is therefore stored in an openMINDS metadata collection as follows:
> ....**minds/**  
> ........**core/**   
> ............**dataset/**  
> ................**v1.0.0/**  
> ....................**dataset-01.json**  

Note that all JSON-LD files in an openMINDS metadata collection need to be conform with the correspondingly used openMINDS metadata schemas. Furthermore, each JSON-LD file should be linked to at least one other JSON-LD file in the same openMINDS metadata collection or an already integrated instance in the KG.

Practical examples for valid openMINDS metadata collections:  
[v1: MINDS | example-01](https://github.com/HumanBrainProject/openMINDS/tree/master/v1.0/examples/example-01)