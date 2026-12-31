# How Do Daily Steps and Stress Level Affect Sleep Quality?

## About Me

I am a freshman (Student ID: 0153B027) learning how Python can be used to explore a real-world dataset.

## My Question

Are daily steps and stress level related to overall sleep quality?

## My Dataset

This project uses the **Sleep Health and Lifestyle Dataset** from Kaggle (`Sleep_health_and_lifestyle_dataset.csv`). It contains lifestyle and health records including daily steps, physical activity level, stress level, sleep duration, and quality of sleep.

## Python Tools

- Python
- pandas
- matplotlib
- seaborn

## Results

### Figure 1. Daily steps and quality of sleep

![first_chart.png](first_chart.png)

In this dataset, lower stress levels (blue points) are generally associated with higher sleep quality (around 7–9), while higher stress levels (orange/red points) tend to show lower sleep quality even with similar daily step counts.

### Figure 2. Average quality of sleep by stress level

![figure2.png](figure2.png)

The average sleep quality decreases noticeably as the stress level increases.

## Code I Can Explain

### 1. Read a CSV file

```python
df = pd.read_csv(target_file)
```

This reads the CSV file and stores the table in a pandas DataFrame called `df`.

### 2. Calculate a mean

```python
df.groupby('Stress Level')['Quality of Sleep'].mean()
```

This groups the data by `Stress Level` and calculates the average `Quality of Sleep` for each group.

### 3. Make a scatter plot

```python
sns.scatterplot(data=df, x='Daily Steps', y='Quality of Sleep', hue='Stress Level')
```

This plots daily steps on the x-axis, sleep quality on the y-axis, and uses color to show stress level.

## How I Used GenAI

I asked GenAI to help fix the file path error in Google Colab and suggest how to visualize three variables (daily steps, sleep quality, and stress level) in one chart. I then ran and checked the code myself to make sure I could explain what it did.

## What I Learned

I learned how to read a CSV file in Google Colab, calculate grouped averages, create scatter plots and bar charts, organize a GitHub repository with a `README.md`, and explain Python code in my own words.

## Notebook

[Open the Jupyter notebook](0153B027.ipynb)

## My Colab Notebook

The submitted notebook is available here:

[Open My Jupyter Notebook](https://colab.research.google.com/drive/1VeIQ4on5Ftc_-3-vhFA8sHrHLaLrsST-?usp=sharing)

> Make sure the Google Drive sharing setting is **Anyone with the link → Viewer** so the notebook can be opened by your instructor.

## Project Demonstration Video
[Watch Project Demonstration Video](https://drive.google.com/file/d/1Wg-rre9w2HWtu-Xg_ldRBV6JV3uCR-jJ/view?usp=drivesdk)

The screen recording demonstrating the GitHub README, Colab notebook, two figures, and code explanation is uploaded at: `video/project_demo.mp4`
