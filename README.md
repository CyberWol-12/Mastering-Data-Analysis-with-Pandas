📊 Pandas Data Analysis – Learning Project
🚀 Project Description

This project focuses on learning and implementing core Pandas concepts used in real-world data analysis.

It demonstrates:

📂 Dataset Loading using Pandas

🧠 Understanding Dataset Structure using Attributes

⚙️ Performing Data Operations using Methods (Parentheses Concept)

This notebook is part of my learning journey in Data Analytics and Python-based Data Handling.

🎯 Project Objectives

✅ Learn how to upload / load datasets using Pandas
✅ Understand Attributes vs Methods (Parentheses Concept)
✅ Perform basic dataset exploration
✅ Build strong foundation for Data Analytics & Machine Learning

🛠️ Tech Stack

🐍 Python

🐼 Pandas

📓 Jupyter Notebook

📂 Dataset Loading (File Upload)
🔹 Import Library
import pandas as pd

🔹 Load CSV File
data = pd.read_csv("file_name.csv")

🔹 Load Excel File
data = pd.read_excel("file_name.xlsx")

🧠 Core Concept — Attribute vs Method
⭐ Attributes (No Parentheses)

Used to get stored dataset information.

data.shape
data.columns
data.index
data.values


✔ Do NOT perform action
✔ Only return stored dataset information

⭐ Methods / Functions (With Parentheses)

Used to perform operations on dataset.

data.head()
data.tail()
data.describe()
data.info()


✔ Perform action on data
✔ Modify / Analyze dataset

📌 Golden Rule to Remember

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
✔ Difference between Attributes and Methods
✔ Basic Data Exploration

🌱 Future Scope

📊 Data Cleaning
📈 Data Visualization (Matplotlib / Seaborn)
🔍 Exploratory Data Analysis (EDA)
🤖 Machine Learning Integration

👩‍💻 Author

Divya Upadhyay
