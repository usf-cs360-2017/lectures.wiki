# Hierarchy Visualization

For this homework assignment, you must use several hierarchical visualization techniques to visualize the Java 8 API hierarchy. You may use node link layouts (traditional, dendrogram) with different edge types (straight, curved) in different coordinate systems (Cartesian/rectangular vs polar/circular), and space-filling techniques (circle packing, treemap, partition/icicle, sunburst).

## Dataset

The Java 8 API hierarchy can be downloaded as a CSV file at:

<https://gist.github.com/sjengle/bae96276eb80c0f1b61e58cef47b2529>

The parent of each node can be parsed from the `name` field in the same way the `flare.csv` file was parsed in class.

You can choose to visualize the entire tree starting at the root `java` node or one of the subtrees starting at a child node of the root (like `java.lang`, `java.awt`, `java.util`, etc.). Please choose a decent-sized subtree with height of at least 3 (excludes subtrees like `java.math` and `java.sql`). 

## Grade Breakdown

| Letter | Requirement |
|:------:|:------------|
| C      | Implement two different node link diagrams. |
| B      | C-level requirements plus two different space-filling diagrams (NOT including sunburst). |
| A      | B-level requirements plus a sunburst diagram. |

No matter which level you choose, you must implement your visualization using D3 version 4, and create a professional website presenting your findings. See the [Requirements](#requirements) section for more details. 

## Submission

Click the GitHub Classroom link below to create a private GitHub repository for this homework within the `usf-cs360-2017` organization:

:link: <https://classroom.github.com/assignment-invitations/7871123b149405e6aa172dbf20eb3fad>

You must use this repository and GitHub pages to host your visualizations on the web, and submit a link to your GitHub pages website in Canvas at:

:link: <https://usfca.instructure.com/courses/1566061/assignments/6642254>

See Canvas for the homework deadline. Please make sure you submit a link to your WEBSITE, which will be in the format:

```
https://usf-cs360-2017.github.io/homework4-username
```

Replace `username` with your GitHub username. You can submit this link in Canvas immediately after creating your repository using the GitHub Classroom link above, and continue working on the homework up until the deadline.

:warning: Late homework will not be accepted.

## Feedback

After the homework submission deadline, Canvas will automatically assign you 3 submissions to provide peer feedback. Your feedback is due THAT week, so make sure you have one hour of time between the Monday and Friday of the homework deadline. See the [[Homework]] page for details.

## Requirements

The number of techniques you implement will determine your base letter grade. The additional context you provide will determine whether you earn a minus, normal, or plus letter grade. See below for details.

**All SVGs should be under 960 pixels in width, but have no height restrictions!**

### D-Level Functionality

Failure to fully complete C-level functionality will result in at most a D-level (D-, D, D+) grade.

### C-Level Functionality

To earn a C-level (C-, C, C+) grade, you must visualize this dataset using two different node-link diagrams. Specifically:

- One visualization must use a traditional tree node layout and one must use a dendrogram layout. 
- One visualization must use straight edges and one must use curved edges.
- One visualization must be rectangular (using Cartesian coordinates) and one must be circular (using polar coordinates).
- Each node should be colored by depth. **You may not use the same color scheme as the homework example.**

Try to choose different combinations than the ones illustrated in class.

### B-Level Functionality

To earn a B-level (B-, B, B+) grade, you must implement the C-level functionality **and** two different space-filling techniques (except NOT sunbursts). Specifically:

- The area (either of the circle or rectangle) should be proportionate to the `size` attribute. 
- Each node should be colored by the `size` attribute. **You may not use the same color scheme as the homework example.**

You may choose to implement the circle packing, treemap, or partition layouts. Try to modify some of the layout parameters (such as padding) to your liking.

### A-Level Functionality

To earn a A-level (A-, A, A+) grade, you must implement the B-level functionality **and** a sunburst. Specifically:

- The area of the arcs should be proportionate to the `size` attribute. 
- Each node should be colored by the `size` attribute. **You may not use the same color scheme as the homework example.**

You need to add `path` elements for nodes instead of `rect` or `circle` elements, and use the polar coordinates and the [`arc`](https://github.com/d3/d3-shape#arc) generator in D3.

### Plus/Minus Letter Grades

The following will determine whether you earn a minus, normal, or plus letter grade:

- For a minus-level letter grade (A-, B-, or C-):

  - Properly submit your homework on time meeting the minimum requirements.

- For a normal-level letter grade (A, B, or C):

  - For each visualization you implement, include a 1 paragraph (3-5 sentence) writeup about which technique you implemented (e.g. traditional rectangular tree layout with straight edges), and one thing that is easy to determine from that specific technique (e.g. it is easy to determine the depth of each node).

  - For each visualization you implement, show tooltips on hover. You can use the code provided in class for this, or implement your own custom tooltips.

  - Create a professional website with clear headings, an author bio and photo, and a customized style.

- To earn a plus-level letter grade (A+, B+, or C+), choose to implement ONE of the following for at least one visualization:

  - Implement filtering and/or zooming for at least one visualization. These examples might be useful:

    - [Collapsible Tree](https://bl.ocks.org/mbostock/4339083)
    - [Collapsible Indented Tree](https://bl.ocks.org/mbostock/1093025)
    - [Zoomable Circle Packing](https://bl.ocks.org/mbostock/7607535)
    - [Zoomable Sunburst](https://bl.ocks.org/mbostock/4348373)
    - [Zoomable Partition](https://bl.ocks.org/mbostock/1005873)
    - [Zoomable Treemap](https://bost.ocks.org/mike/treemap/)

    Most of these examples are in D3 version 3, so you will have to adapt that code for version 4!

  - INSTEAD of tooltips on hover, try to include readable labels on at least one visualization. When there is not room for the text, you should NOT draw overlapping labels (e.g. too small circles in circle packing). These examples might be useful:

    - [Radial Dendrogram (Labeled)](https://bl.ocks.org/mbostock/4339607)
    - [Traditional Tree (Labeled)](https://bl.ocks.org/mbostock/4339184)
    - [Circle Packing (Labeled)](https://bl.ocks.org/mbostock/4063530)
    - [Circle Packing (Labeled, v4)](https://bl.ocks.org/mbostock/ca5b03a33affa4160321)
    - [Partition (Labeled)](https://bl.ocks.org/mbostock/4347473)
    - [Partition (Labeled, v4)](https://bl.ocks.org/mbostock/2e73ec84221cb9773f4c)
    - [Nested Treemap (Labeled, v4)](https://bl.ocks.org/mbostock/911ad09bdead40ec0061)

The goal is to have a single professional webpage that provides users all the context necessary to understand the data being visualized. Think about a professional blog post, or even a newspaper/magazine article!
