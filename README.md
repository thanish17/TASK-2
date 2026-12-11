# Titanic exploratory data analysis
AI & ML Internship, Task 2. This notebook studies survival by sex and passenger class and explores age, fare, and family counts in the supplied Titanic passenger dataset.

## Run in VS Code
1. Extract this project and open the extracted folder in VS Code. Keep the notebook and CSV together.
2. Install the Python and Jupyter extensions. Open the notebook, click **Select Kernel**, then **Python Environments**, and choose your Task 1 environment or another Python environment.
3. If imports are missing, insert a code cell above the first cell and run `%pip install -r requirements.txt` in the selected kernel. Restart the kernel after installation.
4. Choose **Run All** and save the notebook. The first output should show 891 passengers and 12 columns.

## Analysis
The notebook includes missing-value counts, descriptive statistics, histograms, boxplots, a Pearson correlation heatmap, group counts and survival rates. It keeps high fares and uses observed ages for age-based statistics.

342 of 891 passengers survived. Survival was 74.2% for female passengers and 18.9% for male passengers. First-class survival was 63.0%, compared with 24.2% in third class. These are descriptive comparisons.

## Files
- Titanic_Task2_EDA.ipynb: runnable analysis, charts, interpretations and interview practice
- Titanic-Dataset(1).csv: supplied passenger data
- requirements.txt: Python dependencies

## Submit
Create a separate GitHub repository for Task 2. Upload the extracted files, commit them and check that the notebook opens with its outputs. Submit the repository URL through the Submission Link in the assignment PDF during the stated submission window.
