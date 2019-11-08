# Day 1 - Monday, November 4th
Today started off with a presentation on what we'll be working on this week. The assignment entails making data visualisations using the [Volkenkunde database](https://collectie.wereldculturen.nl/). Rik Herder who's working on a new exposition on the history of the museum's collection briefed us. He handed us some interesting starting points:

- Make visible where all the collection items come from exactly.
- Show what materials the items are made of.
- Show the most used words in collection item descriptions
- Show what items are used most in their expositions.
- Show a comparison of shapes or sizes of certain items.

If we want to build something Rik might be able to use, we need to make visualisations that say something about the collection in general. It's allowed to come up with our own ideas though and focus on smaller parts of the collection.

The rest of the day I spent on getting acquainted with the [D3 (*Data Driven Documents*) library](https://github.com/d3/d3). I started the following course on LinkedIn Learning: 

[D3.js Essential Training for Data Scientists](https://www.linkedin.com/learning/d3-js-essential-training-for-data-scientists/introducing-external-data)

I learned:
- making a simple bar chart
- creating basic svg shapes like circles, ellipses, lines, polygons, polylines and text
- using paths to create more complicated shapes
- using generators
- creating basic scales and axes.

![course part 1](https://github.com/lennartdeknikker/functional-programming/blob/master/wiki-resources/lynda%20screenshots/Screenshot_1.jpg)
![course part 2](https://github.com/lennartdeknikker/functional-programming/blob/master/wiki-resources/lynda%20screenshots/Screenshot_2.jpg)
![course part 3](https://github.com/lennartdeknikker/functional-programming/blob/master/wiki-resources/lynda%20screenshots/Screenshot_3.jpg)

Next steps in the course are on importing data into D3, more advanced graphics, interactivity and picking the right graphics. I'll stop doing the tutorial for now though, since at this moment, it's more important to come up with a concept, create a boilerplate for the application, write SPARQL queries to get the needed data and transform/prepare the data for using it with D3. Those are steps I need to take first.

# Day 2 - Tuesday, november 5th
This day I spent a lot of time working on my concept. I started out exploring data about ancestor statues since I also focused on that for Frontend Applications. To find more data about those and think about the possibilities I wrote the query below, exploring the SPARQL options provided by Ivo.
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX hdlh: <https://hdl.handle.net/20.500.11840/termmaster>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX gn: <http://www.geonames.org/ontology#> 
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?identifier 
(SAMPLE(?relatedName) AS ?relatedSample)
(SAMPLE(?extent) AS ?extentSample)
(SAMPLE(?subjectName) AS ?subjectSample)
(SAMPLE(?mediumName) AS ?mediumSample)
(SAMPLE(?description) AS ?descriptionSample)
(SAMPLE(?placeName) AS ?placeNameSample)
(SAMPLE(?title) AS ?titleSample)
(SAMPLE(?depiction) AS ?depictionSample) 
WHERE {
   	<https://hdl.handle.net/20.500.11840/termmaster7745> skos:narrower* ?place .
   	?place skos:prefLabel ?placeName .

  VALUES ?type { "Voorouderbeelden" "Voorouderbeeld" "voorouderbeelden" "voorouderbeeld" }
  
  	?cho dct:spatial ?place ;
         dc:type ?type ;
         dc:title ?title ;
         dc:description ?description ;
         dct:medium ?medium ;
         foaf:depiction ?depiction ;
         dct:extent ?extent ;
         dc:subject ?subject; 
         edm:isRelatedTo ?related ;
         dc:identifier ?identifier .
  	?medium skos:prefLabel ?mediumName .
    ?subject skos:prefLabel ?subjectName .
    ?related skos:prefLabel ?relatedName .
}
GROUP BY ?identifier
```
By running this query, using "dc:identifier" to filter out double objects, I found out there are just 45 different ancestor statues. Since we will be able to use geolocations later this week, I wanted to show these objects on a map depending on their origin, resulting in this first sketch:

![first sketch](https://github.com/lennartdeknikker/functional-programming/blob/master/wiki-resources/sketches/sketch%201.jpeg)

45 objects are not that much to show data about. I didn't really see a way to add other data to come up with interesting visualisations on this subject, so I went looking for different Indonesian objects. I found out there's about 600 paintings depicting Indonesian locations. I thought it would be more interesting to show those on a map, to give a painted view on certain Indonesian islands. There's also a lot of possibilities of adding external data like where Indonesian painters lived or locations where the creation of Indonesian art centered.

Ultimately I want to create an interactive map showing the origins of certain Indonesian objects. I'll focus on paintings to start, but I'll try and make it modular so it will work on different types of items too. Depending on our time schedule I might add a slider to change the time span of the shown paintings and I want to save space for adding other visualisations on the chosen objects properties.

I presented this idea to our client's representative. He made a side note that the origin location of most paintings is the location the painting depicts rather than the location it's from. I might be able to find out the latter by adding data on the painters to my dataset. For now I can continue working on my SPARQL queries to get usable data and make more sketches on the concept. Tomorrow I'll hopefully be able to make a start on actually building the application.

We also had some lectures today about the basic concept of functional programming, pure functions, anonymous functions, higher order functions and methods + objects.

## Necessary data
The next question is: What data do I need to work out my concept:

# Day 3 - Wednesday, november 6th
Today I started on a few [tutorial videos by Wes Bos](https://www.youtube.com/results?search_query=%23JavaScript30). I did the ones on Array Cardio and a few others that seemed interesting to me. I'll probably complete the other videos some other time, since I learned a lot already by just watching the first 7. For now, what I learned should be enough to work on the assignment to transform some data ourselves.

An example for the assignment showed transforming data from the questionnaire, but I don't see the point of putting any more effort in transforming that data since we won't be using it any time soon. That's why I started by finding some query data that would be helpful to transform. I chose to transform the extent data for ancestor statues, since that data differs a lot in format between statues. If I write a script to transform that data, I might be able to use it in my visualisation later on. 
 
This query gives back all id's and sizes of the ancestor statues:
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX hdlh: <https://hdl.handle.net/20.500.11840/termmaster>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX gn: <http://www.geonames.org/ontology#> 
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT ?identifier 
(SAMPLE(?extent) AS ?extentSample)
WHERE {
   	<https://hdl.handle.net/20.500.11840/termmaster7745> skos:narrower* ?place .
   	?place skos:prefLabel ?placeName .

  VALUES ?type { "Voorouderbeelden" "Voorouderbeeld" "voorouderbeelden" "voorouderbeeld" }
  
  	?cho dct:spatial ?place ;
         dc:type ?type ;
         dc:title ?title ;
         dc:description ?description ;
         dct:medium ?medium ;
         foaf:depiction ?depiction ;
         dct:extent ?extent ;
         dc:subject ?subject; 
         edm:isRelatedTo ?related ;
         dc:identifier ?identifier .
  	?medium skos:prefLabel ?mediumName .
    ?subject skos:prefLabel ?subjectName .
    ?related skos:prefLabel ?relatedName .
}
GROUP BY ?identifier
```
To process the .json formatted result I wrote a script that transforms the extent properties to a universal format. The script imports the data, removes brackets, splits the data in width, height, length, weight and precision and exports those properties in a universal format linked to the object id's. Check [this repository](https://github.com/lennartdeknikker/extent-preprocessor) to view the code and instructions on how to use it.

# Day 4 - thursday, november 7th
Today I showed my script to Laurens. He gave me some instructions on making it better. I split all transformations up into different reusable functions, changed the output format and updated my annotations. Previously, the metric units were part of the output values. Those are now stored in seperate properties and the weight and dimensions are split up in different objects.

Furthermore, I worked on my documentation about functional programming and spent some time working on my concept. I decided that it's easier to work with the extent data since I wrote the script that transforms that data to usable .json. I made this first sketch to get an idea of how I'd like to visualize it. In all the examples on d3, I couldn't find anything that similar, but I think I can manage to make something like this by myself.

![sketch 2](https://github.com/lennartdeknikker/functional-programming/blob/master/wiki-resources/sketches/sketch%202.jpeg)

# Day 5 - Thursday, november 8th
Today I worked on my wiki. I finished my page on functional programming. By doing research I came across the book Advanced Javascript by Zachary Shute. This recently published book gives a lot of in depth information on functional programming in JavaScript. I downloaded the book for further reading. 

The conclusion of my talk with Danny today was that I need to spend more time on my concept. I decided to combine my two sketches. I'll take the map from the first sketch and add the axis showing the size of objects as an extra visualisation when any object on the map is clicked.

<< add new sketch >>

The first step to take is writing SPARQL queries to get the objects location data. Marissa passed me her query to start with: 
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX hdlh: <https://hdl.handle.net/20.500.11840/termmaster>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX gn: <http://www.geonames.org/ontology#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT (SAMPLE(?cho) AS ?choSample) ?place ?placeName ?type ?imageLink ?lat ?long WHERE {
   <https://hdl.handle.net/20.500.11840/termmaster6813> skos:narrower* ?place .
   ?place skos:prefLabel ?placeName .
   <https://hdl.handle.net/20.500.11840/termmaster13201> skos:narrower* ?type .
   ?type skos:prefLabel ?typeName .
   ?cho dct:spatial ?place ;
       edm:object ?type ;
      edm:isShownBy ?imageLink .
   ?place skos:exactMatch/wgs84:lat ?lat .
   ?place skos:exactMatch/wgs84:long ?long .
}
GROUP BY ?place ?placeName ?type ?imageLink ?lat ?long
```
I rewrote this query to get the data I need for the ancestor statues. I added the identifier and extent variables and removed some other properties I don't need. 
```
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX hdlh: <https://hdl.handle.net/20.500.11840/termmaster>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX gn: <http://www.geonames.org/ontology#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT (SAMPLE(?identifier) AS ?identifierSample) ?placeName ?imageLink ?extent ?lat ?long WHERE {
   <https://hdl.handle.net/20.500.11840/termmaster7745> skos:narrower* ?place .
   	?place skos:prefLabel ?placeName .
   VALUES ?type { "Voorouderbeelden" "Voorouderbeeld" "voorouderbeelden" "voorouderbeeld" }
   ?cho dct:spatial ?place ;
       dc:type ?type ;
       dc:identifier ?identifier ;
       dct:extent ?extent ;
      edm:isShownBy ?imageLink .
   ?place skos:exactMatch/wgs84:lat ?lat .
   ?place skos:exactMatch/wgs84:long ?long .
}
GROUP BY ?identifier ?place ?placeName ?type ?imageLink ?lat ?long ?extent
```
By writing my query this way, I found out there are way more results than I anticipated. The script I wrote to transform the extent data needs to be modified now, since there are a lot more edge cases in these results. That's kind of a setback. I'll start my visualisation on the geoData and work out the script for the extent data if there's more time. Sadly, this means I'll have to spend some time on this in the weekend. To start off and see what we're dealing with, I plotted the data on a map.
![statues on the map](https://github.com/lennartdeknikker/functional-programming/blob/master/wiki-resources/screenshots/map%201.jpg)
[Google MyMaps](https://drive.google.com/open?id=1UCCw1ljw5iDoxLPVWeg4sjDJzeNRv3Ow&usp=sharing)