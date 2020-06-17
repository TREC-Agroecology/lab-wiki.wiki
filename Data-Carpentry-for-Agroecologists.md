## Contents

- [Course Introduction and Structure](https://github.com/TREC-Agroecology/lab-wiki/wiki/Data-Carpentry-for-Agroecologists#course-introduction-and-structure)
- [Week 1 - Set Up](https://github.com/TREC-Agroecology/lab-wiki/wiki/Data-Carpentry-for-Agroecologists#week-1---set-up)
- [Week 2 - Data Structure](https://github.com/TREC-Agroecology/lab-wiki/wiki/Data-Carpentry-for-Agroecologists#week-2---data-structure)
- [Week 3 - Analysis Plan](https://github.com/TREC-Agroecology/lab-wiki/wiki/Data-Carpentry-for-Agroecologists#week-3---analysis-plan)
- [Week 4 - Data Management Basics](https://github.com/TREC-Agroecology/lab-wiki/wiki/Data-Carpentry-for-Agroecologists#week-4---data-management---basic)
- [Week 5 - Data Management Grouping](https://github.com/TREC-Agroecology/lab-wiki/wiki/Data-Carpentry-for-Agroecologists#week-5---data-management---grouping)
- [Week 6 - Data Visualization](https://github.com/TREC-Agroecology/lab-wiki/wiki/Data-Carpentry-for-Agroecologists#week-6---data-visualization)
- [Week 7 - Pub Quality Figures](https://github.com/TREC-Agroecology/lab-wiki/wiki/Data-Carpentry-for-Agroecologists#week-7---publication-quality-figures)
- [Week 8 - Statistics]()
- [Week 9 - Revisit Analysis Plan]()
- [Week 10 - Advanced Programming]()
- [Week 11 - Style Guide]()
- [Week 12 - Course Assessment and Project Report]()

## Course Introduction and Structure

This page serves as the working syllabus for the Agronomic Problems independent study for data management and analysis. Each week you will complete an assignment noted on this page. __Your response to the assignment should be uploaded as commits to a personal GitHub repository ("repo").__ I will be available for help, as needed, but will otherwise be monitoring your repo and commenting directly on your code or in the "Issues" tab. To mark your progress each week:

1. Open an issue in your repository with a name like `Week1-Assignment`. You may need to set up the issue feature in `Settings` by checking the `Issues` box in `Features` Add your list of tasks for the week like:
```
- [ ] Set something up in my repo
- [ ] Complete a task with the data
```
2. If you have trouble, describe your problem in the week's issue and tag me (`@brymz`). I will get back to you with feedback to continue the assignment. Repeat step 2, as needed
3. When everything works well, tag me (`@brymz`) with a message that you are done for the week and close the issue.
4. Celebrate your completion of the week's assignment.

## Week 1 - Set up

### Reading
- https://github.com/TREC-Agroecology/lab-wiki/wiki/GitHub-Workflow

### Assignment
1. Set up 'Command Prompt', 'Git bash', or 'Terminal' on your machine. Be sure that is accepts the command `git`.
2. Set up a new repo on GitHub from your username (eg., `brymz/ag-problems-semester`). Email me the link to your repository.
3. Open an issue in your repository with a name like `Week1-Assignment`. You may need to set up the issue feature in `Settings` by checking the `Issues` box in `Features` Add your list of tasks for the week like:
```
- [ ] Email Zack the link to this repo
- [ ] Upload a data file
```
4. Upload a data file (`.csv`) that you plan to work with to the repo
5. If you have trouble, describe your problem in this week's issue and tag me (`@brymz`).
6. If everything works well, tag me (`@brymz`) with a message that you are done for the week and close the issue.

## Week 2 - Data Structure

### Reading
- https://www.tandfonline.com/doi/full/10.1080/00031305.2017.1375989
- Lessons 1-3 from https://datacarpentry.org/spreadsheet-ecology-lesson/

### Assignment
1. Start a new `Wiki` page.
2. Add a section that describe the methods used to collect the data.
3. Add a section that details all of the column names used in the data.
4. Review your data with a critical eye based on the readings for well structured data. List any problems or improvements you'd like to make in this week's issue.
5. Make the appropriate changes to your data and `commit` those changes with a descriptive commit message to the repo.
the Have your data set in `.csv`

## Week 3 - Analysis Plan

### Reading
- Review your research proposal.

### Assignment
1. Consider an analysis that you would like to complete that complements or contributes to your project/thesis.
2. Describe the analysis in your issue for the week.
3. Reflect on the data that you uploaded. Does it match with your analysis plan? Is there other data that you need?
4. `Commit` additional data to the repo, as necessary, not to exceed three additional data files.
5. Complete the Week 2 assignment for the additional data files.

## Week 4 - Data Management - Basic

### Reading
- https://datacarpentry.org/semester-biology/readings/R-data/; `select()`, `filter()`, `mutate()`

### Assignment
1. Install R Studio
2. Install `"tidyverse"`
3. Set up R script
```
library(tidyverse)
data <- read_csv("your_data_file.csv")
```
4. `select` columns from your data that you will need to complete an analysis.
5. `filter` the data for some conditions appropriate for your analysis.
6. `mutate` the data to add an additional column.

## Week 5 - Data Management - Grouping

### Reading
- https://datacarpentry.org/semester-biology/readings/R-data/; `group_by()`, `summarize()`

### Assignment
1. Group data by treatments (`group_by`).
2. Produce a summary table of treatment results (`summarize`) by making an average (`mean`) and standard deviation (`sd`).

## Week 6 - Data Visualization

### Readings
- http://r4ds.had.co.nz/data-visualisation.html
- _Extra reference:_ https://ggplot2.tidyverse.org/reference/

### Assignment
1. Produce a graphic that visualizes a key element of your data from the Week 4 assignment.
2. Produce a graphic that visualizes a summarized component of your data from the Week 5 assignment.

## Week 7 - Publication Quality Figures

### Readings
- https://swcarpentry.github.io/visualization-novice/

### Assignment
1. Revise your graphics from last week to have a theme layer and other elements of a pub quality figure.
2. Produce a graphic with a `facet()` layer based on some grouped element of your data.