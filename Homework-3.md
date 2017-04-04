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

Pending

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

Pending
