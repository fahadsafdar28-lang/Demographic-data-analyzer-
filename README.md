# 📊 Demographic Data Analyzer

## Project Title & Goal
This project performs a comprehensive demographic analysis to extract meaningful insights about income distribution, workforce demographics, and education levels. The primary goal is to use Python and the Pandas library to explore social patterns and determine how different demographic factors influence earning potential (specifically, whether an individual earns more or less than $50,000 annually).

## 📁 Dataset Info
The analysis is based on the **1994 US Census database**, commonly known as the "Adult Census Income" dataset from the UCI Machine Learning Repository. It contains over 32,000 records detailing individuals' age, education, marital status, occupation, race, gender, and hours worked per week.

## 💡 Key Questions / Findings
The notebook systematically answers several questions about the dataset, generating metrics such as:
* **Education vs. Earning Power:** Calculates the percentage of people with advanced degrees (Bachelors, Masters, or Doctorate) who make more than $50K annually, compared to those without advanced degrees.
* **Global Earning Trends:** Identifies the country with the highest percentage of people earning >$50K and calculates that exact percentage.
* **Specific Demographic Insights:** Determines the average age of men, the racial breakdown of the dataset, and the most popular occupation for high earners (>50K) in India. 

*(Note: Run the notebook to see the exact statistical outputs for these questions!)*

## 🚀 How to Run (Google Colab)

Since this project was built and tested in Google Colab, you can easily view and run the code directly in your browser without installing anything locally.

1. **Open the Notebook:** Click [here to open the project in Google Colab](https://colab.research.google.com/drive/1A5JNln9rSXZBC5WXWSX-_EdhaRGe_AfH#scrollTo=8323166e). 
2. **Access the Data:** The notebook includes a command (`!unzip -o /content/adult.zip`) to extract the dataset. Make sure the `adult.zip` file is uploaded to your Colab session storage (via the folder icon on the left sidebar) if it doesn't download automatically.
3. **Execute the Code:** From the top menu, click **Runtime** > **Run all** to execute the cells and view the demographic analysis outputs.
