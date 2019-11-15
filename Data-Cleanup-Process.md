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
I wrote a function that creates an object for each entry where all these values are still empty with an extra property on extent called `oldValue` where the old value is stored. The idea is to step by step extract the values from the old strings and populate the extent object. Stripping off all data step by step from the old values makes it easy to monitor if I forget some data or some edge cases.

This function does just that:
```
bindings.forEach(result => {
    let newObject = {
        identifier: result.identifier.value,
        extent: {
            oldValue: result.extentSample.value,
            dimensions: {
                length: null,
                width: null,
                height: null,
                unit: 'cm'
            },
            weight: {
                value: null,
                unit: ''
            },
            exact: true
        } 
    } 
    dataArray.push(newObject);
});
```
Next, I split up the cleaning process in more comprehensible steps:

1. Remove the values in inches, since these are redundant. These are detectable by the brackets
2. Subtract the weight, these values are separated by semicolons
3. Delete unit notation, since all values are in centimeters anyway
4. Detect when `circa` is used and reflect that in the `exact` property.
5. Normalize all kinds of 'x' characters
6. Replace commas in values with dots and transform those values to numbers
7. Split up the extent values in length, width and height using the 'x' characters as seperators
8. Check if there's still things left in the `oldValue property`
9. If not, work on remaining edge cases and repeat
10. Else, delete the `oldValue` property
11. Store the output als .Json in the output folder.

### 1. Remove the values in inches, since these are redundant. These are detectable by the brackets
To remove data between brackets, I found a regex online and stored it in this function:
```
const removeTextBetweenBrackets = x => x.replace(/ *\([^)]*\) */g, '');
```
### 2. Subtract the weight, these values are separated by semicolons
To subtract the weight, I used an if-statement to detect any semicolons in the values. Then I wrote this function to extract the weight value, seperate it from the unit notation and store both in a new object, which is then returned. As an in this case useful side effect, the weight is removed from the old value. Now I could run my script and see what remains in the old values and use that to work on the next step.
```
function subtractWeightFrom(extent) {
    let newExtent = extent;
    const semicolonPosition = extent.oldValue.indexOf(';')
    const weightText = extent.oldValue.substring(semicolonPosition+1, extent.length);
    const remainingText = extent.oldValue.substring(0, semicolonPosition);
    const weightNumber = weightText.replace(/[^0-9\.]+/g, "");
    const weightUnit = weightText.replace(/\d+/g,'');
    newExtent.oldValue = remainingText;
    newExtent.weight.value = weightNumber;
    newExtent.weight.unit = weightUnit;
    return newExtent;
}
```
### 3. Delete unit notation, since all values are in centimeters anyway
I wrote this function to remove all cm notations from the remaining values:
```
const deleteUnitNotationFrom = oldValue => oldValue.replace('cm','');
```
### 4. Detect when `circa` is used and reflect that in the `exact` property.
Next I again used an if-statement to detect which values include `circa`., then I wrote this function to remove `circa` from the old value, but reflect the lack of precision in a different boolean property called `exact`.

function subtractPrecisionFrom(extent) {
    let newExtent = extent;
    newExtent.exact = false;
    newExtent.oldValue = extent.oldValue.replace('circa','');
    return newExtent;
}

### 5. Normalize all kinds of 'x' characters
I found out one of the data entries uses a different 'x' character to seperate height from width. This is a strange edge case which I luckily only encountered in one value. I wrote this function to replace the character by a normal 'x'.
```
function normalizeXCharactersIn(oldValue) {
    let newValue = oldValue;    
    while (newValue.includes('×')) {
        newValue = newValue.replace('×', 'x');
    }
    return newValue;
}
```

### 6. Replace commas in values with dots and transform those values to numbers
Next up, I needed to transform the numeric values to actual numbers, since those are now embedded in strings. To do that I wanted to use the Number() method, but that returned an error. I found out that I needed to replace ,'s by .'s, otherwise these values could not be transformed. I wrote this function to do just that:
```
function replaceCommasIn(oldValue) {
    let newValue = oldValue;
    while (newValue.includes(',')) {
        newValue = newValue.replace(',', '.');
    }
    return newValue;
}
```

### 7. Split up the extent values in length, width and height using the 'x' characters as seperators
Now it's time for the last part. I need to seperate length, width and height from the old values. The remaining old values now contain no more than just the numbers seperated by 'x' characters, so this shouldn't be too hard to accomplish. When doing one of Wes Bos's tutorials on array methods, I found out you can use one line of code to do this:
`[length = '', width = '', height = ''] = extent.oldValue.split('x');`
Eventually, this evolved to the following function:
```
function subtractDimensionValuesFrom(extent) {
let newExtent = extent;
[length = '', width = '', height = ''] = extent.oldValue.split('x');
newExtent.dimensions.length = stringToNumber(length);
newExtent.dimensions.width = stringToNumber(width);
newExtent.dimensions.height = stringToNumber(height);
return newExtent;
}
```
## Last Steps
After logging the result, I found out no data was left behind in the old value, so lastly I called `delete entry.extent.oldValue;` to remove the old values and return the objects. 
I copied the code Laurens Used in his example to return the transformed object as .json and save it as an incremental file in the output folder. Then I chained all these steps like this:
```
// Loop over all objects
dataArray.forEach(entry => {

    // removes redundant data from the old values.
    entry.extent.oldValue = removeTextBetweenBrackets(entry.extent.oldValue);

    // tests for weight data and stores those in different properties.
    if (entry.extent.oldValue.includes(';')) {
        entry.extent = subtractWeightFrom(entry.extent);
    }
    // tests for measuring units and removes those, since it's all in cm anyway.
    if (entry.extent.oldValue.includes('cm')) {
        entry.extent.oldValue = deleteUnitNotationFrom(entry.extent.oldValue);
    }
    // tests for circa as identifier of possible divergence and
    // replaces 'circa' with a false 'exact' property on extent.
    if (entry.extent.oldValue.includes('circa')) {
        subtractPrecisionFrom(entry.extent);
    }
    // tests for stupid alternative x-characters and replaces those with 'x's
    if (entry.extent.oldValue.includes('×')) {
        entry.extent.oldValue = normalizeXCharactersIn(entry.extent.oldValue);
    }
    // tests for ','s and replaces those with '.'s
    if (entry.extent.oldValue.includes(',')) {
        entry.extent.oldValue = replaceCommasIn(entry.extent.oldValue)
    }
    // splits length, width and height in different properties.
    subtractDimensionValuesFrom(entry.extent);

    // removes the old values.
    delete entry.extent.oldValue;

});

// writes the file to output folder.
writeDataFile(dataArray);
```

