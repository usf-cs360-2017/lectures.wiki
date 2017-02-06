# Basic Charts

For this homework assignment, you must visualize the SFPD incidents dataset using various basic visualization techniques using Tableau and D3.js.

## Dataset

You will visualize the "SFPD Incidents" datasets for the entire month of December 2016. It can be downloaded at: 

<https://data.sfgov.org/Public-Safety/SFPD-Incidents-December-2016/mrx7-9t8b>

It includes 8 columns and 12,609 rows. It is a fairly large dataset, but you'll focus on only parts of it in your visualizations. 

## Grade Breakdown

The grade for this homework will be broken down as follows:

| Letter | Requirement |
|:------:|:------------|
| D | Prototype 3 visualizations in Tableau. |
| C | Implement one of your Tableau visualizations in D3. |
| B | Implement two of your Tableau visualizations in D3. |
| A | Implement three of your Tableau visualizations in D3. |

The teacher assistants have leeway to assign a + or - grade depending on how well you completed the required functionality and whether you properly submitted your assignment. For example, if you complete B-level functionality, the TAs will determine whether you earned a B-, B, or B+ letter grade.

:hourglass: *In general, homework assignments are designed such that achieving a D- to D+ requires minimal effort, C- to C+ requires some effort, B- to B+ requires moderate effort, and A- to A+ requires significant effort.

:warning: **You may not earn credit for higher letter grades until you have completed the requirements for lower letter grades.**

## Submission

Click the GitHub Classroom link below to create a private GitHub repository for this homework within the `usf-cs360-2017` organization:

:link: <https://classroom.github.com/assignment-invitations/c5177dd9dc1600c4cc838178b930ad58>

You must use this repository and GitHub pages to host your visualizations on the web, and submit a link to your GitHub pages website in Canvas at:

:link: <https://usfca.instructure.com/courses/1566061/assignments/6642250>

See Canvas for the homework deadline. Please make sure you submit a link to your **WEBSITE** (i.e. `usf-cs360-2017.github.io/...`)and not your REPOSITORY (i.e. `github.com/usf-cs360-2017/...`).

:warning: **Late homework will not be accepted.**

## Feedback

After the homework submission deadline, Canvas will automatically assign you 3  submissions to provide peer feedback. Your feedback is due THAT week, so make sure you have one hour of time between the Monday and Friday of the homework deadline.

See the "[How do I submit a peer review to an assignment](https://guides.instructure.com/m/4212/l/54363-how-do-i-submit-a-peer-review-to-an-assignment)" Canvas guide for details.

Your feedback must be professional and constructive. Here are some general guidelines:

  - Write substantive comments. Aim for 3 to 5 sentences per visualization and 20 minutes per assignment at a minimum. For example, "Good job!" alone does <em>not</em> qualify.

  - If there is something you like about the visualization, be specific about why you liked it (for example, did it help you learn something) and use appropriate visualization terminology. For example:

    > "I really liked your diverging color scale for the values. It helped me find the maximum and minimum values more quickly, and the results were a little surprising."

    > "I found the annotations on the first visualization easy to read and understand, without being distracting from the data. Where did you find that font?"

  - If there is something you do not like about the visualization, be specific about why you did not like it and provide an example of what else the person could try. For example:

    > "I do not personally care for the color choice on the second visualization&mdash;it is hard to tell the difference between <var>a</var> and <var>b</var> and color <var>c</var> seems way more prominent than the others. Did you consider using <var>x</var> from colorbrewer2.org instead and making the annotations lighter gray?"

Keep in mind the [[student code of conduct|Syllabus#student-conduct]] that you must adhere to in this (and all USF) classes.

## Detailed Requirements

Create one image (or SVG) per visualization. Each image should be no more than 960 by 500 pixels. You can decide whether to place multiple images on the same webpage, or link to separate webpages each with a single visualization.

See below for the detailed requirements for each letter grade level.

### D-Level Functionality

Prototype basic visualizations of the dataset using Tableau. Specifically:

- [ ] Create at least **three different visualizations**. (You should have three different sheets in Tableau, and export three different images from Tableau to include on your website.)

- [ ] Use at least **two different encodings** from the following list: 
  - Encode data using points (includes a scatter plot).
  - Encode data using bars (includes horizontal bars, vertical bars, stacked bars, grouped bars, small multiple bars, and histograms).
  - Encode data using lines (includes line, multi-series lines, small multiple lines, and slope graphs).
  - Encode data using area (includes area, stacked area, small multiple areas).
  - Encode data using heatmaps or pie charts.

  You are welcome to try both a stacked bar and grouped bar, but these do not count as two different encodings in the list above.  

- [ ] Use at least **two different perspectives** of the data. This means you are looking at different parts of the dataset. For example, try grouping by weekday for one visualization and category in another.

- [ ] For each visualization, **include a caption** that includes your name, and a brief summary of what you can learn about the data using this visualization.

Export your Tableau visualizations as static images and include them on your homework submission website under the "Prototypes" heading. 

I recommend you use the Dashboards feature in Tableau to make sure your images will fit within 960 by 500 pixels and the legend and caption are clearly visible.

### C-Level Functionality

Implement one of your Tableau prototypes in D3. Specifically:

- [ ] Use the same visualization technique and data as one of your Tableau visualizations. (Required)

- [ ] Try to match as much of the design as possible. This includes colors, grid lines, tick labels, sort order, and so on. (Ideal)

- [ ] Include any captions, titles, and legends in your D3 visualization that were in your Tableau prototype. (Optional)

Make sure your SVG is no larger than 960 by 500 pixels in size.

You only have to complete the required functionality to satisfy this grade level requirements, but must meet the optional requirements before moving on to the next grade level.

### B-Level Functionality

The same requirements as the C-Level functionality, except for a second Tableau prototype.

You only have to complete the required functionality to satisfy this grade level requirements, but must meet the optional requirements before moving on to the next grade level.

### A-Level Functionality

The same requirements as the B-Level functionality, except for a third Tableau prototype.

## Hints

- In Tableau, you can group together categories. Just click the categories you want to group, and select the paperclip icon to group them together. This will create a "Column Name (group)" dimension, and you can click that to edit the groupings and group names. This is especially helpful if there are many categories with very few items.

- In Tableau, you can export the data specific to each worksheet. I recommend you use that data for each of your D3 visualizations to make things easier. For example, if you group by weekday in one of your Tableau worksheets, you can export a dataset grouped by weekday to use in your D3 visualization. 

- Keep in mind that showing data grouped by district may be misleading, since the districts do not have equal populations or areas. (I was not able to find population numbers or number or police officers per district/station.) It is still interesting to see, but you cannot conclude crime is more or less likely in one district versus the other without knowing more ground truth.

- The visualization should be your unique take on the dataset. However, there are a *lot* of D3 examples on the web that you are welcome to reference. Just be sure to properly cite your references and avoid copying/pasting large chunks of code without attribution. 

- DO NOT VISUALIZE THIS ON A MAP. We'll get to map visualizations later.
