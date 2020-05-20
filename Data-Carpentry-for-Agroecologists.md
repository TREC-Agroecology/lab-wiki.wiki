_This page serves as the working syllabus for the Agronomic Problems independent study for data management and analysis. Each week you will complete an assignment noted on this page. Your response to the assignment should be uploaded as commits to a personal GitHub repository ("repo"). I will be available for help, as needed, but will otherwise be monitoring your repo and commenting directly on your code or in the "Issues" tab._ 

## Week 1 - Set up

### Readings
- https://github.com/TREC-Agroecology/lab-wiki/wiki/GitHub-Workflow

### Assignment
- Set up 'Command Prompt', 'Git bash', or 'Terminal' on your machine. Be sure that is accepts the command `git`.
- Set up a new repo on GitHub from your username (eg., `brymz/ag-problems-semester`). Email me the link to your repository.
- Open an issue in your repository with a name like `Week1-Assignment`. You may need to set up the issue feature in `Settings` by checking the `Issues` box in `Features` Add your list of tasks for the week like:
```
- [ ] Email Zack the link to this repo
- [ ] Upload a data file
```
- Upload a data file that you plan to work with to the repo
- If you have trouble, describe your problem in this week's issue and tag me `@brymz`.
- If everything works well, tag me with a message that you are done for the week and close the issue.

## Week 1 - Tidy Data

### Readings
- https://www.tandfonline.com/doi/full/10.1080/00031305.2017.1375989
- Lessons 1-3 from https://datacarpentry.org/spreadsheet-ecology-lesson/

### Prep for meeting
- Have your data set in `.csv`
- Link your data set to a GitHub repository
- Install RStudio

### Exercises to do in meeting
1) Find poor data organization and formatting
2) List findings as `Issue`
2) Make revisions to data
3) Make `Pull Request` with revisions

## Week 2 - Data Management (`select()`, `filter()`, `mutate()`)

### Reading
- https://datacarpentry.org/semester-biology/readings/R-data/

### Prep for meeting
- Install R Studio
- Install `"tidyverse"`
- Set up R script
```
library(tidyverse)
data <- read_csv("your_data_file.csv")
```

### Exercises in meeting
- Select columns
- Filter conditions
- Modify data

## Week 3 - Data Management (`group_by()`, `summarize()`)

### Reading
- https://datacarpentry.org/semester-biology/readings/R-data/

### Prep for meeting
- Confirm understanding of week 2 functions
- Familiarize yourself with data and choose treatment groups

### Exercises in meeting
- Group data by treatments
- Produce a summary table of treatment results