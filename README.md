# Weather ETL & EDA Pipeline

An end-to-end **Extract, Transform, Load (ETL)** and **Exploratory Data Analysis (EDA)** pipeline for collecting, validating, storing, and visualizing weather data using the **OpenWeather API**, **Pydantic**, **SQLAlchemy**, **SQLite**, and an interactive **Web Dashboard **.

---

## Project Overview

This project fetches weather metrics in **JSON** format from the OpenWeather API across multiple locations (**Karachi**, **Lahore**, **Islamabad**, **London**, **Tokyo**, and **Turkey**), validates schema and data types using **Pydantic**, stores structured records in a local **SQLite** database via **SQLAlchemy**, generates comparative **EDA** charts , and provides an interactive dashboard .

---

## Tech Stack

* **Language:** Python
* **Data Extraction:** OpenWeather API (JSON response parsing)
* **Validation & Transformation:** Pydantic
* **Database & ORM:** SQLAlchemy + SQLite
* **Exploratory Data Analysis (EDA):** Python data analysis & visualization (`eda.py`)
* **Web Dashboard:** HTML, CSS, JavaScript, Chart.js (`index.html`)
* **Security & Version Control:** `.env`, `.gitignore`, Git, GitHub, GitHub Desktop

---
