<div align="center">

<img src="assets/logo/logo.png" alt="EduVision AI Logo" width="130" />

# EduVision AI

**AI-enhanced student performance prediction, academic risk monitoring, and management desktop app**  
*Angkor University · Python Programming I Assignment · Python 3.11 · CustomTkinter · SQLite · Scikit-Learn*

<p>
  <img src="https://img.shields.io/badge/course-Python%20Programming%20I-3776AB?style=flat-square&labelColor=18191D" alt="Python Programming I Assignment" />
  <img src="https://img.shields.io/badge/UI-CustomTkinter%205.2.2-18191D?style=flat-square" alt="CustomTkinter UI" />
  <img src="https://img.shields.io/badge/language-Python%203.11-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3.11" />
  <img src="https://img.shields.io/badge/AI-Scikit--Learn%20%7C%20Random%20Forest-F7931E?style=flat-square&labelColor=18191D" alt="Scikit-Learn Random Forest" />
  <img src="https://img.shields.io/badge/database-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite Database" />
</p>

<p>
  <a href="#about-the-project">About</a> •
  <a href="#key-highlights">Key Highlights</a> •
  <a href="#core-modules">Core Modules</a> •
  <a href="#architecture">Architecture</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#roles--usage">Roles &amp; Usage</a> •
  <a href="#developer">Developer</a>
</p>

</div>

---

## About the Project

**EduVision AI** is a desktop student management and predictive analytics application built for the **Python Programming I** assignment at **Angkor University**. It brings academic record management, **Random Forest** machine learning predictions, **personalized intervention recommendations**, **Matplotlib analytics**, and **PDF/Excel reporting** into one dark-themed **CustomTkinter** application backed by **SQLite**.

- **Three roles, one desktop app:** Role-based navigation for **Admin**, **Teacher**, and a no-login **Student Prediction Sandbox**.
- **Built to practice Python & ML:** Combines desktop GUI design (`customtkinter`), relational SQLite CRUD (`database/`), scikit-learn model training and inference (`ai/`), data visualization (`matplotlib`), and automated document generation (`reportlab`, `openpyxl`).
- **Ready to run out of the box:** Ships with a pre-seeded database (`600` students across `6` Angkor University classes) and pre-trained `.pkl` models so you can launch immediately after installing dependencies.

### Academic Research Topic

> **Artificial Intelligence in Student Management Systems to Enhance Academic Performance Monitoring and Intervention**

---

## Key Highlights

- **Dual Random Forest ML Pipeline (`ai/`):** Predicts both a student's expected academic score (`RandomForestRegressor`, `200` trees, `score_model.pkl`) and risk tier (`RandomForestClassifier`, `200` trees, `risk_model.pkl`) from **9 academic indicators**: `Attendance`, `Quiz`, `Homework`, `Assignment`, `Midterm`, `Final Exam`, `Participation`, `Project`, and `Behavior`.
- **Personalized Recommendation Engine (`ai/recommender.py`):** Evaluates weak indicators, performance patterns, strengths, and improvement potential using curated feedback templates for all 9 factors plus overall outlook guidance.
- **Role-Based Workspaces:**
  - **Admin Portal:** Full CRUD management for teachers, classes (with teacher assignments), and students, plus search and KPI overview dashboard.
  - **Teacher Portal:** Classroom and student views, assessment score entry, live AI prediction updates, **3 embedded dark-theme Matplotlib charts** (risk donut chart, assessment average bar chart, and score distribution trend plot), and report exports.
  - **Student Prediction Sandbox:** Login-free predictor where users enter the 9 scores manually to preview AI scores, risk level, recommendations, and export an individual PDF report without altering the database.
- **Automated PDF & Excel Reporting (`reports/`):** Exports formatted **landscape A4 class PDF reports** (`reportlab`), **portrait A4 individual student PDF reports** (`reportlab`), and color-coded **Excel workbooks** (`openpyxl`) highlighting Low, Medium, and High risk students.
- **Pre-Seeded University Dataset (`database/eduvision.db`):** Includes **6 relational tables** (`admins`, `teachers`, `classes`, `students`, `assessments`, `predictions`) pre-populated with `1` admin, `6` teachers, `6` classes (`AU-IT`, `AU-CS`, `AU-ITSD`, `AU-ITE`, `AU-MIS`, `AU-ML&AI`), and `600` students (`AU001`–`AU600`).

---

## Core Modules

