## Dataset Selection and Preparation Plan

### 1. Dataset Requirements
We will look for a dataset that can help us study developer
productivity, focus time, and cognitive load.

Useful fields include:
- Task duration and completion status
- Task complexity
- Number of interruptions
- Break duration
- Focus time

### 2. Source Selection
We will compare available datasets based on relevance,
completeness, and usage license. We will record the source
link before selecting a dataset.

If no suitable public dataset is available, we will consider
using simulated data and clearly label it as simulated.

### 3. Data Quality Checks
After receiving the dataset, we will:
- Check for missing values and duplicate rows.
- Verify column names, data types, and time units.
- Check for invalid values, such as negative task duration.

### 4. Next Steps
- Finalize the dataset with the team.
- Update the data dictionary to match the selected dataset.
- Prepare the cleaned data for Python and SQL analysis.

## Dataset Follow-up and Team Coordination

- Ask the dataset team to share the source link, available columns, and expected delivery date.
- Once the dataset arrives, check whether it includes task duration, focus time, breaks, and interruptions.
- If key fields are missing, discuss with the team whether to revise the analysis or use clearly labeled simulated data.
- Update the data dictionary before starting data cleaning.

## Data Quality Checks Before Analysis

Once the dataset is available, we will:

- Check for missing values and duplicate records.
- Verify the data types and time units.
- Flag negative task durations or interruption counts.
- Check whether focus time and break time fit within the total work time.
- Record any cleaning decisions before starting the analysis.
