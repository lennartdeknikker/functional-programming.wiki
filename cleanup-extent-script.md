I worked out a script to process extent data on Indonesian ancestor statues obtained from the Museum of Volkenkunde collection. Below I'll go in depth on how I worked that out.

Check out the result and instructions on how to use it in [this repository](https://github.com/lennartdeknikker/extent-preprocessor).

To start off, I needed to obtain the necessary extent data. After experimenting on some SPARQL queries, I came up with the following one:
```
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?identifier 
(SAMPLE(?extent) AS ?extentSample)
WHERE {
   	<https://hdl.handle.net/20.500.11840/termmaster7745> skos:narrower* ?place .
   	?place skos:prefLabel ?placeName .

  VALUES ?type { "Voorouderbeelden" "Voorouderbeeld" "voorouderbeelden" "voorouderbeeld" }
  
  	?cho dct:spatial ?place ;
         dc:title ?title ;
         dc:type ?type ;
         dc:description ?description ;
         dct:medium ?medium ;
         foaf:depiction ?depiction ;
         dct:extent ?extent ;
         dc:subject ?subject; 
         edm:isRelatedTo ?related ;
         dc:identifier ?identifier .
   FILTER langMatches(lang(?title), "eng")
}
GROUP BY ?identifier
```
Check [this wikipage](https://github.com/lennartdeknikker/functional-programming/wiki/Data-and-SPARQL-queries) for more info on what queries and data I've been using.

This query gave back 40 results, stored as objects in an array called bindings, following this structure: 
```
{ head: { link: [], vars: [ 'identifier', 'extentSample' ] },
  results:
   { distinct: false,
     ordered: true,
     bindings:
      [ [Object],
        [Object],
        ...
 ] } }
```
Each object has the following properties:
```
{ identifier: { type: 'literal', value: '759463' },
  extentSample: { type: 'literal', value: '13 cm' } }
```
The identifier makes it possible to keep the extent data connected to specific objects, the extentSample contains a string value that describes the extent. This value does not have a universal format and has a lot of differences between objects. To write a script that transforms this data, the first step is to make an inventory on all formats.

I downloaded the data as a .json file, since that will have the same data structure as is obtained from the endpoint eventually. By browsing through the data in the code editor, I discovered the main format for extent values is:
- `49 x 21 x 13 cm` or
- `49 x 21 cm` when height is not known or just
- `49 cm` when just length is available

Edge cases were:
- `circa 49 x 21 cm` when the values are not precise,
- `124 x 17cm (48 13/16 x 6 11/16in.)` adding the same values in inches between brackets,
- `49 x 21 cm ; 60kg` when weight is added to a value,
- `49 \u00D7 21 \u00D7 13 cm` using different characters for "x"'s or
- `49 \u00D7 21 \u00D7 13 cm (48 13/16 x 6 11/16in.); 60kg` combining different formats

To start off, I looked at [Laurens's](https://github.com/Razpudding) [example](https://github.com/Razpudding/preprocessing-survey). I cloned his repository and copied the part where he loaded the .json in and returned the data as an object.

The next step would be to think about the output format. I want to transform each objects to store the extent data like this:
```
[
    {
        "identifier": "AB-1234-56",
        "extent": {
            "size": {
                "length": 124,
                "width": 17,
                "height": 18,
                "unit": "cm"
            },
            "weight": {
                "value": 60,
                "unit": "kg"
            },
            "exact": false
        }
     },
    ...
]
```
I wrote this part to create a new object