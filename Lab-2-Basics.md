You will practice grading basic charts in Tableau and D3 for this lab. 

:rotating_light: **If you have not yet finished the [[Midterm Groups]] assignment in Canvas, please do so ASAP. It is due at 2pm on Monday!**

## Lab Submission

You must [submit several image files](https://guides.instructure.com/m/4212/l/54353-how-do-i-upload-a-file-as-an-assignment-submission-in-canvas) in Canvas under the [Lab 2 Basis](https://usfca.instructure.com/courses/1566061/assignments/6642174) assignment. The lab requirements are due at the end of class, but submission will technically be open until 11:59pm.

## Required Exercises

The following exercises are **required**. You must complete these to earn credit for this lab (it is graded pass/fail). 

### Tableau Basic Bar

Download the following dataset and load it into Tableau:

[Download CSV](https://usf-cs360-2017.github.io/lectures/Labs/basics/overall.csv) ([Preview CSV](../blob/master/Labs/basics/overall.csv))

Using that data, try to recreate one of the following examples in Tableau (not both):

<details><summary><b>Example 1 (Small Multiple Bars)</b></summary><a href="https://usf-cs360-2017.github.io/lectures/Labs/basics/lab-tableau-multiples-bars.png"><img src="https://usf-cs360-2017.github.io/lectures/Labs/basics/lab-tableau-multiples-bars.png" width="100%"></a></details>

<details><summary><b>Example 2 (Grouped Bars)</b></summary><a href="https://usf-cs360-2017.github.io/lectures/Labs/basics/lab-tableau-grouped-bar.png"><img src="https://usf-cs360-2017.github.io/lectures/Labs/basics/lab-tableau-grouped-bar.png" width="100%"></a></details>

Specifically, you have to:

1. Decide on at least 10 events to focus on.

2. Encode the length of those bars using "Percent". You can decide on the orientation of the bars, how you want to sort, whether (and how) to use color, and whether (and how) to label the bars.

3. Decide on the other non-data related elements in your visualization. Where do you want tick marks? How often? What should the grid look like? Do you want to use a different font, font sizes, or font colors? Try to make it personal, but make sure the end result is still informative and not distracting.

5. **Change the title to include your name.**

Submit an image of your visualization in Canvas. You can either export the worksheet (Worksheet » Export » Image...) or [create a dashboard](http://onlinehelp.tableau.com/current/pro/desktop/en-us/dashboards_create.html) and then export an image. The dashboard option lets you decide the exact output dimensions, and placement of titles, legends, and so on.

### D3 Basic Bar

Make sure you know how to take screen shots on your system, and then open the following example in BlockBuilder.org:

<http://blockbuilder.org/sjengle/1e23258249638a508426470a48ff2924>

Try to modify the code to recreate the following example:

<a href="https://usf-cs360-2017.github.io/lectures/Labs/basics/lab-d3-basic.png"><img src="https://usf-cs360-2017.github.io/lectures/Labs/basics/lab-d3-basic.png" width="100%"></a>

Specifically, you must:

1. Change the color of the bars. See `style.css` for what you must change.

2. Move the text area to the upper-right corner of the SVG. The placement does not have to be exact. See `style.css` for what you must change.

3. Move the y-axis to the left side. See `chart.js` for what you must change. You want to modify the margins, the axis orientation (from left to right), and change how the axis is translated.

4. **Change the text in the text area to include your name.**

Take a screenshot of the final result and submit it in Canvas. Please only include the visualization itself, not the entire screen.

## Optional Exercises

The following exercises are **optional**. These exercises will *not* be graded, but will help you prepare for upcoming homework assignments and projects.

### Tableau Slopes Graph

Try to re-create this slope graph:

<a href="https://usf-cs360-2017.github.io/lectures/Labs/basics/lab-tableau-slope.png"><img src="https://usf-cs360-2017.github.io/lectures/Labs/basics/lab-tableau-slope.png" width="100%"></a>

Here are a few hints on where to start:

  - You can pull out a "card" that lets you select specific events to show. Click the "Show/Hide Cards" button (looks like boxes plus a bar chart) and select the "Filters" submenu and then "Event" from there. You can choose any subset of events to show.

  - After assigning "Survey Rank" to color, you can right-click the color icon next to it and select "Add Quick Table Calculation..." to color by the difference in ranks. In the example above, blue lines increase in rank, and red lines decrease in rank. The stronger the color, the more dramatic the change.

Since this is an optional exercise, you do *not* need to submit an image of this in Canvas.

### D3 Inverted Bars

Make sure you know how to take screen shots on your system, and then open the following example in BlockBuilder.org:

<http://blockbuilder.org/sjengle/1e23258249638a508426470a48ff2924>

Try to modify the code to recreate the following example:

<a href="https://usf-cs360-2017.github.io/lectures/Labs/basics/lab-d3-advanced.png"><img src="https://usf-cs360-2017.github.io/lectures/Labs/basics/lab-d3-advanced.png" width="100%"></a>

Specifically, you must:

1. Change the color of the bars. See `style.css` for what you must change.

2. Move the text area to the lower-left corner of the SVG. This process will be similar to part 1.

3. Move the y-axis to the left side. See `chart.js` for what you must change. You want to modify the margins, the axis orientation (from left to right), and change how the axis is translated.

3. Move the x-axis to the top side. The process will be similar as moving the y-axis.

4. Change the bars to start from the top of the SVG and grow downwards (i.e. bars pointing down instead of up). In `chart.js`, you will need to modify the scale and everywhere the `y` and `height` attributes are set for the bars. (Do not forget about where the bars are updated when the text area is changed.)

5. **Change the text in the text area to include your name.**

Since this is an optional exercise, you do *not* need to submit a screenshot of this in Canvas.