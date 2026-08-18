# NumPy Analytics Toolkit

> A menu-driven, object-oriented Python utility for exploring NumPy arrays, performing mathematical operations, and generating statistical insights.

## 📌 Project Overview

**NumPy Analytics Toolkit** is a practical Python project built around **NumPy** and **Object-Oriented Programming (OOP)**.

The project provides a single interactive interface where users can create arrays, manipulate data, perform calculations, search and filter values, and analyze statistical properties.

The main goal is to combine real-world NumPy operations with clean class-based Python design.

---

## 🎯 Objectives

* Build a reusable NumPy analysis class.
* Work with **1D, 2D, and 3D arrays**.
* Perform common array manipulation tasks.
* Apply mathematical and matrix operations.
* Search, sort, and filter array data.
* Generate statistical measurements.
* Demonstrate OOP concepts such as encapsulation, constructors, class methods, and static methods.
* Provide a simple menu-driven command-line interface.

---

## ✨ Key Capabilities

### 1. Array Workspace

Create and work with:

* 1D arrays
* 2D arrays
* 3D arrays
* Custom indexing
* Row and column access
* Array slicing

### 2. Array Transformation

The toolkit supports:

* Concatenating multiple arrays
* Splitting arrays into smaller sections
* Reshaping and inspecting array dimensions
* Accessing selected portions of datasets

### 3. Mathematical Engine

Perform:

* Element-wise addition
* Element-wise subtraction
* Element-wise multiplication
* Element-wise division
* Dot products
* 2D matrix multiplication

### 4. Search, Sort & Filter

Users can:

* Search for specific values
* Sort values in ascending order
* Sort values in descending order
* Filter data using conditions

### 5. Statistical Dashboard

| Metric             | Description                        |
| ------------------ | ---------------------------------- |
| Sum                | Total of array elements            |
| Mean               | Average value                      |
| Median             | Middle value                       |
| Standard Deviation | Measure of data spread             |
| Variance           | Squared measure of dispersion      |
| Minimum            | Smallest value                     |
| Maximum            | Largest value                      |
| Percentile         | Position-based statistical measure |
| Correlation        | Relationship between two datasets  |

---

## 🧩 OOP Architecture

The project is centered around a dedicated class:

```python
class DataAnalytics:
    ...
```

### Constructor

The constructor initializes the array/data used by the object.

### Encapsulation

Internal calculations can be separated into private helper methods to keep the public interface clean.

### Class Methods

`@classmethod` can be used for alternative object creation or class-level utilities.

### Static Methods

`@staticmethod` can provide independent helper operations that do not require object state.

This structure keeps the project modular and easier to extend.

---

## 🖥️ User Interface

The application uses a **menu-driven CLI**.

```text
NumPy Analytics Toolkit
-----------------------
1. Create Array
2. Index / Slice
3. Combine / Split
4. Mathematical Operations
5. Search / Sort / Filter
6. Statistical Analysis
7. Array Information
0. Exit
```

Users select an option, provide the required input, and receive the result directly in the terminal.

---

## 🗂️ Suggested Project Structure

```text
numpy-analytics-toolkit/
│
├── main.py
├── README.md
├── requirements.txt
└── .gitignore
```

---

## ⚙️ Installation

```bash
git clone <your-repository-url>
cd numpy-analytics-toolkit
pip install -r requirements.txt
```

---

## ▶️ Run

```bash
python main.py
```

---

## 🧪 Example

```python
import numpy as np

data = np.array([10, 20, 30, 40, 50])

print("Mean:", np.mean(data))
print("Median:", np.median(data))
print("Maximum:", np.max(data))
print("Minimum:", np.min(data))
```

Output:

```text
Mean: 30.0
Median: 30.0
Maximum: 50
Minimum: 10
```

---

## 🛠️ Technology Stack

* **Language:** Python
* **Core Library:** NumPy
* **Programming Style:** Object-Oriented Programming
* **Interface:** Command-Line / Menu Driven
* **Environment:** VS Code, PyCharm, Jupyter Notebook

---

## 📚 Concepts Demonstrated

* Functions
* Classes and objects
* Constructors
* Encapsulation
* Private methods
* `@classmethod`
* `@staticmethod`
* NumPy arrays
* Indexing and slicing
* Reshaping
* Concatenation
* Array splitting
* Mathematical operations
* Matrix multiplication
* Searching
* Sorting
* Boolean filtering
* Statistical analysis
* Exception handling
* Menu-driven programming

---

## 🚀 Future Enhancements

* CSV import/export
* Excel dataset support
* Pandas integration
* Matplotlib visualizations
* GUI interface
* Dataset summary reports
* Automatic data validation
* Saving analysis results
* Interactive charts
* Multi-file dataset analysis

---

## 👤 Author

**Kush Kumar**

A Python learning project focused on combining **NumPy, data analysis, and OOP** into one practical application.

---

## 📄 License

This project is created for educational and portfolio purposes.
