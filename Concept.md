# The process
When working on the previous assignment, I focused on the Indonesian ancestor statues and built an Angular application showing all statues and details on those. I thought it would be nice to make a data visualisation as an addition to that project, so I started off sifting through the data on those objects.

## First concept
My concept on the first assignment entailed programming a clickable map to show all statues on. It seemed like a good idea to work that out with d3. This idea resulted in this first sketch showing all ancestor statues on a map. I added a slider below to filter on the years the statues are found. Next I added a gallery to show all objects that are linked to the selected island and below that another visualisation categorizing those statues on material. I thought if I would build it up like this, I could start off with the map and add the other components based on what time is left.

![first sketch](https://github.com/lennartdeknikker/functional-programming/blob/master/wiki-resources/sketches/sketch%201.jpeg)

_the first sketch_

## Second concept
Then the first assignment came. We needed to write a cleanup script. Since I wasn't really done working out my concept yet, I thought it would be interesting to clean up the extent data. It seemed interesting to do something with specifically that data, because the statues differ in sizes from 14 centimeters up to 2 meters which is in no way reflected in the pictures and it would be more of a challenge than the other data types. That's how writing the cleanup script got me in the direction of working with the extent data. Afterwards I made the sketch below as a visualization on extent data. 

![second sketch](https://github.com/lennartdeknikker/functional-programming/blob/master/wiki-resources/sketches/sketch%202.jpeg)

_the second sketch_

After talking with Danny, showing him these first concepts, he said it would be nice to combine the two, skip the component on materials and replace that with the extent data visualisation.

I decided to just start on the map and see how far I'd come. I found [this d3 example](https://bl.ocks.org/mbostock/2206590) that seemed much similar to what I had in mind. Later on, when programming, I found out it was gonna be hard to find a good .geojson of Indonesia that had similar placeNames as are found in the object properties. It seemed next to impossible for now to have the user select areas and show corresponding statues. I did find out however how to use `d3.nest()` to group statues on amounts at locations and plot dots with corresponding sizes, so I decided to go along with that. 

# Final concept
Ultimately resulting in the concept best shown in this screenshot:
![concept](https://github.com/lennartdeknikker/functional-programming/blob/master/wiki-resources/screenshots/current_application_screenshot.png)
The map now shows all statues as dots, in size based on the amount per location. Users can zoom in to see more detail on the locations of the bigger dots. They can select dots to see the statues that are found on that location and they can click areas in the map to see the island's name.
![concept](https://github.com/lennartdeknikker/functional-programming/blob/master/wiki-resources/screenshots/current_application_screenshot2.png)
When zooming in, the dots get a bit transparent and shrink in size to show the different locations that are on top of each other. 
![concept](https://github.com/lennartdeknikker/functional-programming/blob/master/wiki-resources/screenshots/current_application_screenshot3.png)
When the user zooms in some more, the dots get a bit smaller, since the user then is obviously more interested in the specific locations, the transparency is removed and the locations are shown in detail.

## Future additions
Later on, it would be nice to work out this concept to not just work for ancestor statues, but also for different objects in Indonesia. When that is working, another step would be to restructure the application to work for different locations or maybe even globally.