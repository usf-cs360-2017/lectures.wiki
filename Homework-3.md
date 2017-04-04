# Geospatial Data Visualization

For this homework assignment, you must use a geospatial data visualization technique to visualize data from the "311 Tree Maintenance Requests" dataset.

The techniques allowed for this homework include: non-proportional symbol map, proportional symbol map, choropleth, or hexbin map.

## Dataset

We will use the 311 Tree Maintenance dataset for this homework assignment:

:link: <https://data.sfgov.org/City-Infrastructure/Tree-Maintenance-2016/d9d2-cuwu> 

Only tree maintenance requires are included. Requests marked as transferred, canceled, duplicated, or invalid were removed. Requests without valid GPS coordinates, district, or neighborhood information were also removed.

However, 311 is going to update the dataset soon and it will be unavailable during that time. Instead of working with the dataset directly, I encourage you to download either the CSV or JSON file to include in your repository.

## Boundaries

You should show some district or neighborhood boundaries (or both) no matter which visualization technique you choose. However, some techniques will work better with different underlying boundaries.

### District Boundaries

The supervisor district boundaries can be downloaded at:

:link: <https://data.sfgov.org/Geographic-Locations-and-Boundaries/Supervisor-Districts-as-of-April-2012/xz9b-wyfc>

These *should* match the supervisor districts listed in the data file.

### Neighborhood Boundaries

The SF neighborhood boundaries are more tricky, as there are multiple conflicting definitions of a "neighborhood" available. It looks like the following set of boundaries are the closest match to the ones used by 311:

