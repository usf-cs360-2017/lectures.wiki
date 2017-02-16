# Multivariate Data Visualization

For this homework assignment, you must use a multivariate data visualization technique to visualize data from the "Mobility Report Card" study.

The techniques allowed for this homework include: bubble plot, normalized heatmap, scatterplot matrix, or parallel coordinates.

## Dataset

You must visualize the "[Online Data Table 2: Baseline Cross-Sectional Estimates by College](http://www.equality-of-opportunity.org/data/)" table from the "[Mobility Report Cards: The Role of Colleges in Intergenerational Mobility](http://www.equality-of-opportunity.org/college/)" study by Chetty, Friedman, Saez, Turner, and Yagan (2017) at the [Equality of Opportunity Project](http://www.equality-of-opportunity.org/).

Using whichever tool you prefer, download the data and filter for these conditions:

- **Rows:** Only focus on universities from the state of California.

- **Columns:** Keep the `name` and `tier_names` columns. Select 4 to 8 other numerical columns (NOT including the `super_opeid`, `type`, `tier`, `iclevel`, `region`, `cz`, `cfips`, or `multi` columns) that you want to visualize. Download the Readme PDF for details on the meaning of each column.

  :bulb: How many columns you should select depends on the technique you decide to implement.

If you plan to encode the `tier_names` using color, I recommend you perform some grouping to reduce the number of categories to a manageable amount.

## Grade Breakdown

You must choose **exactly one** of the following multivariate visualization techniques to prototype and implement in D3 (using either version 3 or version 4). The technique you choose will determine your possible score:

| Letter | Technique | Columns |
|:------:|:----------|:--------|
| C | Bubble Plot | 4 |
| B | Normalized Heatmap | 5 - 8 |
| A | Parallel Coordinates -or- Scatterplot Matrix | 5 - 8 |

No matter which technique you choose, you must prototype the technique, create a D3 version complete with legends, and create a professional website presenting your findings.

## Submission

Click the GitHub Classroom link below to create a private GitHub repository for this homework within the `usf-cs360-2017` organization:

:link: <https://classroom.github.com/assignment-invitations/386535cee172daacf99585b937c0851b>

You must use this repository and GitHub pages to host your visualizations on the web, and submit a link to your GitHub pages website in Canvas at:

:link: <https://usfca.instructure.com/courses/1566061/assignments/6642251>

See Canvas for the homework deadline. Please make sure you submit a link to your WEBSITE, which will be in the format:

```
https://github.com/usf-cs360-2017/homework2-username/
```

Replace `username` with your GitHub username. You can submit this link in Canvas immediately after creating your repository using the GitHub Classroom link above, and continue working on the homework up until the deadline.

:warning: **Late homework will not be accepted.**

## Feedback

After the homework submission deadline, Canvas will automatically assign you 3 submissions to provide peer feedback. Your feedback is due THAT week, so make sure you have one hour of time between the Monday and Friday of the homework deadline. See the [[Homework]] page for details.

## Detailed Requirements

The technique you choose will determine whether you earn an A-level, B-level, C-level, or lower grade. However, the following will determine whether you earn a minus, normal, or plus letter grade:

- For a minus-level letter grade (A-, B-, or C-):
  - Create a prototype and D3 visualization using the subset of the data and technique you selected. 
  - Both visualizations should not exceed 960 pixels wide, but may vary in height. 
  - Both visualizations should be placed on the **same** webpage.

- To earn a normal-level letter grade (A, B, or C):
  - Include a 1 paragraph (3-5 sentence) writeup about the data (do not plagiarize; properly attribute any text that you did not write yourself).
  - Include a 1 paragraph (3-5 sentence) writeup about how to interpret your visualization.
  - Include a 1 paragraph (3-5 sentence) writeup about what you can learn about that data from your visualizations.

- To earn a plus-level letter grade (A+, B+, or C+):
  - Carefully annotate and customize your D3 visualization. This includes adding legends, labels, highlighting interesting data points in your D3 visualization. 
  - Create a **professional** website with clear headings, an author bio and photo, and a customized style. 

The goal is to have a single professional webpage that provides users all the context necessary to understand the data being visualized. Think about a professional blog post, or even a newspaper/magazine article!

:+1: I *might* advertise really good submissions on Twitter and the VGL website!

### D-Level Functionality

Failure to fully complete C-level functionality will result in at most a D-level (D-, D, D+) grade.

### C-Level Functionality

To earn a C-level (C-, C, C+) grade, you must visualize all the rows and 4 columns using a bubble map. Each row in your data should be represented by a circle in your bubble chart. 

Prototype your bubble chart in Tableau, then implement it in D3. The two do not need to be exactly the same. Remember what types of data work well for position, size, and color. Consider how to deal with overlapping circles (make semi-transparent, use open-circle (stroke-only) or other shapes instead of circles, and make sure to include legends where appropriate.

### B-Level Functionality

To earn a B-level (B-, B, B+) grade, you must visualize all the rows and 5 to 8 columns using a normalized heatmap. Each row in your data should be represented by a row in your heatmap.

Since each column represents numbers on different scales, you need to normalize each column prior to visualizing using the "Rescaling" method from the [Feature Scaling](https://en.wikipedia.org/wiki/Feature_scaling) wikipedia page. You should do this before importing the data into Tableau or D3. You can use any language or application you prefer for the data processing.

Prototype your heatmap in Tableau, and then implement it in D3. The two do not need to be exactly the same. Consider how to sort the rows and columns, how to add legends and annotations (especially for normalized data), and what type of color scale to use.  

### A-Level Functionality

To earn a B-level (B-, B, B+) grade, you must visualize all the rows and 5 to 8 columns using either a scatterplot matrix or parallel coordinates. In both cases, you should consider how to use color to encode extra information.

If you are creating a scatteplot matrix, prototype your visualization in Tableau then implement it in D3. If you are creating parallel coordinates, prototype your visualization in [RAWGraphs](http://app.rawgraphs.io/) and implement it in D3. The prototype and D3 visualization do not need to be exactly the same. Consider how to order the row and columns being visualized, how to label and annotate, and whether legends are necessary. If you are feeling adventurous, also consider making your visualizations interactive. 