| Module | Source | Key Features | Technical Details |
| :--- | :--- | :--- | :--- |
| **App Entry & Shell** | `app.py`, `ui/main_window.py`, `ui/dashboard_page.py`, `ui/role_selection_page.py` | Dark-theme sidebar navigation, overview dashboard, role selector, About AI & About Project pages | `customtkinter.CTk` router, `zoomed` window startup (`minsize 1300×800`), shared UI templates |
| **Admin Portal** | `ui/admin/dashboard.py`, `academic_management.py`, `student_management.py`, `student_class_detail.py` | Teacher/class/student CRUD, teacher-to-class assignment, search, modal add/delete dialogs | Modular `DashboardShell`, SQLite CRUD integration, `CTkToplevel` dialogs |
| **Teacher Portal** | `ui/teacher/dashboard.py`, `classroom_page.py`, `class_detail_page.py`, `students_page.py`, `grade_entry_page.py`, `assessment_page.py`, `analytics_page.py`, `analytics_charts.py` | Class KPIs, assessment grading, AI re-prediction, interactive charts, class & student exports | Embedded `matplotlib` via `FigureCanvasTkAgg`, session tracking (`database/session.py`) |
| **Student Sandbox** | `ui/student/preview_page.py` | Instant score & risk preview, recommendation readout, PDF export | Stateless inference (no DB writes), calls `predict_student()` & `generate_recommendation()` |
| **AI & Recommender** | `ai/trainer.py`, `ai/predictor.py`, `ai/recommender.py` | Model training, real-time score & risk prediction, structured feedback reports | `RandomForestClassifier` & `RandomForestRegressor` (`n_estimators=200`), `joblib` `.pkl` persistence |
| **Database Layer** | `database/db.py`, `schema.py`, `seed.py`, `crud.py`, `session.py` | Schema creation, synthetic demo seeding, analytics queries, full CRUD helpers | `sqlite3` local DB (`database/eduvision.db`), parameterized SQL queries |
| **Report Generators** | `reports/pdf_generator.py`, `student_pdf_generator.py`, `excel_generator.py` | Landscape class PDFs, portrait student PDFs, styled Excel sheets with risk fills | `reportlab.platypus`, `openpyxl` styling, `tkinter.filedialog` save prompts |

---

## Architecture

```mermaid
flowchart LR
    Entry["app.py\n(Application Entry Point)"]
    Shell["MainWindow\n(Sidebar Router & Theme)"]
    Admin["Admin Portal\n(Teachers · Classes · Students)"]
    Teacher["Teacher Portal\n(Grades · Analytics · Exports)"]
    Student["Student Sandbox\n(No-Login Predictor)"]
    CRUD["database/crud.py\n(SQLite · eduvision.db)"]
    AI["ai/predictor.py\n(risk_model & score_model)"]
    Rec["ai/recommender.py\n(Template Feedback Engine)"]
    Charts["analytics_charts.py\n(Matplotlib Figures)"]
    Reports["reports/\n(ReportLab PDF · OpenPyXL Excel)"]

    Entry --> Shell
    Shell --> Admin & Teacher & Student
    Admin <--> CRUD
    Teacher <--> CRUD
    Teacher --> Charts & Reports
    Teacher --> AI & Rec
    Student --> AI & Rec & Reports
```

### Technical Stack

| Layer | Technology |
| :--- | :--- |
| **Language & Runtime** | **Python 3.11** |
| **Desktop GUI** | **CustomTkinter 5.2.2**, Pillow 12.2.0 (`PIL`), DarkDetect 0.8.0 |
| **Machine Learning** | **Scikit-Learn 1.8.0** (`RandomForestClassifier`, `RandomForestRegressor`), Joblib 1.5.3, SciPy 1.17.1 |
| **Data Processing** | **Pandas 3.0.3**, **NumPy 2.4.6** |
| **Database** | **SQLite** (Python standard library `sqlite3`) |
| **Data Visualization** | **Matplotlib 3.10.9** (`FigureCanvasTkAgg`), Plotly 6.7.0 *(installed)* |
| **Report Export** | **ReportLab 4.5.1** (PDF), **OpenPyXL 3.1.5** (Excel `.xlsx`) |
| **Packaging** | PyInstaller 6.20.0 *(listed in `requirements.txt`)* |

---

## Repository Structure

