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

[first_chart.png]

In this dataset, lower stress levels (blue points) are generally associated with higher sleep quality (around 7–9), while higher stress levels (orange/red points) tend to show lower sleep quality even with similar daily step counts.

### Figure 2. Average quality of sleep by stress level

[figure2.png]

The average sleep quality decreases noticeably as the stress level increases.

## Code I Can Explain

### 1. Read a CSV file

```python
df = pd.read_csv(target_file)