- [SF Find Neighborhoods](https://data.sfgov.org/Geographic-Locations-and-Boundaries/SF-Find-Neighborhoods/pty2-tcw4): Created by the Office of Neighborhood Services for use with the SF Find tool.

If you use the above file, keep in mind that there are no boundaries defined for the "Fisherman's Wharf" and "St. Mary's Park" neighborhoods. Everything else should match one of the boundaries exactly.

If you are not trying to match the neighborhood names to the data file, then you can use any of the neighborhood boundaries available. Other options include:

- [Neighborhood Groups](https://data.sfgov.org/Geographic-Locations-and-Boundaries/Neighborhood-Groups-Map/iacs-ws63): Created by the Department of City Planning.

- [Analysis Neighborhoods](https://data.sfgov.org/Geographic-Locations-and-Boundaries/Analysis-Neighborhoods/p5b7-5n3h): Created by the Department of Public Health and the Office of Housing and Community Development by grouping 2010 Census tracts.

- [Realtor Neighborhoods](https://data.sfgov.org/Geographic-Locations-and-Boundaries/Realtor-Neighborhoods/5gzd-g9ns): Created by the San Francisco Association of Realtors (SFAR).

You may use the same projection provided in lecture for the San Francisco region.

## Grade Breakdown

| Letter | Requirement |
|:------:|:------------|
| C      | Static visualization with projected district or neighborhood base map. |
| B      | C-level requirements plus details-on-demand interactivity. |
| A      | B-level requirements plus zoom, filter, or brush interactivity. |

No matter which technique you choose, you must prototype the technique, create a D3 version complete with legends (if appropriate), and create a professional website presenting your findings. See the [Requirements](#requirements) section for more details.

## Submission

Click the GitHub Classroom link below to create a private GitHub repository for this homework within the `usf-cs360-2017` organization:

:link: https://classroom.github.com/assignment-invitations/4c2dd1095848a6b8be3dc1e54a3b05b3

You must use this repository and GitHub pages to host your visualizations on the web, and submit a link to your GitHub pages website in Canvas at:

:link: https://usfca.instructure.com/courses/1566061/assignments/6642253

See Canvas for the homework deadline. Please make sure you submit a link to your WEBSITE, which will be in the format:

```
https://usf-cs360-2017.github.io/homework3-username
```

Replace `username` with your GitHub username. You can submit this link in Canvas immediately after creating your repository using the GitHub Classroom link above, and continue working on the homework up until the deadline.

:warning: Late homework will not be accepted.

## Feedback

After the homework submission deadline, Canvas will automatically assign you 3 submissions to provide peer feedback. Your feedback is due THAT week, so make sure you have one hour of time between the Monday and Friday of the homework deadline. See the [[Homework]] page for details.

## Requirements

The amount of interactivity you implement will determine whether you earn an A-level, B-level, C-level, or lower grade. The additional context you provide will determine whether you earn a minus, normal, or plus letter grade. See below for details.

### D-Level Functionality

Failure to fully complete C-level functionality will result in at most a D-level (D-, D, D+) grade.

### C-Level Functionality

To earn a C-level (C-, C, C+) grade, you must visualize this dataset as a choropleth, proportional symbol map, or a non-proportional symbol map (including a basemap with either SF districts or neighborhoods). Here are some hints for each technique:

- **Non-Proportional Symbol Map:** This option should show the location of every individual request made. You will need to properly parse the "Point" column, and can use any underlying boundary map. You should encode an additional piece of information using color, and show a color legend. You may decide what information you encode by color. For example, you can color by the "Source", "Request Type", "Opened", or "Status" columns. Also, consider how to use shape, stroke, and opacity of the symbols effectively.

- **Proportional Symbol Map:** You will need to nest and rollup the data by either district or neighborhood, and visualize some kind of count or ratio using the size of each symbol. (You should also provide a size legend too.) You should choose the appropriate underlying boundary map based on your choice. You will also need to calculate the "center" of that region to place each the symbol. You should be able to use [`d3.geoPath.centroid()`](https://github.com/d3/d3-geo/blob/master/README.md#path_centroid), but it might be easier to just [find the bounding box](http://stackoverflow.com/questions/12062561/calculate-svg-path-centroid-with-d3-js) for a region and calculate the center pixel location.

- **Choropleth Map:** You will need to nest and rollup the data by either district or neighborhood. You should choose the appropriate underlying boundary map based on your choice. You should also provide a color legend. You may also want to consider using a threshold scale instead of a linear scale. Consider what color scales make the most sense for your data, and how to use color (or lack thereof) for the other map components (such as boundaries between regions).

Choose whichever technique you are more interested in---all are worth the same amount of points.

### B-Level Functionality

To earn a B-level (B-, B, B+) grade, you must complete the C-level requirements and implement details-on-demand interaction. For example, show details when the mouse hovers over a region and/or symbol. You should implement this in base D3---please do not use a tooltip library. 

Your details should be readable and informative. Think about which details will be useful, and adjust the formatting of the text as appropriate. 

### A-Level Functionality

To earn a B-level (B-, B, B+) grade, you must complete the B-level requirements and either (1) zooming and panning, (2) filtering, or (3) brushing. Choose only one type of additional interactivity to implement. 

Zooming and panning will work with any visualization type, but can be tricky to properly scale the size of symbols. Here are some examples specific for maps for zooming/panning:

- [Zoomable Geography](http://bl.ocks.org/mbostock/2374239)
- [Zoom to Bounding Box II](http://bl.ocks.org/mbostock/9656675)
- [Zoom to Bounding Box](http://bl.ocks.org/mbostock/4699541)

For brushing or filtering, you will need to be creative. You should choose a column in the dataset with semi-categorical information (or a date/time column), and then how you want to control which information is brushed/filtered. You could add a linked visualization to control what information is brushed or filtered, or add HTML form controls to your page to control this. See the following blocks for examples:

- [SVG Controls](https://github.com/mbostock/d3/wiki/SVG-Controls)
- [Sortable Bar Chart](http://bl.ocks.org/mbostock/3885705)
- [Dispatching Events](http://bl.ocks.org/mbostock/5872848)

Alternatively, if you use a non-proportional symbol map, you could brush/filter other points based on a characteristic of a clicked symbol. For example, if you clicked on a symbol that was opened in April, you could brush all other symbols that occurred in April. 

### Plus/Minus Letter Grades

The following will determine whether you earn a minus, normal, or plus letter grade:

- For a minus-level letter grade (A-, B-, or C-):
  - Properly submit a D3 visualization on time meeting the minimum requirements.

- For a normal-level letter grade (A, B, or C):
  - Include a 1 paragraph (3-5 sentence) writeup about the data (do not plagiarize; properly attribute any text that you did not write yourself).
  - Include a 1 paragraph (3-5 sentence) writeup about how to interpret your visualization.
  - Include a 1 paragraph (3-5 sentence) writeup about what you can learn about that data from your visualization.

- To earn a plus-level letter grade (A+, B+, or C+):
  - Carefully annotate and customize your D3 visualization. This includes adding legends, labels, highlighting interesting data points in your D3 visualization.
  - Create a **professional** website with clear headings, an author bio and photo, and a customized style.

The goal is to have a single professional webpage that provides users all the context necessary to understand the data being visualized. Think about a professional blog post, or even a newspaper/magazine article!
