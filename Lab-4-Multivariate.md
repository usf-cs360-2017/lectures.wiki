You will practice cleaning data in preparation for [[Homework 2]] using [Trifacta Wrangler](https://www.trifacta.com/). 

:rotating_light: If you are speaking next week and do not have a topic listed on the [[Talk Schedule and Topics]] page, please post a topic on Piazza ASAP.

## Submission

You must submit 1 to 2 image files in Canvas under the [Lab 4 Multivariate](https://usfca.instructure.com/courses/1566061/assignments/6642209) assignment. The lab requirements are due at the end of class, but submission will technically be open until 11:59pm.

## Requirements

You must first wrangle the homework 2 data file into a usable format using Trifacta Wrangler to earn 8/10 points. To earn the last 2 points for 10/10, you must then visualize your new dataset in Tableau.

### Part 1 - Wrangle Data

1. Download and install [Trifacta Wrangler](https://www.trifacta.com/). It is free for both Mac and Windows, but does require you to register and maintain an Internet connection. 

2. Download the Excel file being used in [[Homework 2]] to your system. 

3. Import the Excel file into Wrangler and create a new flow.

4. Try to replicate the results from class. This includes:

  - Make sure to `drop` all but a handful of columns.
  - Make sure to `rename` the remaining columns to something useful. 
  - Make sure to only `keep` the rows for state `CA`. 
  - Make sure to `derive` at least one column based on `tier_name` (such as whether it is for-profit or not-for-profit, public or private, two-year or four-year).
  - Make sure to `replace` values to fix the formatting for at least two numerical columns. 
  - Make sure you have no mismatches and missing data.

5. Generate the results as a CSV, JSON, and TDE (which can be opened directly in Tableau) file.

6. When complete, click the "View Summary" button and then the "View Recipe" button. Take a screenshot of your window with both the summary and recipe visible. 

  <details><summary><b>View Example</b></summary><img src="https://usf-cs360-2017.github.io/lectures/Labs/multivariate/results.png" width="100%"></details>

7. [Submit your screenshot in Canvas](https://usfca.instructure.com/courses/1566061/assignments/6642209). 

Once complete, you will earn 8/10 for the lab.

### Part 2 - Visualize Data

1. Open the TDE file. It should open up Tableau automatically with your wrangled data.

2. Generate a simple visualization (it does not have to be a multivariate visualization). 

3. Annotate USF and export an image of your visualization (a dashboard is recommended if you need legends). 

  <details><summary><b>View Example</b></summary><img src="https://usf-cs360-2017.github.io/lectures/Labs/multivariate/scatter.png"></details>

4. [Submit your screenshot in Canvas](https://usfca.instructure.com/courses/1566061/assignments/6642209). 

Once complete, you will earn 10/10 for the lab.


  