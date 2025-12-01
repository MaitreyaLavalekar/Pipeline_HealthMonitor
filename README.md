# Pipeline Health Monitor

## Overview

**Pipeline Health Monitor** is a Python framework built to ensure the quality, reliability, and integrity of data pipelines. It helps data engineers and analysts catch anomalies, inconsistencies, and errors early, keeping your data clean and trustworthy.

## Features

* **Row Count Validation:** Check if datasets meet minimum or expected row counts.
* **Null Value Checks:** Detect missing values in important columns.
* **Uniqueness Checks:** Identify duplicate records in key columns.
* **Value Range Validation:** Ensure numeric columns stay within expected ranges.
* **Pattern Matching:** Verify data formats using regular expressions (e.g., emails, IDs).
* **Foreign Key Validation:** Check referential integrity between datasets.
* **Custom Assertions:** Define your own validation rules.
* **Detailed Reports:** Receive timestamped reports with pass/fail status, sample errors, and warnings.




## Use Case

Perfect for monitoring ETL pipelines, validating incoming datasets, and ensuring downstream analytics and machine learning models get clean, reliable data.

## Technologies

* Python
* Pandas
* Datetime
* Typing



