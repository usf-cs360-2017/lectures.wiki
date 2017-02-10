You will practice creating time series visualizations in D3 for this lab. You must use D3 version 4 for this lab.

:rotating_light: If you have not yet signed up for a [[Data Vis Talks]] timeslot in Canvas, please do so ASAP. It is due TODAY 2/10 at 11:59pm!

## Submission

You must submit ONE image file in Canvas under the [Lab 3 Time Series](https://usfca.instructure.com/courses/1566061/assignments/6642207) assignment. The lab requirements are due at the end of class, but submission will technically be open until 11:59pm.

## Requirements

You will modify the [Multi-Series Line Chart](https://bl.ocks.org/mbostock/3884955) example in BlockBuilder to make sure you understand the code. To get started, open the following BlockBuilder link:

<http://blockbuilder.org/mbostock/3884955>

If you login to GitHub, you can save your modifications in BlockBuilder (helps prevent lost work in case your browser crashes).

### Level 1 Functionality

You will receive 7/10 points if you are able to recreate the following image:

<a href="https://github.com/usf-cs360-2017/lectures/tree/master/Labs/timeseries"><img src="https://usf-cs360-2017.github.io/lectures/Labs/timeseries/part1-swapyaxis.png" width="100%"></a>

Specifically, this requires you to do the following:

- Swap the line labels and y-axis such that the line labels are located on the left side and the y-axis is located on the right side. 

- Fix the rotation of the axis label.

- Change the color of the line labels to the color of the associated line.

- Change how the lines are drawn so that they are straight segments instead of curves.

- *Optional:* Adjust the line labels so "New York" and "San Francisco" are not overlapping. 

  :bulb: *You can do this by adjusting the `dy` attribute of the [`<text>`](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/text) element based on the city name. (I suggest `1em` for San Francisco and `0.35em` for all other cities.)*

Do not move on until you complete the required *and* optional requirements above.

*Note: You do not need to change the background colors---they are modified above just to make it more clear where the axis lines are located.*

### Level 2 Functionality

You will receive 8/10 points if you are able to recreate the following image:

<a href="https://github.com/usf-cs360-2017/lectures/tree/master/Labs/timeseries"><img src="https://usf-cs360-2017.github.io/lectures/Labs/timeseries/part2-tickformat.png" width="100%"></a>

Specifically, this requires you to do the following:

- Change the tick labels to read `20°`, `25°`, and so on (including the degree `°` symbol). 

  :bulb: *You can do this by setting the [`tickFormat`](https://github.com/d3/d3-axis#axis_tickFormat) of your y-axis to a function that appends the degree `°` symbol to each label.*

- Change the axis label to "Fahrenheit" and make sure it is properly rotated.

Do not move on until you complete the required *and* optional requirements above.

### Level 3 Functionality

You will receive 9/10 points if you are able to recreate the following image:

<a href="https://github.com/usf-cs360-2017/lectures/tree/master/Labs/timeseries"><img src="https://usf-cs360-2017.github.io/lectures/Labs/timeseries/part3-linemarks.png" width="100%"></a>

Specifically, this requires you to do the following:

- Add circle marks to each point in the lines.

  :bulb: *To do this, you'll need a new `selectAll()`, `data()`, and `enter()` code segment so that for each city, you can create a circle for each temperature value. Something like:*

  ```javascript
  var marks = city.append("g")
    .selectAll("circle")
    .data( ???? ) // fill in
    .enter();

  marks.append("circle")
    ...           // fill in
  ```

- *Optional:* Color the circles the same color as the lines.

  :bulb: *This can be tricky, because by the time you append each [`<circle>`](https://developer.mozilla.org/en-US/docs/Web/SVG/Element/circle) element, you no longer have access to the city name. You need to apply the `fill` style to all circles for that line before you append the `<circle>` elements...*

Do not move on until you complete the required *and* optional requirements above.

### Level 4 Functionality

You will receive 10/10 points if you are able to recreate the following image:

<a href="https://github.com/usf-cs360-2017/lectures/tree/master/Labs/timeseries"><img src="https://usf-cs360-2017.github.io/lectures/Labs/timeseries/part4-minmax.png" width="100%"></a>

Specifically, this requires you to do the following:

- Save the minimum and maximum temperature values as separate variables (this will make the other two requirements easier).

- Adjust the y-axis to pad the domain by 5 degrees.

  :bulb: *To do this, you can just subtract 5 degrees from the min value and add 5 degrees to the max temperature value when you set the domain.*

- Label the minimum and maximum values in the visualization with as little hard-coding as possible.

  :bulb: *To do this, you might want to [`filter()`](https://github.com/d3/d3-selection#selection_filter) the `marks` selection you made for the circle marks such that you only keep the min and max data points. Then, only append text labels for those points. You might need to tweak the `dy` attribute in a similar way you had to for the line labels earlier.*

If you make it this far, then you are complete with the lab and may leave early.