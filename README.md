# FireRoading

Final group project for MIT 15.053: a mixed-integer optimization model that builds a multi-semester MIT class plan for a student. The companion website is in `farooqashar/fireroading_front_end`.

Presentation slides: https://docs.google.com/presentation/d/1DrC0H4tGhan1NOEuijiq_gHCOO4q2kRBGi5ZGLW7D04/edit#slide=id.g8641a476e9_0_21

## What it does

- Collects course data (hours, rating, units, offered terms, prerequisites, schedule, HASS/GIR flags) for 54 subjects relevant to Course 6-14, Course 2 and a Japanese minor from the public FireRoad API
- Models each subject/semester choice as a binary variable over 8 semesters (JuMP + Gurobi)
- Constraints: each class taken at most once, prerequisites satisfied, offered in the chosen term, no time overlaps, min/max hours per semester, blocked time slots, GIR and HASS requirements, units beyond GIRs, and major/minor requirements
- Two objectives:
  - `fireroading_julia_max_util.ipynb`: maximize total class rating
  - `fireroading_julia_lambda.ipynb`: trade off rating against weekly hours with a weight `lambda`
- Student inputs (class year, major/minor option, classes already taken, hour limits) are set in a user input cell in each notebook

## Tech stack

- Julia 1.5 notebooks with JuMP, DataFrames, CSV and Gurobi
- Python 3 notebook with requests and pandas for data collection

## Run locally

1. Install Jupyter, Julia with the `IJulia`, `JuMP`, `DataFrames`, `CSV` and `Gurobi` packages, and a Gurobi license.
2. Start Jupyter in this folder and open one of the Julia notebooks:

   ```bash
   jupyter notebook
   ```

3. Edit the user input cell and run all cells. The notebooks read `fireroading_updated_prereq_v5.csv` from the current directory.

`fireroading_python_data.ipynb` regenerates the course data; it fetches from `https://fireroad.mit.edu/courses/lookup/<subject>` and has absolute local file paths that need updating.

## Files

```
fireroading_python_data.ipynb        Fetch course data and build prerequisite/schedule arrays
fireroading_julia_max_util.ipynb     Model: maximize total rating
fireroading_julia_lambda.ipynb       Model: rating vs. hours trade-off
fireroading_updated_prereq_v*.csv    Course data versions (v5 is used by the models)
class_data.xlsx                      Course data spreadsheet
julia_presentation_example.html      HTML export of the max-utility notebook
15_053_FireRoading_Group_4_Final (1).pdf   Final report
```
