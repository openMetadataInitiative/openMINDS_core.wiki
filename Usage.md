The openMINDS schemas should be serialized using the [JSON-LD](https://json-ld.org/) format. For an automated digestion of openMINDS conform metadata into the Knowledge Graph (KG) database, the generated JSON-LD files should be organized in an openMINDS metadata collection and delivered as zip-archive to the HBP/EBRAINS curation team ([curation-support@ebrain.eu](curation-support@ebrain.eu)).

### Expected JSON-LD syntax for storing openMINDS compliant metadata  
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

### Structure of a KG database compliant openMINDS metadata collection
In a valid openMINDS metadata collection, the generated JSON-LD metadata files should be organized using the corresponding `"@id"` as file paths. For example, a JSON-LD file generated according to the v1: MINDS specifications in [dataset.schema.json](https://github.com/HumanBrainProject/openMINDS/blob/master/v1.0/core/dataset.schema.json) has the `"@id": "minds/core/dataset/v1.0.0/dataset-01.json"` and is therefore stored in an openMINDS metadata collection as follows:
> ....**minds/**  
> ........**core/**   
> ............**dataset/**  
> ................**v1.0.0/**  
> ....................**dataset-01.json**  

Note that all JSON-LD files in an openMINDS metadata collection need to be conform with the correspondingly used openMINDS metadata schemas. Furthermore, each JSON-LD file should be linked to at least one other JSON-LD file in the same openMINDS metadata collection by referencing to its corresponding `"@id"`. For this reason, each JSON-LD file within an openMINDS metadata collection has to have a unique `"@id"`. In case of a locally defined openMINDS metadata collection, the unique part of the `"@id"` is established by the filename of the corresponding JSON-LD. In the KG database each of these locally unique identifiers is changed into a globally unique `"@id"` by replacing the local identifier of the JSON-LD with a universally unique identifier (UUID).

Practical examples for valid openMINDS metadata collections:  
[v1: MINDS | example-01](https://github.com/HumanBrainProject/openMINDS/tree/master/v1.0/examples/example-01)

### Making use of already existing metadata structures in the KG database
In order to avoid duplication of already existing metadata structures in the KG database it is also possible to directly make use of those instances. Especially for metadata structures that are commonly reused in various data descriptions, the KG database comprises a well maintained collection that does not have to be redefined for individual cases. 

Here a list with relevant `"@id"` of commonly used metadata schemas in the KG:

#### Registered JSON LDs with `@type: https\://schema.hbp/minds/Embargostatus`
| **Name**              | "@id"                                                                    |
| :-------------------- | :----------------------------------------------------------------------- |
| `"Embargoed"`         | `"minds/core/embargostatus/v1.0.0/376c1a63-a8a3-43a2-be73-cf073b5a2b51"` |
| `"Free"`              | `"minds/core/embargostatus/v1.0.0/222b535c-2e8f-4892-acf4-39006c5219b9"` |
| `"Restricted access"` | `"minds/core/embargostatus/v1.0.0/3054f80d-96a8-4dce-9b92-55c68a8b5efd"` |
| `"Under review"`      | `"minds/core/embargostatus/v1.0.0/1d726b76-b176-47ed-96f0-b4f2e17d5f19"` |


#### Registered JSON LDs with `@type: https\://schema.hbp/minds/Agecategory`
| **Name**              | "@id"                                                                    |
| :-------------------- | :----------------------------------------------------------------------- |
| `"Neonate"`           | `"minds/core/agecategory/v1.0.0/899d0b44-cc0e-49f2-b290-9610c1a5c510"`   |
| `"Embryonic"`         | `"minds/core/agecategory/v1.0.0/a790987b-a0a7-4b40-81e5-205d851efb6e"`   |
| `"Infant"`            | `"minds/core/agecategory/v1.0.0/01d79bd4-c079-4ca6-81f1-0a8914654244"`   |
| `"Juvenile"`          | `"minds/core/agecategory/v1.0.0/fb8e7444-5d7d-4cbb-aa5e-fd2b0f77351f"`   |
| `"Young Adult"`       | `"minds/core/agecategory/v1.0.0/7f34497d-6785-43cc-8d72-b4b4125345e4"`   |
| `"Adult"`             | `"minds/core/agecategory/v1.0.0/97eaac65-ec72-4435-9e20-5b2308076060"`   |
| `"Aged Adult"`        | `"minds/core/agecategory/v1.0.0/1c2295ac-9617-425b-a6ea-8bd314c18187"`   |