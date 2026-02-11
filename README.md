📊 Pandas Data Analysis – Learning Project
🚀 Project Description

This project focuses on learning and implementing core Pandas concepts used in real-world data analysis.
It demonstrates how to load datasets, understand dataset structure using attributes, and perform data operations using methods.

This notebook is part of my learning journey in Data Analytics and Python-based Data Handling.

🎯 Objectives

Understand how to upload/load datasets using Pandas

Learn difference between Attributes vs Methods (Parentheses concept)

Perform basic data exploration

Build strong foundation for Data Analytics & ML

🛠️ Tech Stack

Python

Pandas

Jupyter Notebook

📂 Dataset Loading (File Upload)
🔹 Import Library
import pandas as pd

🔹 Load CSV File
data = pd.read_csv("file_name.csv")

🔹 Load Excel File
data = pd.read_excel("file_name.xlsx")

🧠 Core Concept – Attribute vs Method
⭐ Attributes (No Parentheses)

Used to get stored dataset information.

Examples:

data.shape
data.columns
data.index
data.values


👉 These do NOT perform action
👉 They just return information

⭐ Methods / Functions (With Parentheses)

Used to perform operations on dataset.

Examples:

data.head()
data.tail()
data.describe()
data.info()


👉 These perform action on data

📌 Simple Rule to Remember

✅ () → Action → Method
✅ No () → Information → Attribute

💻 Sample Code
import pandas as pd

data = pd.read_csv("students.csv")

print(data.head())
print(data.shape)
print(data.columns)
print(data.describe())

📈 Key Learnings

✔ Dataset loading using Pandas
✔ Understanding dataset structure
✔ Difference between attributes and methods
✔ Basic data exploration

🌱 Future Scope

Data Cleaning

Data Visualization (Matplotlib / Seaborn)

Exploratory Data Analysis (EDA)

Real-world Dataset Projects

👩‍💻 Author

Divya Upadhyay
