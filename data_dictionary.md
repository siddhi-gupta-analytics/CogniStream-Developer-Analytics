
## Proposed Dataset Structure

The CogniStream project will focus on analyzing developer productivity, focus patterns, and cognitive workload.

The following columns are proposed for the initial dataset:

| Column Name | Data Type | Description |
|---|---|---|
| Developer_ID | Integer | Unique identification number of a developer |
| Task_ID | Integer | Unique identification number of a task |
| Task_Complexity | Text | Indicates whether a task is Easy, Medium, or Hard |
| Task_Duration | Integer | Total time required to complete a task in minutes |
| Focus_Time | Integer | Time spent working with full concentration |
| Break_Duration | Integer | Total break time taken by a developer |
| Interruption_Count | Integer | Number of interruptions during work |
| Work_Hours | Integer | Total working hours in a day |
| Task_Status | Text | Indicates whether a task is Completed or Pending |

### Data Preparation Notes

- These columns are proposed and may change after dataset selection.
- Missing values and duplicate records will be checked.
- Data types will be verified before analysis.
- Invalid or inconsistent values will be handled during preprocessing.
- Actual dataset details will be updated after receiving the dataset from team members.
