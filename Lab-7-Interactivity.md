You will practice creating an interactive visualization in D3 for this lab. You will be asked to submit a Blockbuilder link to your interactive visualization by 

:rotating_light: **Your midterm feedback is due today!**

:rotating_light: If you are signed up to give one of the [[Data Vis Talks]] next week and have not yet posted a topic on Piazza for approval, please do so ASAP. You will lose points if you present an un-approved topic.

## Submission

You must submit a [Bl.ock Builder](blockbuilder.org) link to your interactive visualization in Canvas at:

<https://usfca.instructure.com/courses/1566061/assignments/6642213>

The link you submit should start with `blockbuilder.org` followed by your GitHub username. The lab requirements are due at the end of class, but submission will technically be open until 11:59pm.

## Requirements

You will modify the Multi-Series Line Chart example in Bl.ock Builder to make it interactive. To get started, open the following BlockBuilder link:

<http://blockbuilder.org/mbostock/3884955>

Login to GitHub, and click the "Save" button to create your own copy of the visualization. You must submit YOUR copy of this block in Canvas, not the original by Bostock.

### Functionality

Implement each of the following requirements in order. The number of requirements you complete will determine your score.

- `[07/10 pts]` **Filtering:** Add the ability to click on the city text to filter that line. Specifically, clicking on a city name should remove (or make invisible) the line for that city. Clicking the text again should add (or make visible) the line for that city.

- `[08/10 pts]` **Brushing:** In addition to the previous functionality, add the ability to hover on the city text to brush that line. Specifically, hovering on a city name should bring that line to the front, and color all other lines in a light gray color. Un-hovering the text should restore the lines to their original colors. 

  :warning: Think about how hovering and filtering should work together! When you hover over a line that is filtered out, should it do anything?

- `[09/10 pts]` **Zoom and Pan:** Add the ability to pan and zoom using the mouse. You only need to zoom in the *x*-direction, and do not need to reposition the city names. 

  :warning: This is more advanced functionality. See [this block](https://bl.ocks.org/mbostock/4015254) for an example and the [d3-zoom](https://github.com/d3/d3-zoom) API documentation.

- `[10/10 pts]` **Details on Demand:** Use a Voronoi tessellation to show the point and temperature label closed to the mouse. You will need to add these elements to the visualization first, before you can selectively hide and show these elements. 

  :warning: This is more advanced functionality. See [this block](https://bl.ocks.org/mbostock/8033015) for an example and the [d3-voronoi](https://github.com/d3/d3-voronoi) API documentation.

Remember, you must work on each of these IN ORDER. You cannot skip to the last item to receive 10/10 points. The last two items are challenging, and are targeted towards those students that have already begun self-learning interactive D3.

### Hints

If will be easier to do certain operations if you give your lines an ID. However, IDs may not contain spaces and should be unique. One way to do this is to use the first three letters of the city name. Try the following in the JavaScript console:

```javascript
"San Francisco".substring(0, 3).toUpperCase();
```

Whatever you do, make sure it is consistent so you can always figure out the appropriate ID from the city name.