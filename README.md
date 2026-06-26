# Sentiment Analysis

## Objective

This project performs **Sentiment Analysis** on text data using **Natural Language Processing (NLP)** techniques. It classifies text into **Positive**, **Negative**, or **Neutral** sentiments, helping identify public opinion, customer feedback, and overall sentiment trends.

## Technologies Used

* Python
* Pandas
* NLTK (VADER Sentiment Analyzer)
* Matplotlib

## Dataset

* **dataset.csv** (Twitter Airline Sentiment Dataset)

## Features

* Load and process text data
* Perform sentiment classification using the VADER lexicon
* Categorize text as Positive, Negative, or Neutral
* Generate sentiment statistics
* Visualize sentiment distribution using a bar chart
* Export analyzed data to a CSV file

## Analysis Performed

* Text Data Processing
* Sentiment Classification
* Sentiment Distribution Analysis
* Data Visualization
* Result Export

## Output Files

* `sentiment_results.csv` – Dataset with predicted sentiment labels
* `sentiment_chart.png` – Bar chart showing sentiment distribution

## Project Structure

```
Sentiment-Analysis-Task/
│── dataset.csv
│── sentiment_analysis.py
│── sentiment_results.csv
│── sentiment_chart.png
│── requirements.txt
│── README.md
│── .gitignore
```

## How to Run

### 1. Install the required libraries

```bash
pip install -r requirements.txt
```

### 2. Run the sentiment analysis script

```bash
python sentiment_analysis.py
```

## Applications

* Customer Review Analysis
* Product Feedback Analysis
* Social Media Sentiment Monitoring
* Brand Reputation Analysis
* Market Research
* Public Opinion Analysis

## Future Improvements

* Add Word Cloud visualization
* Build an interactive dashboard using Streamlit
* Support real-time sentiment analysis
* Compare multiple NLP sentiment models
* Analyze sentiment trends over time
