# Weather ETL & EDA Pipeline

An end-to-end **Extract, Transform, Load (ETL)** and **Exploratory Data Analysis (EDA)** pipeline for collecting, validating, storing, and visualizing weather data using the **OpenWeather API**, **Pydantic**, **SQLAlchemy**, **SQLite**, and an interactive **Web Dashboard (`index.html`)**[cite: 3, 7].

---

## Project Overview

This project fetches weather metrics in **JSON** format from the OpenWeather API across multiple locations (**Karachi**, **Lahore**, **Islamabad**, **London**, **Tokyo**, and **Turkey**), validates schema and data types using **Pydantic**, stores structured records in a local **SQLite** database via **SQLAlchemy**, generates comparative **EDA** charts (`eda.py` / `weather_eda_analysis.png`)[cite: 3, 6], and provides an interactive dashboard (`index.html`)[cite: 7].

---

## Tech Stack

* **Language:** Python
* **Data Extraction:** OpenWeather API (JSON response parsing)
* **Validation & Transformation:** Pydantic
* **Database & ORM:** SQLAlchemy + SQLite
* **Exploratory Data Analysis (EDA):** Python data analysis & visualization (`eda.py`)[cite: 3, 7]
* **Web Dashboard:** HTML, CSS, JavaScript, Chart.js (`index.html`)[cite: 7]
* **Security & Version Control:** `.env`, `.gitignore`, Git, GitHub, GitHub Desktop[cite: 2, 3, 7]

---

## Project Structure

```text
Weather-etl-pipeline/
├── main.py                  # ETL pipeline: fetches JSON from OpenWeather API, validates via Pydantic, loads to SQLite
├── eda.py                   # Exploratory Data Analysis script generating comparative weather visualizations
├── index.html               # Interactive web dashboard for viewing ETL flow, JSON/Pydantic output, and city metrics
├── weather_eda_analysis.png # Generated 4-panel EDA chart (Temperature, Humidity, Wind Speed, Pressure)
├── .gitignore               # Ignores sensitive/local files such as .env and SQLite database files
├── .gitattributes           # Git line-ending / repository attributes configuration
└── README.md                # Project documentation
