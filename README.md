
# Mental Health Tracker

A simple mental health tracking app built in Google Colab using Gradio, TextBlob, Pandas, and Matplotlib.
It allows you to log mood, stress, notes, generate sentiment analysis, view past entries, and visualize trends.

## Features

* Log mood, stress level (1–10), and notes
* Automatic sentiment analysis using TextBlob
* Store data safely in Google Drive as a CSV file
* View recent entries
* Mood distribution bar chart
* 30-day stress trend
* Quick summary statistics
* Download the CSV file at any time

## How to Run (Colab)

1. Upload the notebook to Google Colab
2. Run all cells
3. Google Drive will be mounted automatically
4. A Gradio link will appear; open it to use the app

## Data Storage

All entries are stored in the following path:

/content/drive/MyDrive/mental_health_data.csv

The file will be created automatically if it does not exist.

## Dependencies

These libraries are installed inside the notebook:

gradio
textblob
pandas
matplotlib


If you want this even shorter or formatted differently, tell me.
