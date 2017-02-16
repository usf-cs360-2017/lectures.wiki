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

:link: Pending

You must use this repository and GitHub pages to host your visualizations on the web, and submit a link to your GitHub pages website in Canvas at:

:link: https://usfca.instructure.com/courses/1566061/assignments/6642251

See Canvas for the homework deadline. Please make sure you submit a link to your WEBSITE, which will be in the format:

```
https://github.com/usf-cs360-2017/homework2-username/
```

Replace `username` with your GitHub username. You can submit this link in Canvas immediately after creating your repository using the GitHub Classroom link above, and continue working on the homework up until the deadline.

:warning: **Late homework will not be accepted.**

## Feedback

After the homework submission deadline, Canvas will automatically assign you 3 submissions to provide peer feedback. Your feedback is due THAT week, so make sure you have one hour of time between the Monday and Friday of the homework deadline. See the [[Homework]] page for details.

## Detailed Requirements

Create a prototype and D3 visualization using the subset of the data and technique you selected. These should not exceed 960 pixels wide, but may vary in height. Place both of these on the **same** webpage, and submit a link in Canvas. This will earn you a minus-level letter grade (e.g. C-, B-, or A-) depending on which technique you selected.

To earn a non-minus letter grade (C, B, A), you must include a 1 paragraph (3-5 sentence) writeup about the data (do not plagiarize; properly attribute any text that you did not write yourself), a 1 paragraph (3-5 sentence) writeup about how to interpret your visualization, and finally a 1 paragraph (3-5 sentence) writeup about what you can learn about that data from your visualizations.

To earn a plus letter grade (C+, B+, A+), you must make carefully annotate and customize your D3 visualization. This includes adding legends, labels, highlighting interesting data points in your D3 visualization. Furthermore, you must submit a **professional** website with clear headings, an author bio and photo, and a customized style. 

:+1: I *might* advertise really good submissions on Twitter and the VGL website!

### D-Level Functionality

Failure to fully complete C-level functionality will result in at most a D-level (D-, D, D+) grade.

### C-Level Functionality

Pending

### B-Level Functionality

To earn a B-level (B-, B, B+) grade, you must visualize all the rows and 5 to 8 columns using a normalized heatmap. Each row in the heatmap should represent a row in your data subset.

Since each column represents numbers on different scales, you need to normalize each column prior to visualizing using the "Rescaling" method from the [Feature_scaling](https://en.wikipedia.org/wiki/Feature_scaling) wikipedia page. You should do this before importing the data into Tableau or D3. You can use any language or application you prefer for the data processing.

Prototype your heatmap in Tableau, and then implement it in D3. The two do not need to be exactly the same. Consider how to sort the rows and columns, how to add legends and annotations (especially for normalized data), and what type of color scale to use.  

### A-Level Functionality

Pending

<http://app.rawgraphs.io/>