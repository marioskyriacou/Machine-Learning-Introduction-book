# Python, PostgreSQL & Machine Learning Guides

Welcome to the companion repository for three concise handbooks, **Python Fundamentals**, **PostgreSQL Fundamentals** and **Machine Learning**. Together they form one learning path: learn to program, then to store and query data, then to build models that learn from it. Each book also works on its own, both as a structured course and as a quick-reference desk guide.

## The Books

| Book | Pages | What You'll Learn |
| :--- | :--- | :--- |
| **[Python Fundamentals](#python-fundamentals)** | 71 | From your first variable to classes, decorators, threads and virtual environments. 154 tested examples, 25 practice exercises with solutions |
| **[PostgreSQL Fundamentals](#postgresql-fundamentals)** | 70 | From your first table to joins, transactions, indexes and using databases from Python. 152 tested examples, 35 practice exercises with solutions |
| **[Machine Learning](#machine-learning)** | 50+ | From core theory (ERM, bias–variance) to production-ready practice: workflow, model selection, evaluation, data leakage and anomaly detection |

**Suggested order:** Python Fundamentals → PostgreSQL Fundamentals → Machine Learning.

## What's Inside

### Python Fundamentals

Every topic is explained in plain language and followed by practical examples. All 154 code examples were executed while the PDF was built, so every output in the book is the real result from Python.

| Chapter | Title | Key Topics Covered | Page |
| :--- | :--- | :--- | :--- |
| **01** | **Getting Started** | Installing and running Python, `print()` and comments, indentation, reading an error message | 3 |
| **02** | **Variables and Data Types** | Variables, the basic data types, converting between types, reading user input | 5 |
| **03** | **Operators** | Arithmetic, comparison and logic, membership and identity | 7 |
| **04** | **Strings** | Indexing and slicing, useful string methods, f-strings | 9 |
| **05** | **Control Flow: if, for and while** | `if`/`elif`/`else`, `for` loops and `range()`, `while`, `break` and `continue` | 11 |
| **06** | **Lists** | Adding and removing items, searching and sorting, looping and comprehensions | 13 |
| **07** | **Tuples** | Creating tuples, unpacking, when to use a tuple | 16 |
| **08** | **Sets** | Adding and removing items, set operations, subsets and disjoint sets | 17 |
| **09** | **Dictionaries** | Reading and changing values, views, nested dictionaries and merging, counting | 19 |
| **10** | **Comprehensions** | List, dictionary and set comprehensions, generator expressions | 21 |
| **11** | **Functions** | Return values, default and keyword arguments, docstrings and type hints, scope | 22 |
| **12** | **`*args`, `**kwargs` and Unpacking** | Any number of arguments, unpacking into variables and function calls, merging collections | 25 |
| **13** | **Lambda Functions** | Syntax, the `key` argument, `map()` and `filter()` | 27 |
| **14** | **Exceptions** | Common built-in exceptions, `try`/`except`/`else`/`finally`, raising your own exceptions | 29 |
| **15** | **Files and Context Managers** | Opening files, why `with`, writing your own context manager | 32 |
| **16** | **Modules and Packages** | Importing, the standard library, your own modules, `if __name__ == "__main__"`, pip | 34 |
| **17** | **Classes and Objects** | A first class, `self`, methods, class attributes, dataclasses | 37 |
| **18** | **The Four Pillars of OOP** | Encapsulation, inheritance, polymorphism, abstraction | 40 |
| **19** | **Dunder (Magic) Methods** | `__str__` and `__repr__`, operator overloading, containers and callables, cheat sheet | 44 |
| **20** | **Decorators** | How decorators work, a reusable template, practical decorators | 46 |
| **21** | **Generators** | `yield` instead of `return`, saving memory, generator expressions | 49 |
| **22** | **Logging** | Why not `print()`, basic configuration, loggers, handlers and formatters, logging exceptions | 52 |
| **23** | **JSON** | `dumps`, `loads`, `dump` and `load`, common pitfalls, JSON and pandas | 55 |
| **24** | **Threads and Processes** | Waiting versus calculating, threads, race conditions and locks, queues and thread pools, processes | 58 |
| **25** | **Virtual Environments and pip** | Creating and activating a virtual environment, sharing a project with `requirements.txt` | 61 |
| **26** | **Mini Project: an Expense Tracker** | A small application that combines dataclasses, a custom exception, logging, JSON files and `with` | 63 |
| **A** | **Solutions to the Practice Exercises** | Worked solutions for the exercises of Chapters 01–25 | 65 |
| **B** | **Sources and Further Reading** | Official documentation, the PEP 8 style guide, next steps | 71 |

### PostgreSQL Fundamentals

All 152 examples were run against a real PostgreSQL server while the PDF was built, so every result in the book is PostgreSQL's own output. From Chapter 06 on, one small company database is used throughout: run its script once, type along and compare your results with the book.

| Chapter | Title | Key Topics Covered | Page |
| :--- | :--- | :--- | :--- |
| **01** | **Databases, Tables and SQL** | What a database is, tables, rows and columns, primary keys, the five groups of SQL statements | 3 |
| **02** | **Installing PostgreSQL and Connecting** | The installer, pgAdmin 4, psql (SQL Shell) and its meta-commands, `CREATE DATABASE` | 5 |
| **03** | **Creating Tables: Data Types and Constraints** | `CREATE TABLE`, choosing data types, `PRIMARY KEY`, `NOT NULL`, `UNIQUE`, `CHECK`, `DEFAULT` | 7 |
| **04** | **Inserting Data** | `INSERT INTO`, text with apostrophes, NULL, `RETURNING`, constraints at work | 11 |
| **05** | **Changing Data: UPDATE, DELETE and ALTER TABLE** | `UPDATE`, `DELETE`, `ALTER TABLE`, `DROP TABLE` versus `TRUNCATE` | 14 |
| **06** | **The Sample Database and SELECT** | The company database script, columns and aliases, `ORDER BY`, `DISTINCT`, `LIMIT` and `OFFSET` | 16 |
| **07** | **Filtering Rows with WHERE** | Comparisons, `AND`/`OR` and brackets, `IN`, `BETWEEN`, `LIKE`/`ILIKE`, `IS NULL`, `COALESCE` | 21 |
| **08** | **Functions, CASE and Type Casts** | Text, number and date functions, type casts, `CASE` | 25 |
| **09** | **Aggregates: GROUP BY and HAVING** | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING`, the order in which a query runs | 28 |
| **10** | **Relationships and Foreign Keys** | One-to-many relationships, foreign keys, `ON DELETE` options, many-to-many | 32 |
| **11** | **Joining Tables** | `INNER`, `LEFT`, `RIGHT`, `FULL` and `CROSS JOIN`, joins with `GROUP BY` | 34 |
| **12** | **Subqueries, EXISTS, ANY/ALL and Set Operations** | Subqueries, `EXISTS`, `ANY`/`ALL`, CTEs (`WITH`), `UNION`, `INTERSECT`, `EXCEPT` | 38 |
| **13** | **Transactions** | `BEGIN`, `COMMIT`, `ROLLBACK`, failed transactions, autocommit, ACID | 42 |
| **14** | **Indexes, EXPLAIN and Views** | `EXPLAIN ANALYZE`, creating indexes, when to index, views | 45 |
| **15** | **Users, Permissions and Backups** | Roles and `GRANT`, least privilege, `pg_dump` and `pg_restore` | 47 |
| **16** | **Python and PostgreSQL with psycopg** | Connecting, fetching rows, parameters and SQL injection, transactions from Python | 49 |
| **17** | **SQLAlchemy and pandas** | The engine and `text()`, `read_sql()` and `to_sql()`, the ORM in one example | 52 |
| **18** | **Mini Project: A School Grades Database** | Many-to-many design, reports with joins, `CASE` and `FILTER`, a pandas report | 55 |
| **A** | **Solutions to the Practice Exercises** | Worked solutions for all 35 exercises, with their results | 59 |
| **B** | **SQL Cheat Sheet** | The most common statements at a glance, every one tested | 69 |
| **C** | **Sources and Further Reading** | Official documentation, tutorials and next steps | 70 |

### Machine Learning

This concise, 50+ page handbook bridges the gap between foundational machine learning theory and practical, production-ready implementation. Whether you are looking to solidify your understanding of core concepts, avoid common pitfalls like data leakage, or quickly reference model selection and evaluation metrics, this book serves as both a structured learning path and a quick-reference desk guide.

| Chapter | Title | Key Topics Covered | Page |
| :--- | :--- | :--- | :--- |
| **01** | **Foundations** | Terminology, learning paradigms, Empirical Risk Minimization (ERM), bias–variance tradeoff, regularisation | 3 |
| **02** | **The Machine Learning Workflow** | Data preprocessing, data splitting, hyperparameter tuning, *Code: An End-to-End `scikit-learn` Pipeline* | 7 |
| **03** | **Supervised Learning** | Regression, classification, Supervised Model Selection Guide | 11 |
| **04** | **Unsupervised Learning** | Clustering, dimensionality reduction, association rules, evaluating unsupervised models | 19 |
| **05** | **Semi-Supervised Learning** | Core assumptions, main approaches, related paradigms, practical guidance | 24 |
| **06** | **Deep Learning** | Neurons, backpropagation, optimisers, CNNs, RNNs, Transformers | 27 |
| **07** | **Evaluation Metrics & Validation** | Classification metrics, regression metrics, clustering & ranking metrics, validation strategies, looking beyond a single number | 35 |
| **08** | **Data Leakage** | Types of leakage, warning signs, prevention checklist | 41 |
| **09** | **Anomaly Detection** | Types of anomalies, learning settings, detection methods, evaluation & thresholds, typical use cases | 45 |
| **10** | **Glossary** | Key terms and definitions at a glance | 51 |
| **11** | **Cheat Sheet** | Paradigm selection, sensible starting points, metric selection, data-leakage checklist, bias–variance quick fixes | 53 |
| **12** | **Further Reading** | Curated books, foundational papers, and recommended courses | — |

## Who These Books Are For

* **Students & Beginners:** Start with Python Fundamentals and PostgreSQL Fundamentals (no previous experience needed), then follow a clear, structured roadmap through the major paradigms of machine learning without getting bogged down in overly dense derivations.
* **Data Analysts & Python Developers:** Write the SQL behind every report, and use PostgreSQL safely from code with psycopg, SQLAlchemy and pandas, including parameterised queries that prevent SQL injection.
* **Data Scientists & ML Engineers:** Seeking a practical refresher on workflow best practices, validation strategies, and quick-reference checklists.
* **Software Engineers:** Transitioning into AI/ML who want end-to-end code examples (such as `scikit-learn` pipelines).

## Prerequisites & Setup

All three books use a standard Python environment; PostgreSQL Fundamentals also needs a PostgreSQL server with pgAdmin 4 or psql. Both come with the official installer from <https://www.postgresql.org/download/>.

```bash
# Recommended: Python 3.13 or newer for all three books
python --version

# PostgreSQL Fundamentals: PostgreSQL 16 or newer (examples tested on 16; valid for 17, 18 and 19)
psql --version

# Packages for Machine Learning and for the Python chapters (16–18) of PostgreSQL Fundamentals
# (Python Fundamentals needs only the standard library, plus pandas for one section of Chapter 23)
pip install numpy pandas scikit-learn "psycopg[binary]" sqlalchemy
```

## How to Use These Guides

1. **Follow the Learning Path:** Python Fundamentals → PostgreSQL Fundamentals → Machine Learning, or jump straight to the book you need.
2. **Read Each Book Sequentially:** Python Chapters 01–26 build from variables to object-oriented programming, concurrency and a mini project. PostgreSQL Chapters 01–18 build from your first table to joins, transactions and Python. Machine Learning Chapters 01–09 build your mental model from theoretical foundations (ERM, bias–variance) up through deep learning and specialised tasks like anomaly detection.
3. **Practise:** The chapters of Python Fundamentals and PostgreSQL Fundamentals end with practice exercises, and worked solutions are in **Appendix A** of each book. For PostgreSQL, run the sample-database script at the start of Chapter 06 once, and your results can be compared with the book's.
4. **Keep the Reference Sections Handy:** Use the Machine Learning **Glossary** and **Cheat Sheet** (Chapters 10–11) to choose baseline models, select evaluation metrics and audit your pipelines for data leakage. The **SQL Cheat Sheet** (PostgreSQL Appendix B) and the dunder-methods cheat sheet (Python Chapter 19) are handy too.
5. **Explore Further:** Each book ends with curated further reading: Python Appendix B, PostgreSQL Appendix C and Machine Learning Chapter 12.

## Feedback & Contributions

Found a typo, have a suggestion for one of the cheat sheets, or want to contribute additional code examples or exercises? Feel free to open an issue or submit a pull request!