```text
student-performance-prediction/
├── ai/                               # Machine learning & recommendation layer
│   ├── model/
│   │   ├── risk_model.pkl            # Pre-trained RandomForestClassifier (~247 KB)
│   │   └── score_model.pkl           # Pre-trained RandomForestRegressor (~10.4 MB)
│   ├── predictor.py                  # Loads .pkl models & runs predict_student()
│   ├── recommender.py                # 9-factor template recommendation generator
│   └── trainer.py                    # Retrains both models from SQLite assessments
├── assets/
│   ├── icons/                        # Role icons (admin, teacher, student)
│   ├── logo/
│   │   └── logo.png                  # EduVision AI emblem
│   ├── images/                       # Image asset folder
│   └── themes/                       # Theme asset folder
├── database/
│   ├── crud.py                       # CRUD, auth, search & analytics SQL queries
│   ├── db.py                         # SQLite connection helper (eduvision.db)
│   ├── eduvision.db                  # Pre-seeded database (600 students, 6 classes)
│   ├── schema.py                     # Creates the 6 relational tables
│   ├── seed.py                       # Inserts demo admin, teachers, classes & students
│   └── session.py                    # Active teacher session state
├── reports/
│   ├── excel_generator.py            # Styled class Excel workbook exporter
│   ├── pdf_generator.py              # Landscape A4 class PDF report exporter
│   └── student_pdf_generator.py      # Portrait A4 individual student PDF exporter
├── ui/
│   ├── admin/                        # Admin dashboard, CRUD pages & modal dialogs
│   ├── components/                   # Shared DashboardShell & LoginTemplate
│   ├── student/                      # No-login StudentPreviewPage sandbox
│   ├── teacher/                      # Classrooms, grading, analytics charts & details
│   ├── about_ai_page.py              # In-app explanation of AI factors & risk tiers
│   ├── about_project_page.py         # In-app project overview & tech stack page
│   ├── dashboard_page.py             # Main landing dashboard
│   ├── main_window.py                # Root CTk window & page router
│   └── role_selection_page.py        # Admin / Teacher / Student role picker
├── app.py                            # Application entry point
├── requirements.txt                  # Pinned Python dependencies
├── LICENSE                           # MIT License
└── README.md
```

---

## Screenshots

<p align="center">
  <img width="48%" alt="EduVision AI Screenshot 1" src="https://github.com/user-attachments/assets/e21e40eb-2196-45e2-876d-1391aad5045f" />
  <img width="48%" alt="EduVision AI Screenshot 2" src="https://github.com/user-attachments/assets/0d596674-ff2e-4628-9395-0a5da9abfe3f" />
</p>
<p align="center">
  <img width="48%" alt="EduVision AI Screenshot 3" src="https://github.com/user-attachments/assets/b8e68f93-a43e-48ff-b062-40eabf213c50" />
  <img width="48%" alt="EduVision AI Screenshot 4" src="https://github.com/user-attachments/assets/bfd6094a-753c-4613-95b8-cfbc9260f837" />
</p>
<p align="center">
  <img width="48%" alt="EduVision AI Screenshot 5" src="https://github.com/user-attachments/assets/73df297b-ae41-4772-aa01-af738596ea86" />
  <img width="48%" alt="EduVision AI Screenshot 6" src="https://github.com/user-attachments/assets/8fc98ecf-c8e5-431b-8d1e-a2fd4ecfc7aa" />
</p>

---

## Getting Started

### Prerequisites

- **Python 3.11.x** *(recommended — dependencies in `requirements.txt` were developed and tested with Python 3.11)*
- **Windows 10 / 11** *(recommended for best CustomTkinter window behavior)*
- **Git** *(optional, for cloning the repository)*

### Quick Start

```powershell
# Clone the repository
git clone https://github.com/Laykimhoung/student-performance-prediction.git
cd student-performance-prediction

# Create and activate a Python 3.11 virtual environment (Windows)
py -3.11 -m venv .venv
.venv\Scripts\activate

# Install dependencies (may take 5–10 minutes on first install)
pip install -r requirements.txt

# Launch EduVision AI from the project root
python app.py
```

On **macOS / Linux**, activate the environment with `source .venv/bin/activate`.

> [!NOTE]
> The repository already includes the pre-seeded SQLite database (`database/eduvision.db`) and trained Random Forest models (`ai/model/*.pkl`). Most users only need to install dependencies and run `python app.py`.

<details>
<summary><strong>Troubleshooting PowerShell &amp; Installation Issues</strong></summary>

#### PowerShell Script Execution Disabled
If activating `.venv` fails with `running scripts is disabled on this system`, open **PowerShell as Administrator** and run:

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Type `Y` and press **Enter**, then run `.venv\Scripts\Activate.ps1` again.

#### Missing Modules (`customtkinter`, `PIL`, etc.)
Recreate the virtual environment cleanly:

