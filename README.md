# DSC 210: Foundations of Data Science

Course materials for **DSC 210 Foundations of Data Science** at the University of Wisconsin-La Crosse (UWL). 
The course is a hands-on, intuition-first introduction to the field: students learn to ask questions of data, 
get and clean it, explore it visually, build simple models, and communicate what they find, all in Python.

Every lecture notebook and homework opens directly in Google Colab, so nothing needs to be installed to get started.

## Who this course is for

DSC 210 is a sophomore-level course. The only prerequisites are **Calculus I** and **Elementary Statistics**. 
No prior programming in Python is assumed. Students typically include:

- computer science majors who know Java but are new to statistics,
- data science majors meeting the field for the first time, and
- statistics and applied math students adding modern data science tools to their training.

Concepts are introduced through intuition, worked examples, and code. Formulas are given and used, but formal 
derivations are kept to a minimum.

## The data science workflow

The modules follow the arc of a data science project. Each notebook marks where it sits in this pipeline:

```
ASK -> GET -> [EXPLORE] -> MODEL -> COMMUNICATE
```

## Lecture notebooks

| Module | Topic | Notebook |
|:---:|---|---|
| 1 | What is Data Science? | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/ClassNotebooks/01-what_is_data_science/01-what_is_data_science.ipynb) |
| 2 | What Is Data? Big Data and the Data Science Workflow | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/ClassNotebooks/02-data_types/02-data_types.ipynb) |
| 3 | Introduction to Python | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/ClassNotebooks/03-intro_to_python/03-intro_to_python.ipynb) |
| 4 | Introduction to NumPy | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/ClassNotebooks/04-intro_to_numpy/04-intro_to_numpy.ipynb) |
| 5 | Data Visualization with seaborn | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/ClassNotebooks/05-intro_to_seaborn/05-intro_to_seaborn.ipynb) |
| 6 | Dictionaries and pandas | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/ClassNotebooks/06-dictionaries_pandas/06_intro_to_dictionaries_pandas.ipynb) |
| 7 | Exploratory Data Analysis | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/ClassNotebooks/07-exploratory_data_analysis/07-exploratory_data_analysis.ipynb) |
| 8 | Data Cleaning and Preprocessing | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/ClassNotebooks/08-data_preprocessing/08-data_cleaning_preprocessing.ipynb) |
| 9 | Unsupervised Learning | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/ClassNotebooks/09-unsupervised_learning/09-unsupervised_learning.ipynb) |
| 9b | Case Study: Species, Sex, or Size? (penguin clustering) | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/ClassNotebooks/09-unsupervised_learning/09b-penguin_clustering_case_study.ipynb) |
| 10 | Supervised Learning I: Classification | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/ClassNotebooks/10-supervised_classification/10-supervised_classification.ipynb) |
| 11 | Supervised Learning II: Regression | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/ClassNotebooks/11-supervised_regression/11-supervised_regression.ipynb) |
| 12 | Text as Data | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/ClassNotebooks/12-text_as_data/12-text_as_data.ipynb) |
| 13 | Capstone: What Makes a House Sell for More? | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/ClassNotebooks/13-capstone_Ames_Housing/13-capstone_ames_housing.ipynb) |
| 14 | Review: The Toolkit and How to Choose From It | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/ClassNotebooks/14-toolkit_review/14-toolkit_review.ipynb) |

A one-page study map for choosing among methods is in [`ClassNotebooks/method_selection_study_map.pdf`](ClassNotebooks/method_selection_study_map.pdf).

## Homework

| HW | Title | Builds on | Notebook |
|:---:|---|:---:|---|
| 1 | Foundations of Data Science and Data Types | Modules 1-2 | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/Homework/HW01-foundations_and_data.ipynb) |
| 2 | Python Foundations and NumPy Arrays | Modules 3-4 | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/Homework/HW02-python_and_arrays.ipynb) |
| 3 | Arrays and Data Visualization | Modules 4-5 | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/Homework/HW03-arrays_and_visualization.ipynb) |
| 4 | Exploring Coffee Quality | Modules 6-7 | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/Homework/HW04-exploratory_data_analysis.ipynb) |
| 5 | Finding Groups in River Water | Module 9 | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/Homework/HW05-unsupervised_learning.ipynb) |
| 6 | Build Your Own Spam Filter | Module 10 | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/Homework/HW06-supervised_classification.ipynb) |
| 7 | How Old Is This Abalone? | Module 11 | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/Homework/HW07-supervised_regression.ipynb) |
| 8 | A Spam Filter That Reads | Module 12 | [Open in Colab](https://colab.research.google.com/github/jppeirce/DSC210-Foundations-of-Data-Science/blob/main/Homework/HW08-text_as_data.ipynb) |

## Getting started

### Option 1: Google Colab (recommended)

Click any **Open in Colab** link above, or the Colab badge at the top of a notebook. Then choose **File > Save a copy in Drive** so your edits are saved to your own Google account. Notebooks load their data directly from this repository, so there is nothing else to download.

### Option 2: Run locally

1. Install Python 3 and Jupyter (the [Anaconda distribution](https://www.anaconda.com/download) includes both).
2. Clone the repository:
   ```bash
   git clone https://github.com/jppeirce/DSC210-Foundations-of-Data-Science.git
   ```
3. Make sure these packages are installed (all are included with Anaconda):
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn scipy
   ```
4. Open a notebook with `jupyter lab` or `jupyter notebook`.

## Repository layout

```
DSC210-Foundations-of-Data-Science/
├── ClassNotebooks/   Lecture notebooks, one folder per module, with figures
├── Homework/         Homework notebooks
├── csv_data/         Datasets used across the course
└── LICENSE
```

## Datasets

Shared datasets live in [`csv_data/`](csv_data/). Several are classic teaching datasets (for example Palmer penguins, Titanic, tips, diamonds, Ames Housing, and the UCI bike sharing data). Where a dataset was modified for the course, a companion README in `csv_data/` describes the original source and the changes (see, for example, [`sms_spam_README.txt`](csv_data/sms_spam_README.txt)). Source information for other datasets is given in the notebook that uses them.

## Acknowledgments

Much of the course framing and many examples draw on Florian Huber's [*Hands-on Introduction to Data Science with Python*](https://florian-huber.github.io/data_science_course/), which is licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Each notebook lists its own references in its header cell.

## License

See [`LICENSE`](LICENSE) for terms. Material adapted from the Huber text remains subject to its CC BY-NC-SA 4.0 license.

## Contact

James Peirce, University of Wisconsin-La Crosse. Students enrolled in DSC 210 should use the course Canvas page for questions.
