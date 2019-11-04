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