## Usage
The openMINDS schemas should be serialized using the [JSON-LD](https://json-ld.org/) format and delivered as an organized openMINDS metadata collection in a zip-archive which can be automatically digested into the database of the Knowledge Graph (KG) by the HBP/EBRAINS curation team ([curation-support@ebrain.eu](curation-support@ebrain.eu)).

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
