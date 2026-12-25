# AI-Powered Text-to-SQL Analytics Web App

An end-to-end **Django & REST API** web application that converts natural language questions into safe, executable SQL queries using the **Google Gemini API**.

## Key Features
* **Natural Language to SQL:** Translates plain English questions into SQLite queries supporting multi-table `INNER JOIN`, `GROUP BY`, and aggregate functions.
* **Dynamic Schema Extraction:** Automatically inspects database tables (`Employee` and `Department`) and relationships via `PRAGMA table_info` to provide accurate context to the LLM.
* **SQL Safety Guardrails:** Enforces read-only execution by allowing only `SELECT` statements and blocking destructive commands (`DROP`, `DELETE`, `UPDATE`, `INSERT`, `ALTER`).
* **RESTful Architecture & Security:** Built with Django REST Framework (DRF) featuring Token Authentication, Rate Limiting (`AnonRateThrottle` / `UserRateThrottle`), and query history logging.
* **Interactive Web Interface:** Clean frontend with quick sample prompts, query history, and 1-click **CSV export**.

## Tech Stack
* **Backend:** Python, Django, Django REST Framework (DRF)
* **AI Integration:** Google GenAI SDK (`gemini-3.5-flash-lite`)
* **Database:** SQLite3
* **Frontend:** HTML5, Bootstrap, JavaScript

## Setup & Installation
1. Clone the repository and activate a virtual environment:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Create a `.env` file in the root directory and add your API key:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```
4. Run migrations, seed sample data, and start the server:
   ```bash
   python manage.py migrate
   python -m query_app.seed_data
   python manage.py runserver
   ```

## Author
**Harini J** — [GitHub](https://github.com)
