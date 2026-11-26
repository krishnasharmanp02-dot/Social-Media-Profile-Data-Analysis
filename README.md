# 📊 Social Media Profile Data Analysis Using Python

## 📌 Project Overview

This project focuses on extracting, processing, cleaning, and analyzing social media profile information using Python.

The project takes raw social media profile data and converts it into structured information using Python functions.

It also converts abbreviated numerical values such as K (Thousands) and M (Millions) into standard numerical values for easier analysis.

The processed information is stored in a JSON file and analyzed to discover useful insights about social media profiles.

## 🎯 Project Objectives

- Parse raw social media profile information.
- Extract usernames, names, posts, followers, and following counts.
- Convert K and M abbreviations into numerical values.
- Organize unstructured information into structured data.
- Store processed data in JSON format.
- Identify profiles with the highest number of posts.
- Find profiles with the highest number of followers.
- Find profiles with the highest number of following.
- Identify different social media profile categories.

## 🛠️ Technologies Used

- Python
- JSON
- Python String Manipulation
- Functions
- Lists and Dictionaries
- Sets
- Loops
- Conditional Statements

## ✨ Project Features

### 1. Data Parsing

Uses a custom Python function called `parse_chunk()` to extract information from raw text.

### 2. Data Cleaning

Converts abbreviated numerical values into standard numbers.

Examples:

| Original Value | Converted Value |
|---|---:|
| 10K | 10,000 |
| 25K | 25,000 |
| 1.5M | 1,500,000 |
| 2M | 2,000,000 |

### 3. JSON Data Storage

Uses Python's JSON module to store processed social media profile information in a structured JSON file.

### 4. Maximum Posts Analysis

Identifies the social media profile with the highest number of posts.

### 5. Maximum Followers Analysis

Finds the profile with the highest number of followers.

### 6. Maximum Following Analysis

Identifies the profile following the highest number of accounts.

### 7. Category Analysis

Uses Python sets to identify unique profile categories and calculate the total number of categories.

## 📂 Project Structure

```text
Social-Media-Profile-Data-Analysis/
│
├── main.py
├── data.json
├── README.md
└── requirements.txt
```

## ⚙️ Installation

Python 3 is required.

No external libraries are required because the project uses Python's built-in JSON module.

## ▶️ How to Run the Project

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Open the project folder:

```bash
cd Social-Media-Profile-Data-Analysis
```

3. Run the Python program:

```bash
python main.py
```

## 📈 Analysis and Insights

The project performs the following analysis:

- Identifies the profile with the maximum number of posts.
- Identifies the profile with the maximum number of followers.
- Identifies the profile with the maximum number of following.
- Calculates the number of unique profile categories.
- Converts raw social media data into structured numerical information.

## 🧠 What I Learned

Through this project, I gained practical experience in:

- Python data processing.
- Working with strings and text parsing.
- Cleaning and transforming numerical data.
- Handling K and M numerical abbreviations.
- Working with JSON files.
- Using Python lists, dictionaries, and sets.
- Performing basic exploratory data analysis.
- Extracting insights from structured data.

## 🚀 Future Improvements

- Create visualizations using Matplotlib and Seaborn.
- Use Pandas for advanced data analysis.
- Compare follower-to-following ratios.
- Identify average and median follower counts.
- Create a social media analytics dashboard.
- Analyze relationships between posts and followers.

## 👨‍💻 Author

- GitHub: https://github.com/krishnasharmanp02-dot
- LinkedIn: https://www.linkedin.com/in/krishna-sharma-885468406/

---

⭐ This project is part of my learning journey in Python, Data Analysis, and Data Science.
