<h1 align="center">🎯 EQUISENSE</h1>

<h3 align="center">Smart Stock Investment Decisions, Backed by Explainable AI</h3>

<p align="center">
  <em>A knowledge-based expert system that turns raw stock data into clear, explainable
  <strong>BUY</strong> · <strong>HOLD</strong> · <strong>SELL</strong> recommendations.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&amp;logo=python&amp;logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Flask-3.1.3-000000?style=for-the-badge&amp;logo=flask&amp;logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&amp;logo=mysql&amp;logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/bcrypt-5.0.0-00C896?style=for-the-badge&amp;logo=letsencrypt&amp;logoColor=white" alt="bcrypt" />
  <img src="https://img.shields.io/badge/Jinja2-3.1.6-B41717?style=for-the-badge&amp;logo=jinja&amp;logoColor=white" alt="Jinja2" />
  <img src="https://img.shields.io/badge/Made%20at-DeKUT-FFB703?style=for-the-badge" alt="Made at DeKUT" />
  <img src="https://img.shields.io/badge/Status-Academic%20Project-9B5DE5?style=for-the-badge" alt="Academic Project" />
</p>

<p align="center">
  <a href="https://github.com/NJENGA-DEL/EQUISENSE"><strong>GitHub Repository</strong></a>
  ·
  <a href="./Equisense.docx"><strong>Project Report</strong></a>
  ·
  <a href="#-getting-started"><strong>Quick Start</strong></a>
</p>

---

> ### 💡 “From raw market data to an explainable Buy, Hold, or Sell — in seconds.”
>
> EquiSense was built to close the gap between complex institutional trading tools and the everyday retail investor. Instead of a black-box prediction, it shows you **the exact indicators** and **the exact rule** behind every recommendation.

> [!WARNING]
> **EquiSense is an academic decision-support tool, not licensed financial advice.** Always do your own research and consult a qualified financial professional before investing.

---

