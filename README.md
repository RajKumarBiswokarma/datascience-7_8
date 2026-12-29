# Data Science Course — Batch 2

A complete collection of notebooks, datasets, and resources for a Data Science course covering Python, data analysis, machine learning, deep learning, web scraping, and an introduction to LLMs and prompt engineering.

## Course Modules

| Module | Topics Covered |
|--------|---------------|
| **Python** | Variables, operators, control flow, functions, exceptions, lists, tuples, sets, dictionaries, files, modules |
| **Intermediate Python** | OOP, functional programming, comprehensions, generators, decorators, strings and regex |
| **SQL in Python** | SQL with SQLite |
| **Numpy** | Arrays, operations, linear algebra |
| **Pandas** | DataFrames, cleaning, merging, groupby |
| **EDA** | Data types, distributions, outliers, feature scaling, encoding |
| **Data Visualization** | Matplotlib, Seaborn, Plotly |
| **Machine Learning** | Linear/Logistic Regression, Overfitting and Regularization, Decision Tree, Random Forest, SVM, KMeans, PCA, Hyperparameter Tuning |
| **Deep Learning** | Neural Networks, RNN, LSTM, GRU |
| **Web Scraping** | BeautifulSoup, multi-page scraping, mini project |
| **LLMs & Generative AI** | Introduction to LLMs, generative AI and prompt engineering (slides and facilitator guide) |

## Repository Structure

```
├── Python/                  # Python basics
├── Intermediate Python/     # OOP, functional programming, generators, regex
├── Python Exploration/      # SQL in Python (SQLite)
├── Numpy/                   # NumPy sessions
├── Pandas/                  # Pandas sessions + datasets
├── EDA/                     # Exploratory Data Analysis
├── Data Visualization/      # Matplotlib, Seaborn, Plotly
├── Machine Learning/        # ML algorithms
├── Deep Learning/           # DL notebooks
├── Web Scraping/            # Web scraping notebooks
├── assignment/              # Student assignments
├── notebooks_teacher/       # Facilitator/teacher copies
├── course_content/          # Course syllabus
├── data/                    # Shared datasets
├── llm_genai_prompt_engineering.pptx                   # LLM and GenAI slides
├── facilitator_guide_llm_genai_prompt_engineering.md   # Teaching guide for those slides
├── neural_network_visualizer.html                      # Neural network demo page
└── README.md
```

## Requirements

```bash
pip install jupyter numpy pandas matplotlib seaborn plotly scikit-learn tensorflow beautifulsoup4 requests openpyxl
```

**If a notebook can't find its data:** some notebooks load files from a full path on the original computer (starting with `/home/`). Change that path to the matching file in `data/` or `Pandas/`.

## Author

**Raj Kumar Biswokarma**  
GitHub: [@RajKumarBiswokarma](https://github.com/RajKumarBiswokarma)
