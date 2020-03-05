## Implementation
We used [JSON-Schema](https://json-schema.org/) version 3.0.2 and [draft-07](http://json-schema.org/draft-07/schema) for implementing all versions of the openMINDS metadata schemas. 

Each openMINDS schema is generally structured in the following way: 
```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "$id": "<<https://schema.hbp.eu/<<openMINDS-version>>/<<schema-label>>.schema.json>>",
  "title": "<<schema-label>>",
  "description": "<<schema-description>>",
  "type": "object",
  "additionalProperties": false,
  "required": [
    "<<property-label>>"
  ],
  "properties": {
    "<<property-label>>": {
      "type": "<<expected-entry-type>>",
      "description": "<<property-description>>"
    }
  }
}
```
Note that the `"$id"` is inferrable from the `"title"` and that the `"title"` together with the `"description"` defines what set of metadata (`"properties"`) the schema contains. Under `"properties"`, each metadata (property) is defined by its label and `"description"`. The entry for each metadata (property) is at least defined by its expected `"type"` (`"string"`, `"number"`, `"object"`, `"array"`, `"boolean"`, `"null"`). 

In addition, an entry of `"type": "string"` can be further defined by its `"format"` (`"date"`, `"email"`, `"uri"`, `"iri"`, etc.), `"pattern"` ([Regular Expressions](https://json-schema.org/understanding-json-schema/reference/regular_expressions.html#regular-expressions)), or `"enum"` (list of valid items).