<details>
<summary><strong>📖 Table of Contents</strong></summary>

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Why EquiSense?](#-why-equisense)
- [How It Works](#-how-it-works)
- [System Architecture](#-system-architecture)
- [Calculator Module](#-calculator-module)
- [Expert System Rule Base](#-expert-system-rule-base)
- [Recommendation Outcomes](#-recommendation-outcomes)
- [Project Structure](#-project-structure)
- [Routes and Pages](#-routes-and-pages)
- [Database Design](#-database-design)
- [Getting Started](#-getting-started)
- [Usage Guide](#-usage-guide)
- [Testing](#-testing)
- [Tech Stack](#-tech-stack)
- [Design System](#-design-system)
- [Security Notes](#-security-notes)
- [Limitations](#-limitations)
- [Roadmap](#-roadmap)
- [Extending EquiSense](#-extending-equisense)
- [Documentation](#-documentation)
- [Team and Credits](#-team-and-credits)
- [License](#-license)

</details>

---

## 🎯 Overview

**EquiSense** is a five-component, rule-based expert system for stock investment decision support. A registered investor enters raw stock data — share price, earnings per share, revenue figures, and historical closing prices — and EquiSense:

1. 🧮 Computes **seven financial indicators** using pure Python.
2. 🤖 Applies a structured **IF-THEN knowledge base** to those indicators.
3. 📊 Returns a **BUY**, **HOLD**, or **SELL** recommendation with a plain-language reason.
4. 🗄️ Saves the raw inputs, indicators, and recommendation to MySQL.
5. 🕘 Lets the user revisit every past analysis from their personal history.

Unlike a machine-learning model that only returns a prediction, EquiSense is **white-box and auditable**: every decision can be traced back to the specific rule and indicator values that triggered it.

### 📌 Project Snapshot

| | |
|---|---|
| 🎓 **Institution** | Dedan Kimathi University of Technology (DeKUT) |
| 📅 **Year** | 2026 |
| 🧠 **AI approach** | Rule-based expert system — transparent, deterministic, explainable |
| 🧮 **Indicators** | 7 financial indicators |
| 📈 **Decision outcomes** | BUY · HOLD · SELL |
| 🗄️ **Persistence** | MySQL |
| 🔐 **Authentication** | bcrypt password hashing + Flask sessions |
| 🖥️ **Interface** | Server-rendered Jinja2 templates, custom CSS, inline SVG icons, Inter font |
| 🧩 **Architecture** | Modular: routes, calculator, expert system, database, templates, styles |
| 📦 **Repository** | [github.com/NJENGA-DEL/EQUISENSE](https://github.com/NJENGA-DEL/EQUISENSE) |

---

## ✨ Key Features

| | Feature | What it does |
|---|---|---|
| 🔐 | **Secure user accounts** | Register, log in, log out, and maintain a protected session. Passwords are hashed with bcrypt before storage. |
| 📝 | **Guided stock input** | Enter company name, share price, EPS, current revenue, previous revenue, and comma-separated historical closing prices. |
| 🧮 | **Automatic indicator engine** | Computes P/E ratio, revenue growth, RSI, MACD, signal line, MA-50, and MA-200 — with no external financial libraries. |
| 🤖 | **Explainable recommendations** | Applies 11 IF-THEN rules plus a default fallback, returning the first matching BUY, HOLD, or SELL decision. |
| 💬 | **Plain-language reasoning** | Every recommendation includes a human-readable explanation of why it was chosen. |
| 📊 | **Personal dashboard** | Shows total analyses and the number of BUY, HOLD, and SELL signals for the logged-in user. |
| 🕘 | **Analysis history** | Every analysis is stored with its indicators and recommendation, then displayed in a dated history table. |
| 👤 | **Profile management** | Update your full name and email, or change your password with current-password verification and validation. |
| 🎨 | **Polished UI** | A custom landing page, auth screens, dashboard sidebar, result banners, indicator cards, and a consistent design system. |
| 🧩 | **Modular codebase** | Calculator, expert system, database access, Flask routes, templates, and styling are separated into clear files. |
| ⚡ | **Fast, deterministic results** | The same input always produces the same recommendation — no training, no randomness, no hidden model state. |

---

## 🧠 Why EquiSense?

Most modern stock-prediction tools rely on machine learning. They can be accurate, but they are often **opaque**, **data-hungry**, and **hard to explain** to a retail investor. EquiSense takes a different route.

| Black-box prediction | 🎯 EquiSense |
|---|---|
| “The model says BUY.” | “BUY because RSI is below 30, P/E is below 15, and the stock is undervalued.” |
| Requires large training datasets | Works with manually entered stock data |
| Hard to audit or trace | Every result maps to a readable IF-THEN rule |
| Often needs heavy infrastructure | Lightweight Flask + MySQL application |
| Optimized mainly for accuracy | Optimized for **transparency, consistency, and accessibility** |

The project’s core idea is simple: **a recommendation is more useful when the investor can understand it.**

---

## 🔄 How It Works

### The five-step journey

| Step | Action | What happens |
|---|---|---|
| **01** | 👤 **Create an account** | Register with your full name, email, and password. The password is hashed with bcrypt. |
| **02** | 📝 **Enter stock data** | Provide the company name, share price, EPS, current and previous revenue, and historical closing prices. |
| **03** | 🧮 **Compute indicators** | The Calculator Module calculates all seven financial indicators. |
| **04** | 🤖 **Apply the knowledge base** | The Expert System Engine evaluates the indicators against the IF-THEN rules. |
| **05** | 📊 **Get the recommendation** | The first matching rule returns BUY, HOLD, or SELL with a plain-language explanation. |
| **06** | 🕘 **Review and compare** | The analysis is saved automatically and can be revisited from My History. |

### Request lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor Investor
    participant Web as 🌐 Flask Web App
    participant Calc as 🧮 Calculator Module
    participant Expert as 🤖 Expert System Engine
    participant DB as 🗄️ MySQL

    Investor->>Web: Submit stock data
    Web->>Calc: run_calculator(share_price, eps, revenues, prices)
    Calc-->>Web: 7 computed indicators
    Web->>Expert: run_expert_system(indicators)
    Expert-->>Web: recommendation + reason
    Web->>DB: Save raw inputs
    Web->>DB: Save computed indicators
    Web->>DB: Save recommendation
    DB-->>Web: OK
    Web-->>Investor: Render results page
```

---

## 🏗 System Architecture

EquiSense is built from **five main components**, matching the project design:

| Component | File | Responsibility |
|---|---|---|
| 👤 **User Management Module** | `app.py` | Registration, login, logout, session protection, dashboard, profile updates. |
| 🧮 **Calculator Module** | `calculator.py` | Computes P/E, revenue growth, RSI, MACD, signal line, MA-50, and MA-200. |
| 🌐 **Flask Route / API Layer** | `app.py` | Receives form data, orchestrates the calculator and expert system, and persists results. |
| 🤖 **Expert System Engine** | `expert_system.py` | Applies the IF-THEN knowledge base and returns a recommendation with reasoning. |
| 🗄️ **MySQL Database** | `database.py` | Provides connections and stores users, inputs, indicators, and recommendations. |
| 🎨 **Presentation Layer** | `templates/`, `static/style.css` | Jinja2 pages, custom CSS, result cards, history tables, and responsive-feeling dashboard layout. |

```mermaid
flowchart TB
    U[👤 Investor] --> FE[🖥️ Landing · Auth · Dashboard UI]
    FE --> APP[🌐 Flask Routes<br/>app.py]
    APP --> CALC[🧮 Calculator Module<br/>calculator.py]
    CALC --> APP
    APP --> EXPERT[🤖 Expert System Engine<br/>expert_system.py]
    EXPERT --> APP
    APP <--> DB[(🗄️ MySQL<br/>equisense)]
    APP --> VIEWS[📄 Jinja2 Templates<br/>results · history · profile]
```

### Design goals

| Goal | How EquiSense addresses it |
|---|---|
| 🔐 **Security** | bcrypt password hashing, session-based authentication, parameterized SQL queries. |
| 🧑‍💼 **Usability** | Clean interface, clear forms, plain-language explanations, flash messages for errors. |
| ⚡ **Performance** | Lightweight pure-Python calculations with a target response time under 5 seconds. |
| 🔁 **Reliability** | Deterministic rule evaluation — the same inputs always produce the same output. |
| 🧩 **Maintainability** | Modular files with readable rule blocks and separated responsibilities. |
| 🌍 **Compatibility** | Runs in modern browsers on any machine with Python and MySQL installed. |

---

## 🧮 Calculator Module

The Calculator Module lives in `calculator.py` and uses **pure Python mathematics** — no pandas, NumPy, or external financial APIs.

| Indicator | Formula / Method | Notes |
|---|---|---|
| **P/E Ratio** | `Share Price ÷ EPS` | Returns `N/A` when EPS is zero. |
| **Revenue Growth** | `((Current Revenue − Previous Revenue) ÷ Previous Revenue) × 100` | Returns `N/A` when previous revenue is zero. |
| **RSI** | 14-period average gains vs. average losses | Requires at least 15 closing prices. |
| **MACD** | `12-period EMA − 26-period EMA` | Requires at least 26 closing prices. |
| **Signal Line** | 9-period EMA of the MACD series | Requires at least 35 closing prices. |
| **MA-50** | Average of the last 50 closing prices | Requires at least 50 closing prices. |
| **MA-200** | Average of the last 200 closing prices | Requires at least 200 closing prices. |

### Input and edge-case behavior

| Situation | Result |
|---|---|
| EPS = 0 | P/E ratio becomes `None` / displayed as `N/A`. |
| Previous revenue = 0 | Revenue growth becomes `None` / displayed as `N/A`. |
| Fewer than 15 prices | RSI becomes `None` / `N/A`. |
| Fewer than 26 prices | MACD cannot be fully computed. |
| Fewer than 35 prices | Signal line becomes `None` / `N/A`. |
| Fewer than 50 prices | MA-50 becomes `None` / `N/A`. |
| Fewer than 200 prices | MA-200 becomes `None` / `N/A`. |

> [!TIP]
> The form asks for **at least 26 historical closing prices** because MACD needs a 26-period EMA. For **all seven indicators** to be available, provide **200 or more** closing prices.

---

## 🤖 Expert System Rule Base

The Expert System Engine lives in `expert_system.py`. Rules are evaluated **top to bottom**, and the **first matching rule wins**.

### 🟢 BUY rules

| # | IF the indicators show… | Outcome |
|---|---|---|
| 1 | RSI < 30 **and** P/E ratio < 15 | 🟢 **BUY** |
| 2 | RSI < 30 **and** revenue growth > 10% | 🟢 **BUY** |
| 3 | MA-50 > MA-200 **and** MACD > 0 | 🟢 **BUY** |
| 4 | P/E ratio < 20 **and** revenue growth > 15% | 🟢 **BUY** |

### 🔴 SELL rules

| # | IF the indicators show… | Outcome |
|---|---|---|
| 5 | RSI > 70 **and** P/E ratio > 30 | 🔴 **SELL** |
| 6 | MA-50 < MA-200 **and** MACD < 0 | 🔴 **SELL** |
| 7 | Revenue growth < 0 **and** RSI > 60 | 🔴 **SELL** |
| 8 | P/E ratio > 40 **and** revenue growth < 5% | 🔴 **SELL** |

### 🟡 HOLD rules

| # | IF the indicators show… | Outcome |
|---|---|---|
| 9 | RSI between 40 and 60 | 🟡 **HOLD** |
| 10 | P/E ratio between 15 and 25 **and** revenue growth between 5% and 15% | 🟡 **HOLD** |
| 11 | Absolute difference between MACD and signal line < 0.5 | 🟡 **HOLD** |
| — | No rule matches / insufficient signal strength | 🟡 **HOLD** *(default)* |

### 💬 Sample explanations

| Scenario | Explanation returned to the user |
|---|---|
| 🟢 **Golden cross** | “Golden cross detected — the 50-day moving average is above the 200-day moving average, and positive MACD confirms bullish momentum.” |
| 🔴 **Death cross** | “Death cross detected — the 50-day moving average has fallen below the 200-day moving average, and negative MACD confirms bearish momentum.” |
| 🟡 **Neutral RSI** | “RSI is in the neutral zone between 40 and 60, indicating no strong momentum in either direction. It is advisable to hold and monitor.” |

---

## 📈 Recommendation Outcomes

| Outcome | Meaning | UI treatment |
|---|---|---|
| 🟢 **BUY** | Indicators suggest the stock may be undervalued or showing bullish momentum. | Green recommendation banner and green BUY badge. |
| 🟡 **HOLD** | Indicators are mixed, neutral, or not strong enough for a clear action. | Amber recommendation banner and yellow HOLD badge. |
| 🔴 **SELL** | Indicators suggest overvaluation or bearish momentum. | Red recommendation banner and red SELL badge. |

The results page shows the recommendation, the reason, and all seven computed indicators in a card grid. The dashboard aggregates the user’s total analyses and BUY / HOLD / SELL counts.

---

## 📁 Project Structure

```text
EQUISENSE/
├── app.py                  # Flask application: routes, sessions, orchestration, DB writes
├── calculator.py           # Pure-Python financial indicator calculations
├── expert_system.py        # IF-THEN knowledge base and inference logic
├── database.py             # MySQL connection helper
├── test_db.py              # Database connectivity smoke test
├── requirements.txt        # Pinned Python dependencies
├── Equisense.docx          # Full academic project report
├── README.md               # This file
├── .gitignore              # Virtual environments, Python cache, .env
├── templates/
│   ├── index.html          # Public landing page
│   ├── login.html          # Login form
│   ├── register.html       # Registration form
│   ├── dashboard.html      # Personal dashboard and signal counts
│   ├── analyze.html        # Stock data input form
│   ├── results.html        # Recommendation and indicator results
│   ├── history.html        # Past analyses table
│   └── profile.html        # Account details and password change
└── static/
    └── style.css           # Full design system, layout, components, landing page
```

---

## 🌐 Routes and Pages

| Route | Method | Access | Purpose |
|---|---|---|---|
| `/` | GET | Public | Landing page with features, how-it-works, and about sections. |
| `/register` | GET, POST | Public | Create a new account with full name, email, and password. |
| `/login` | GET, POST | Public | Authenticate an existing user and start a session. |
| `/dashboard` | GET | 🔐 Protected | Show welcome message, analysis totals, and BUY / HOLD / SELL counts. |
| `/analyze` | GET, POST | 🔐 Protected | Enter stock data, run the calculator and expert system, save the analysis. |
| `/history` | GET | 🔐 Protected | Display all past recommendations and indicators in a dated table. |
| `/profile` | GET, POST | 🔐 Protected | Update name/email or change the account password. |
| `/logout` | GET | 🔐 Protected | Clear the session and redirect to login. |

---

## 🗄 Database Design

The MySQL database is named **`equisense`**. The current application reads and writes four core tables:

| Table | Purpose | Key relationships |
|---|---|---|
| `users` | Stores account identity and bcrypt-hashed passwords. | Primary key: `user_id`. |
| `stock_inputs` | Stores the raw stock data entered by the user. | `user_id` → `users.user_id`. |
| `computed_indicators` | Stores the seven calculated indicator values. | `input_id` → `stock_inputs.input_id`, `user_id` → `users.user_id`. |
| `recommendations` | Stores the final BUY / HOLD / SELL decision and reason. | `indicator_id` → `computed_indicators.indicator_id`, `user_id` → `users.user_id`. |

> [!NOTE]
> The project report also lists a fifth **`rules`** table. The current runtime does **not** query that table — the IF-THEN rules are currently implemented directly in `expert_system.py`. The `rules` table is best treated as a future enhancement for a database-driven knowledge base.

<details>
<summary><strong>🗄️ Click to view the suggested SQL schema</strong></summary>

```sql
CREATE DATABASE IF NOT EXISTS equisense
  CHARACTER SET utf8mb4
  COLLATE utf8mb4_unicode_ci;

USE equisense;

CREATE TABLE IF NOT EXISTS users (
  user_id INT AUTO_INCREMENT PRIMARY KEY,
  full_name VARCHAR(100) NOT NULL,
  email VARCHAR(150) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS stock_inputs (
  input_id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  company_name VARCHAR(100) NOT NULL,
  share_price DECIMAL(10, 2) NOT NULL,
  eps DECIMAL(10, 2) NOT NULL,
  current_revenue DECIMAL(15, 2) NOT NULL,
  previous_revenue DECIMAL(15, 2) NOT NULL,
  historical_prices TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_stock_inputs_user
    FOREIGN KEY (user_id) REFERENCES users(user_id)
    ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS computed_indicators (
  indicator_id INT AUTO_INCREMENT PRIMARY KEY,
  input_id INT NOT NULL,
  user_id INT NOT NULL,
  pe_ratio DECIMAL(10, 2) NULL,
  revenue_growth DECIMAL(10, 2) NULL,
  rsi DECIMAL(10, 2) NULL,
  macd DECIMAL(10, 4) NULL,
  signal_line DECIMAL(10, 4) NULL,
  ma_50 DECIMAL(10, 2) NULL,
  ma_200 DECIMAL(10, 2) NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_indicators_input
    FOREIGN KEY (input_id) REFERENCES stock_inputs(input_id)
    ON DELETE CASCADE,
  CONSTRAINT fk_indicators_user
    FOREIGN KEY (user_id) REFERENCES users(user_id)
    ON DELETE CASCADE
);

CREATE TABLE IF NOT EXISTS recommendations (
  recommendation_id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  indicator_id INT NOT NULL,
  company_name VARCHAR(100) NOT NULL,
  recommendation ENUM('BUY', 'HOLD', 'SELL') NOT NULL,
  reason TEXT NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  CONSTRAINT fk_recommendations_user
    FOREIGN KEY (user_id) REFERENCES users(user_id)
    ON DELETE CASCADE,
  CONSTRAINT fk_recommendations_indicator
    FOREIGN KEY (indicator_id) REFERENCES computed_indicators(indicator_id)
    ON DELETE CASCADE
);
```

</details>

---

## 🚀 Getting Started

### ✅ Prerequisites

| Requirement | Recommended version |
|---|---|
| 🐍 Python | 3.10+ |
| 🐬 MySQL | 8.0+ |
| 📦 pip | Latest |
| 🧰 Git | Latest |
| 🌐 Browser | Chrome, Firefox, or Edge |

### 1. Clone the repository

```bash
git clone https://github.com/NJENGA-DEL/EQUISENSE.git
cd EQUISENSE
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv

# Linux / macOS
source venv/bin/activate

# Windows PowerShell
# venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Create the MySQL database

Start MySQL, then run the SQL schema above. You can paste it into MySQL Workbench, phpMyAdmin, or the MySQL shell.

Quick shell option:

```bash
mysql -u root -p
```

Then:

```sql
SOURCE /path/to/your/schema.sql;
```

### 5. Configure the database connection

Open `database.py` and replace the placeholder credentials with your local MySQL details:

```python
connection = mysql.connector.connect(
    host='localhost',
    database='equisense',
    user='root',
    password='YOUR_MYSQL_PASSWORD'
)
```

> [!IMPORTANT]
> Do **not** commit real database passwords or secret keys. The current code stores them directly in `database.py` and `app.py`; move them into environment variables before deploying publicly.

### 6. Verify the database connection

```bash
python test_db.py
```

Expected output:

```text
✅ Database connection successful!
```

If you see:

```text
❌ Connection failed!
```

Check that MySQL is running, the `equisense` database exists, and the credentials in `database.py` are correct.

### 7. Run the application

```bash
python app.py
```

Open your browser at:

```text
http://127.0.0.1:5000
```

> [!TIP]
> `app.py` currently runs with `debug=True` for local development. Set `debug=False` before sharing or deploying the app.

---

## 🧭 Usage Guide

### Step 1 — Register

Open the landing page and click **Get Started**. Enter your full name, email address, and password, then click **Create Account**.

### Step 2 — Log in

Enter your registered email and password on the login page. After authentication, you are redirected to your personal dashboard.

### Step 3 — Analyze a stock

From the dashboard or sidebar, click **Analyze Stock**. Enter:

| Field | Example |
|---|---|
| **Company Name** | Safaricom PLC |
| **Share Price (KES)** | 145.00 |
| **Earnings Per Share (EPS)** | 2.50 |
| **Current Revenue (KES)** | 5,000,000 |
| **Previous Revenue (KES)** | 4,500,000 |
| **Historical Closing Prices** | A comma-separated list of closing prices |

Example historical prices:

```text
140,142,139,145,148,150,147,152,155,153,158,160,157,162,165,163,168,170,167,172,175,173,178,180,177,182
```

Click **Run Analysis**.

### Step 4 — View results

The results page displays:

- 🟢🟡🔴 The final **BUY / HOLD / SELL** recommendation.
- 💬 A plain-language reason for the decision.
- 🧮 All seven computed indicators.
- 🔗 Buttons to analyze another stock or view history.

### Step 5 — Review history

Click **My History** in the sidebar to see every past analysis, including the company name, recommendation, P/E ratio, RSI, MACD, MA-50, MA-200, and date.

### Step 6 — Manage your profile

Click your name in the top-right corner or **Profile** in the sidebar to:

- Update your full name and email address.
- View your member-since date.
- Change your password with current-password verification.

---

## 🧪 Testing

### Database smoke test

```bash
python test_db.py
```

This checks that the application can connect to the configured MySQL database.

### Manual test checklist

| Check | Expected result |
|---|---|
| Register a new account | Account is created and a success message appears. |
| Log in with valid credentials | Redirect to the dashboard. |
| Log in with invalid credentials | Error message; no session created. |
| Submit a complete stock analysis | Results page shows recommendation and indicators. |
| Submit invalid or incomplete data | Error is flashed; user is redirected to the form. |
| View history | Past analyses appear in reverse chronological order. |
| Update profile details | Changes are saved and reflected in the session. |
| Change password | Current password is verified; new password is hashed and saved. |
| Log out | Session is cleared and user returns to login. |

> [!NOTE]
> The repository currently includes the database connectivity test in `test_db.py`. The full academic report documents additional unit, integration, system, and usability testing performed during development.

---

## 🛠 Tech Stack

| Layer | Technology | Role |
|---|---|---|
| 🐍 **Language** | Python 3.x | Application logic and indicator calculations. |
| 🌐 **Web framework** | Flask 3.1.3 | Routing, sessions, form handling, template rendering. |
| 🧩 **Templates** | Jinja2 3.1.6 | Server-rendered HTML pages. |
| 🎨 **Frontend** | HTML5, CSS3, inline SVG | Landing page, dashboard, cards, tables, forms, icons. |
| 🔤 **Font** | Inter (Google Fonts) | Clean, modern typography. |
| 🔐 **Authentication** | bcrypt 5.0.0, Flask sessions | Password hashing and logged-in state. |
| 🗄️ **Database** | MySQL + mysql-connector-python 9.6.0 | Persistent storage for users, inputs, indicators, and recommendations. |
| 🧠 **AI approach** | Rule-based expert system | Transparent IF-THEN inference with no machine-learning model. |
| 🧰 **Tooling** | Git, GitHub, pip, venv | Version control and dependency management. |

### Pinned dependencies

```text
bcrypt==5.0.0
blinker==1.9.0
click==8.3.1
Flask==3.1.3
itsdangerous==2.2.0
Jinja2==3.1.6
MarkupSafe==3.0.3
mysql-connector-python==9.6.0
Werkzeug==3.1.6
```

---

## 🎨 Design System

EquiSense uses a small, consistent color palette defined in `static/style.css`.

| Swatch | Color | Hex | Used for |
|---|---|---|---|
| 🟢 | Mint | `#00C896` | Primary actions, brand accent, BUY state |
| 🔵 | Deep Navy | `#16213E` | Sidebar, auth background, dark sections |
| ⚪ | Cloud | `#F5F6FA` | Dashboard canvas |
| ⚫ | Ink | `#1A1A2E` | Main text and headings |
| 🔴 | Coral Red | `#EF4444` | SELL state, errors, danger alerts |
| 🟡 | Amber | `#F59E0B` | HOLD state, warnings |
| 🔷 | Info Blue | `#3B82F6` | Informational accents |
| ⚪ | Card White | `#FFFFFF` | Cards, tables, forms |

### UI highlights

- 🌑 Dark navy authentication screens with decorative floating shapes.
- 🌿 Mint-green brand accent and primary buttons.
- 🃏 Card-based dashboard with color-coded stat tiles.
- 📊 Dedicated results banner for BUY, HOLD, or SELL.
- 🏷️ Colored badges in the history table.
- ✍️ Inter font with inline SVG icons for a clean, modern feel.
- 🧭 Persistent sidebar navigation across all authenticated pages.

---

## 🔐 Security Notes

### What is already implemented

- ✅ Passwords are hashed with **bcrypt** before being stored.
- ✅ Login verifies the submitted password against the stored hash.
- ✅ Authenticated routes check for `user_id` in the Flask session.
- ✅ SQL statements use **parameterized queries** (`%s`) instead of string concatenation.
- ✅ Logout clears the session.
- ✅ Profile password changes require the current password.

### Before deploying to production

- ⚠️ Move the hardcoded database credentials from `database.py` into environment variables.
- ⚠️ Move the Flask `secret_key` from `app.py` into an environment variable.
- ⚠️ Set `debug=False` and use a production WSGI server.
- ⚠️ Add CSRF protection to all POST forms.
- ⚠️ Serve the app over HTTPS and set secure session-cookie flags.
- ⚠️ Add rate limiting or lockout protection to login and registration.
- ⚠️ Rotate any credentials that may have been committed to version control.
- ⚠️ Restrict database user permissions to only what the app needs.

---

## ⚠ Limitations

EquiSense is intentionally scoped as an academic decision-support system. Current limitations include:

| Limitation | Impact |
|---|---|
| 📝 **Manual data entry** | The user must supply all prices and financial figures; the system does not fetch them automatically. |
| 📡 **No live market feeds** | Recommendations may be based on outdated or incomplete data. |
| 🏢 **One company at a time** | The app does not yet compare multiple stocks or analyze a full portfolio. |
| 🧠 **Simplified rule base** | The 11 rules capture core fundamentals and technical signals but are not a complete trading strategy. |
| 🌍 **No macro-event handling** | Political crises, pandemics, natural disasters, and sudden shocks are outside the rule base. |
| 📉 **Depends on input accuracy** | Incorrect or fabricated inputs produce unreliable recommendations. |
| 💼 **Not financial advice** | The system is an educational tool and does not replace a licensed financial advisor. |
| 🔌 **Internal API only** | The Flask route layer is not designed as a public third-party API. |
| 📱 **Basic responsiveness** | The UI is designed primarily for desktop use and can be improved for mobile screens. |

---

## 🛣 Roadmap

Planned improvements from the project report and future-development notes:

- [ ] 📡 Integrate live market data APIs such as Alpha Vantage, Twelve Data, or the NSE data portal.
- [ ] 📊 Add multi-stock and portfolio analysis.
- [ ] 🧮 Introduce a risk score alongside each recommendation.
- [ ] 🗄️ Move the IF-THEN knowledge base into a database-driven `rules` table.
- [ ] 🛠️ Add an admin interface for reviewing and editing rules.
- [ ] ☁️ Deploy to a cloud platform such as PythonAnywhere, Railway, or a VPS.
- [ ] 📱 Improve the mobile layout and accessibility.
- [ ] 🔔 Add alerts or notifications for watchlist stocks.
- [ ] 🧪 Expand automated unit, integration, and end-to-end tests.
- [ ] 📈 Add charts for historical price trends and indicator movement.

---

## 🧩 Extending EquiSense

### Add a new indicator

1. Add a calculation function to `calculator.py`.
2. Include the new value in the dictionary returned by `run_calculator()`.
3. Add a database column to `computed_indicators` if you want to persist it.
4. Update `templates/results.html` and `templates/history.html` to display it.
5. Add rules that use the new indicator in `expert_system.py`.

### Add a new rule

Open `expert_system.py` and add a conditional block inside `run_expert_system()`:

```python
if rsi and pe_ratio:
    if rsi < 25 and pe_ratio < 12:
        return {
            'recommendation': 'BUY',
            'reason': 'Deeply oversold with a very low P/E ratio.'
        }
```

Every rule must return a dictionary with:

- `recommendation` — `BUY`, `HOLD`, or `SELL`
- `reason` — a plain-language explanation

Rules are evaluated in order, so place more specific rules above broader ones.

### Add a new page

1. Add a Flask route in `app.py`.
2. Create a Jinja2 template in `templates/`.
3. Add a sidebar link to the authenticated pages.
4. Add any new styles to `static/style.css`.

---

## 📚 Documentation

| Resource | Description |
|---|---|
| 📄 [`Equisense.docx`](./Equisense.docx) | Full academic project report: declaration, abstract, objectives, literature review, methodology, requirements, system analysis, design diagrams, implementation, testing, deployment, limitations, and recommendations. |
| 🐍 `app.py` | Flask routes, session handling, and database orchestration. |
| 🧮 `calculator.py` | Readable, dependency-free indicator calculations. |
| 🤖 `expert_system.py` | The IF-THEN knowledge base and inference logic. |
| 🗄️ `database.py` | MySQL connection helper. |
| 🎨 `static/style.css` | Complete custom design system and page styling. |

---

## 👥 Team and Credits

**Project:** EquiSense — Expert System for Stock Management

**Institution:** Dedan Kimathi University of Technology (DeKUT)
**Programme:** Bachelor of Science in Computer Science
**Year:** 2026

| Name | Registration Number | Role |
|---|---|---|
| **Njenga John** | C026-01-0798/2024 | Project Developer |
| **Elisha Muthomi** | C026-01-0789/2024 | Project Developer |
| **Mwaura Joseph** | C026-01-0753/2024 | Project Developer |

**Project Supervisor:** Wily Mburu

### Acknowledgements

We thank the Lord for guidance and strength throughout this academic journey, our families for their unwavering support, our project supervisor Mr. Mburu for continuous guidance and constructive feedback, our lecturers for the knowledge that shaped this project, and Dedan Kimathi University of Technology for providing the environment and resources to bring EquiSense to life.

---

## 📄 License

This repository is an **academic project** submitted in partial fulfilment of the requirements for the award of a Bachelor of Science in Computer Science at Dedan Kimathi University of Technology.

No open-source license file is currently included. All rights remain with the authors unless otherwise stated. For reuse, adaptation, or collaboration, please contact the project authors through the repository.

---

<div align="center">

### 🌟 “Transparent analysis. Explainable decisions. Smarter investing.”

**Built with 💚 at Dedan Kimathi University of Technology · 2026**

<sub>EquiSense is a decision-support tool, not a substitute for professional financial advice.</sub>

<br /><br />

**⭐ If EquiSense inspired you, consider starring the repository!**

</div>