```powershell
deactivate
Remove-Item -Recurse -Force .venv
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

</details>

### Rebuild Database & Retrain AI Models *(Optional)*

To generate a fresh synthetic dataset and retrain both Random Forest models from scratch:

```bash
# 1. Remove the existing database file (Windows PowerShell: Remove-Item database\eduvision.db)
rm database/eduvision.db

# 2. Recreate tables
python -m database.schema

# 3. Seed demo records (1 admin, 6 teachers, 6 classes, 600 students)
python -m database.seed

# 4. Retrain and overwrite ai/model/risk_model.pkl and ai/model/score_model.pkl
python -m ai.trainer

# 5. Launch the app
python app.py
```

---

## Roles & Usage

### Demo Login Credentials

| Role | Username | Password | Notes |
| :--- | :--- | :--- | :--- |
| **Admin** | `admin` | `admin123` | Full management of teachers, classes, and students |
| **Teacher** | `teacher1` – `teacher6` | `123` | Pre-assigned to `AU-IT`, `AU-CS`, `AU-ITSD`, `AU-ITE`, `AU-MIS`, `AU-ML&AI` |
| **Student Sandbox** | *None* | *None* | No login required; predictions are not saved to SQLite |

### Role Capabilities & Risk Classification

| Role | Core Capabilities | Output / Storage |
| :--- | :--- | :--- |
| **Admin** | Manage teachers, classes, teacher assignments, and student records; view system KPIs | Persisted directly in `database/eduvision.db` |
| **Teacher** | Monitor classrooms, enter 9 assessment scores, run AI predictions, view Matplotlib analytics, export reports | Updates SQLite + exports class PDF/Excel & student PDF |
| **Student Sandbox** | Enter the 9 assessment scores manually to preview predicted score, risk tier, and advice | Read-only preview + optional individual PDF export |

| Risk Level | Description | Recommended Action |
| :--- | :--- | :--- |
| 🟢 **Low Risk** | Student is performing well | Maintain current study habits and consistency |
| 🟡 **Medium Risk** | Student requires monitoring | Focus revision on weaker indicators and track progress |
| 🔴 **High Risk** | Student is at academic risk | Immediate targeted intervention and support |

### How the System Works

1. **Data Collection:** Teachers record the 9 assessment indicators (`Attendance`, `Quiz`, `Homework`, `Assignment`, `Midterm`, `Final`, `Participation`, `Project`, `Behavior`) — or users test values inside the Student Sandbox.
2. **Academic Evaluation:** The system stores scores and computes each student's overall average across the 9 indicators.
3. **AI Prediction:** Both Random Forest models (`score_model.pkl` and `risk_model.pkl`) predict the expected score and classify the risk tier (`Low`, `Medium`, or `High`).
4. **Recommendation Generation:** `ai/recommender.py` builds tailored advice based on weak indicators, performance patterns, strengths, and improvement potential.
5. **Visualization & Reporting:** Results appear inside dark-theme Matplotlib analytics charts and can be exported as formatted **PDF** or **Excel** reports.

---

## Known Limitations

- **Demo Authentication Only:** `validate_admin()` and `validate_teacher()` in `database/crud.py` compare plaintext passwords in SQLite, and invalid login attempts print to the console instead of displaying an inline UI error message.
- **Synthetic Training Data:** `database/seed.py` generates randomized score bands for the `600` demo students, and `ai/trainer.py` fits both Random Forest models on the entire seeded dataset without a train/test validation split.
- **Relative Working Directory Paths:** Database, model, and icon paths (`database/eduvision.db`, `ai/model/*.pkl`, `assets/icons/*.png`) assume `python app.py` is launched from the repository root.
- **Placeholder Admin Subpages:** `ui/admin/analytics_page.py` and `ui/admin/reports_page.py` are empty placeholder files; analytics charts and PDF/Excel exports currently live in the Teacher module.
- **Windows Window Maximization:** `ui/main_window.py` calls `self.state("zoomed")`, which is tailored for Windows Tkinter behavior and may behave differently on macOS or Linux.

---

## Developer

### 👨‍💻 Lay Kimhoung
- **Role:** Computer Science Student (Xakuraii)
- **Course:** Python Programming I — Angkor University
- **Scope:** UI/UX design (`CustomTkinter`), SQLite schema & CRUD, Random Forest ML pipeline & recommender, Matplotlib analytics, and PDF/Excel reporting

## License

Licensed under the [MIT License](LICENSE) © 2026 Lay Kimhoung.

---

<div align="center">

**EduVision AI** — Python Programming I Assignment · **Angkor University**  
Built by **Lay Kimhoung (Xakuraii)** · Version 1.0 · 2026

</div>
