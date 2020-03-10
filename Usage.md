## Usage
The openMINDS schemas should be serialized using the [JSON-LD](https://json-ld.org/) format. For an automated digestion of openMINDS conform metadata into the Knowledge Graph (KG) database, the generated JSON-LD files should be organized in an openMINDS metadata collection and delivered as zip-archive to the HBP/EBRAINS curation team ([curation-support@ebrain.eu](curation-support@ebrain.eu)).

An individual JSON-LD openMINDS metadata file has the following generic structure:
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
