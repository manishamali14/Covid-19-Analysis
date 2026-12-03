# COVID-19 Data Analysis

## About the project

This is an exploratory data analysis project on COVID-19 data from 22 January to 27 July 2020. I wanted to see how the virus spread around the world during the first few months of the pandemic. I looked at how confirmed cases, deaths and recoveries changed over time, which days had the highest numbers, which countries were affected the most and how the WHO regions compared with each other.

## Dataset

I used two files from a COVID-19 dataset on Kaggle.

**day_wise.csv** has the global totals for each day. It has 188 rows and 12 columns.

**full_grouped.csv** has the daily numbers for every country. It has 35,156 rows, 10 columns and covers 187 countries.

## Requirements

To run this project you need:

1. Python 3
2. Jupyter Notebook or a Kaggle notebook
3. The pandas, NumPy and Matplotlib libraries
4. The two CSV files listed above

## Tools and technologies

I used Python with pandas and NumPy to clean and analyse the data, and Matplotlib to make the charts. I wrote and ran everything in a Kaggle notebook.

## Process

**1. Loading the data**

I loaded both CSV files into pandas DataFrames.

**2. Cleaning the data**

The data was already in good shape, so I kept the cleaning simple. I checked for missing values, duplicate rows and negative totals, and found none. I changed the Date column to datetime so I could work with it properly.

I found two rows in full_grouped where deaths and recoveries added up to more than the confirmed cases. These were Liechtenstein on 23 June 2020 and Uganda on 20 July 2020. I set their recoveries to confirmed minus deaths and recalculated active cases. Some daily values for new deaths and new recoveries were negative. I kept them because they are reporting corrections and not mistakes. No rows were removed.

**3. Analysis**

I calculated the global totals, the death rate and the recovery rate. Then I found the peak days for new cases, deaths and recoveries. I also worked out a 7 day average to see the overall trend in daily cases.

**4. Visualisation**

I made line charts for cumulative cases, daily cases, the 7 day trend and daily deaths. I made bar charts for the top 10 countries by cases, the top 10 countries by deaths and the WHO regions.

## Insights

1. By 27 July 2020 there were 16,480,485 confirmed cases, 654,036 deaths and 9,468,087 recoveries worldwide.

2. The death rate was 3.97% and the recovery rate was 57.45% on the last day. The death rate dropped slightly in the last week while the recovery rate went up.

3. Cases grew slowly until March and then grew much faster from April onwards. Daily cases were still going up at the end of July, so the pandemic was not slowing down yet.

4. The highest number of new cases (282,756) and new deaths (9,966) were both on 23 July 2020.

5. The highest number of recoveries in one day was 284,394 on 2 July. This is higher than the peak in new cases, which probably means some countries reported a backlog of recoveries on that day.

6. The US, Brazil and India had the most confirmed cases. The US alone had about 4.29 million cases and 148,011 deaths.

7. Italy, France and Spain were in the top 10 for deaths but not for cases. This shows that some European countries had a lot of deaths compared with their number of cases.

8. The Americas had more confirmed cases than any other WHO region with about 8.84 million, followed by Europe with 3.30 million.

9. The UK shows only 1,437 recoveries because it stopped reporting recovered cases, so its active case number looks much higher than it really is.

This project helped me practise cleaning real data and showed me that reported numbers are not always reliable, like the UK recoveries.

## Recommendations

Based on the analysis, these are my recommendations:

1. Daily cases were still rising at the end of July, so prevention measures should not be relaxed yet.
2. The Americas had the most cases and deaths, so testing and hospital support should be focused there, especially in the US and Brazil.
3. Italy, France and Spain had high deaths compared with their cases, so it is worth studying what went wrong there to protect high risk groups in other countries.
4. The death rate was falling while recoveries went up, so countries should share treatment methods that worked.
5. Some countries reported recoveries in large batches or stopped reporting them, so reporting should follow one common standard to make data easier to compare.

## Further improvements

1. Compare countries per million people.
2. Use data after July 2020.
3. Add testing data.
4. Use Plotly for interactive charts.

## How to run

Open the notebook on Kaggle with the dataset attached and click Run All. To run it on your own computer, download the two CSV files and change the `path` variable in the first code cell to the folder where you saved them.

## Author

**Manisha Mali**

LinkedIn: [Manisha Mali](https://www.linkedin.com/in/manisha-mali-970b44129/)

Kaggle: [manishamali](https://www.kaggle.com/manishamali)
