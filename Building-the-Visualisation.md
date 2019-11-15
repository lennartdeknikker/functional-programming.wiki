# Rendering the map
To start, I need to get the data I need from the endpoint. I started defining both the endpoint and the query and stored those in two `const` variables at the top of my script.:
```js
const endpoint = "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-29/sparql";
const queryAncestorStatues = `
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
SELECT (SAMPLE(?identifier) AS ?identifierSample) ?title ?placeName ?imageLink ?extent ?lat ?long WHERE {
  <https://hdl.handle.net/20.500.11840/termmaster7745> skos:narrower* ?place .
  ?place skos:prefLabel ?placeName .
  VALUES ?type { "Voorouderbeelden" "Voorouderbeeld" "voorouderbeelden" "voorouderbeeld" }
  ?cho    dct:spatial   ?place ;
          dc:title      ?title ;
          dc:type       ?type ;
          dc:identifier ?identifier ;
          dct:extent    ?extent ;
          edm:isShownBy ?imageLink .
  ?place  skos:exactMatch/wgs84:lat   ?lat .
  ?place  skos:exactMatch/wgs84:long  ?long .
}
GROUP BY ?identifier ?title ?place ?placeName ?type ?imageLink ?lat ?long ?extent
`;
```
Later on, it seemed better to store those with some other settings in a settings object, to keep all settings in the same place and make the code easier to use for other objects or locations. For readability reasons, I kept the query separated like this:
```js
// endpoint and query definitions
const queryAncestorStatues = `
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
...
`;

// application settings
const settings = {
  init: {
    endpoint: "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-29/sparql",
    query: queryAncestorStatues,
    mapJson: 'https://raw.githubusercontent.com/rifani/geojson-political-indonesia/master/IDN_adm_1_province.json'
  },
...
```
For the next steps I learned a lot from [Ivan-ha's map of hongkong](https://github.com/ivan-ha/d3-hk-map). I cloned his repository and started off trying to load a map of Indonesia instead of the map he used to show Hong Kong. First off I used a [.geojson from Highmaps](https://code.highcharts.com/mapdata/). After hours of changing settings to make this code work with this map, I figured it might be easier to look for another .geojson since this one appeared to already be hardcoded to a strange kind of projection which was hard to work with. I found another .geojson which worked like a charm after just changing a few projection settings:
```js
const projection = d3
  .geoMercator()
  .center([120, -5])
  .scale(1600)
  .translate([window.innerWidth / 1.8, window.innerHeight/2.3]);
```
This projection is then initialized as a geoPath by `const path = d3.geoPath().projection(projection);`
Now that I have a working map, I put the rendering in a different function called `renderMap()` like this:
```js
function renderMap(geoJson) {
  g
  .append('g')
  .attr('class', 'g-map')
  .selectAll('path')
  .data(geoJson.features)
  .enter()
  .append('path')
  .attr('class', 'area')
  .attr('d', path)
  .attr('fill', 'white')
  .attr('stroke', '#c1eae8')
  .attr('stroke-width', 0.5)
  .on('mouseover', mouseOverHandler)
  .on('mouseout', mouseOutHandler)
  .on('click', areaClickHandler);
}
```
In contrast to the example I used, I needed to fetch the .geojson data from an external server. Putting this code in a function made it possible to first get the data needed and then render the map like this:
```js
d3.json(geoJson)
.then(mapData => renderMap(mapData))
}
```
Next up, I wanted to add zoom functionality. I inserted the part of code responsible for that from the example. D3 has some great functions to do that, but I needed to tweak the ones used in the example. I changed the scaleExtent to use the variable given in the settings object, by rewriting the function like this:
```js
const zoom = d3
  .zoom()
  .scaleExtent(settings.render.scaleExtent)
  .on('zoom', zoomHandler);

function zoomHandler() {
  g.attr('transform', d3.event.transform);
}
```
and adding `scaleExtent` as a property of a new object called `render` embedded in the settings object:
```
const settings = {
  init: {
    endpoint: "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-29/sparql",
    query: queryAncestorStatues,
    mapJson: 'https://raw.githubusercontent.com/rifani/geojson-political-indonesia/master/IDN_adm_1_province.json'
  },
  render: {
    scaleExtent: [.5, 20]
  }
}
```



