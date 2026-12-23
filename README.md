<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a8a,50:2563eb,100:38bdf8&height=210&section=header&text=Campus%20Placement%20Portal&fontSize=40&fontColor=ffffff&fontAlignY=38&desc=End-to-End%20Recruitment%20and%20Drive%20Management%20%7C%20Flask%20%2B%20SQLite%20%2B%20OpenAPI&descAlignY=60&descSize=17&animation=fadeIn" width="100%" alt="Campus Placement Portal Banner" />
  <p>
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=16&duration=3000&pause=1000&color=60A5FA&center=true&vCenter=true&width=760&height=34&lines=Centralized+Admin%2C+Company+and+Student+Placement+Workflows;Multi-Role+Drive+Packages%2C+Resume+Uploads+and+LPA+Analytics;Modular+Flask+Blueprints+with+OpenAPI+3.0+REST+Endpoints" alt="Animated Highlights" />
  </p>


<p>
  <a href="https://github.com/j-pushkaraj/MAD_1_Placement_Portal_Application/stargazers"><img src="https://img.shields.io/github/stars/j-pushkaraj/MAD_1_Placement_Portal_Application?style=for-the-badge&color=2563eb&logo=github" alt="GitHub Stars" /></a>
  <a href="https://github.com/j-pushkaraj/MAD_1_Placement_Portal_Application/network/members"><img src="https://img.shields.io/github/forks/j-pushkaraj/MAD_1_Placement_Portal_Application?style=for-the-badge&color=1d4ed8&logo=github" alt="GitHub Forks" /></a>
  <img src="https://img.shields.io/github/repo-size/j-pushkaraj/MAD_1_Placement_Portal_Application?style=for-the-badge&color=0284c7" alt="Repo Size" />
  <img src="https://img.shields.io/github/last-commit/j-pushkaraj/MAD_1_Placement_Portal_Application?style=for-the-badge&color=0369a1" alt="Last Commit" />
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask" />
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white" alt="SQLAlchemy" />
  <img src="https://img.shields.io/badge/Flask--Login-1e3a8a?style=for-the-badge&logo=python&logoColor=white" alt="Flask-Login" />
  <img src="https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" alt="Bootstrap" />
  <img src="https://img.shields.io/badge/OpenAPI-3.0-6BA539?style=for-the-badge&logo=openapiinitiative&logoColor=white" alt="OpenAPI 3.0" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
</p>

<p>
  <a href="#overview"><strong>Overview</strong></a> •
  <a href="#features"><strong>Features</strong></a> •
  <a href="#architecture"><strong>Architecture</strong></a> •
  <a href="#tech-stack"><strong>Tech Stack</strong></a> •
  <a href="#getting-started"><strong>Getting Started</strong></a> •
  <a href="#routes-and-api"><strong>Routes & API</strong></a> •
  <a href="#structure"><strong>Structure</strong></a>
</p>

</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="overview"></a>
## 🌟 Overview

**MAD 1 Placement Portal Application** is a centralized web platform engineered for university placement cells to coordinate **Students**, **Recruiting Companies**, and **Institute Administrators** across the entire campus hiring lifecycle.

Built with modular **Flask Blueprints**, **Flask-Login** session security, **SQLAlchemy ORM**, and an **OpenAPI 3.0** documented JSON API (`api.yaml`), the portal handles:

- **✅ Multi-Stage Governance**: Companies and placement drives go through explicit Admin approval queues (`Pending → Approved / Rejected`) before becoming visible to students.
- **💼 Multi-Role Drive Packages (`DriveJob`)**: A single placement drive can publish multiple job roles with distinct compensation packages (in LPA), letting companies select candidates for specific roles.
- **📎 Secure Document Uploads**: Integrated upload handling for student resumes (`static/uploads/resumes/`) and company logos (`static/uploads/logos/`).
- **🛡️ Placement Integrity Controls**: Database-enforced unique application constraints, blacklisting for both students and companies, deadline filtering, and placement status locks once a student is marked `Placed`.

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="features"></a>
## 🎯 Role-Based Features Showcase

| Role | Core Capabilities | Governance & Workflow Highlights |
|---|---|---|
| **🏛️ Admin (Placement Cell)** | • Executive KPI dashboard (students, placed count, companies, drives, applications, pending queues)<br>• Search & filter companies, students (by ID, name, or contact), drives, and applications<br>• Historical placement ledger with automated **average LPA package** calculation | • Approve, Reject, Blacklist, Unblacklist, or Delete companies & drives<br>• Mark students as **Placed** (assigning company, LPA package, and role) or reset placement status<br>• Blacklist or remove student profiles |
| **🏢 Recruiting Company** | • Registration with company logo upload & HR contact metadata<br>• Create, edit, close, and delete placement drives with multi-role `DriveJob` packages<br>• Cross-drive applicant funnel (`All`, `Applied`, `Shortlisted`, `Selected`, `Rejected`) | • Login gated until Admin approves registration<br>• Drives remain `Pending` until Placement Cell approval<br>• Shortlist, reject, or select applicants for a specific offered role |
| **🎓 Student** | • Registration & profile management (department, CGPA, contact, resume PDF upload)<br>• Browse active `Approved` placement drives with upcoming deadlines<br>• One-click drive application & complete chronological application history | • Duplicate-application prevention via DB unique constraint<br>• Automatic blocks for blacklisted or already-placed students<br>• Detailed drive inspection with offered role & package breakdowns |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="architecture"></a>
## 🏗️ System Architecture

```mermaid
flowchart TD
    subgraph Client["Browser Client - Bootstrap 5 + Jinja2"]
        AdminUI["Admin Placement Cell UI"]
        CompUI["Company Recruiter UI"]
        StudUI["Student Candidate UI"]
        ExtClient["External API Consumers"]
    end

    subgraph FlaskApp["Flask Web Server (Port 5005)"]
        Auth["Core Auth & File Uploads (app.py + Flask-Login)"]
        AdminBP["Admin Blueprint (/admin)"]
        CompBP["Company Blueprint (/company)"]
        StudBP["Student Blueprint (/student)"]
        ApiBP["JSON REST API (/api + api.yaml)"]
    end

    subgraph Persistence["Storage Layer"]
        DB[("SQLite - instance/placement_portal.db")]
        Uploads["Static Uploads (resumes/ & logos/)"]
    end

    AdminUI --> Auth
    CompUI --> Auth
    StudUI --> Auth
    Auth --> AdminBP
    Auth --> CompBP
    Auth --> StudBP
    ExtClient -->|GET JSON| ApiBP

    AdminBP --> DB
    CompBP --> DB
    StudBP --> DB
    ApiBP --> DB
    CompBP --> Uploads
    StudBP --> Uploads
    Auth --> Uploads

    style AdminUI fill:#1e3a8a,stroke:#60a5fa,color:#ffffff
    style CompUI fill:#1d4ed8,stroke:#93c5fd,color:#ffffff
    style StudUI fill:#0284c7,stroke:#7dd3fc,color:#ffffff
    style ExtClient fill:#0f766e,stroke:#5eead4,color:#ffffff
    style Auth fill:#0f172a,stroke:#38bdf8,color:#ffffff
    style AdminBP fill:#1e40af,stroke:#93c5fd,color:#ffffff
    style CompBP fill:#1e40af,stroke:#93c5fd,color:#ffffff
    style StudBP fill:#1e40af,stroke:#93c5fd,color:#ffffff
    style ApiBP fill:#065f46,stroke:#34d399,color:#ffffff
    style DB fill:#0c4a6e,stroke:#38bdf8,color:#ffffff
    style Uploads fill:#334155,stroke:#94a3b8,color:#ffffff
```

### 🗄️ Relational Data Model

- **`User`** → Base authentication & RBAC (`admin`, `company`, `student`) with 1:1 links to `Company` or `Student`.
- **`Company`** → Recruiter profile, logo, approval state (`Pending`, `Approved`, `Rejected`), blacklist flag, and 1:N `PlacementDrive`.
- **`PlacementDrive` + `DriveJob`** → Drive metadata, eligibility, deadline, approval state, and cascading 1:N offered role/package rows.
- **`Student` + `Application`** → Academic profile, resume path, cached final placement outcome (`placed_company_id`, `placed_role`, `package`), and unique `(student_id, drive_id)` applications linked to an optional `selected_job_id`.

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="tech-stack"></a>
## 💻 Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Web Framework** | ![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white) | Modular Blueprint routing (`admin`, `company`, `student`, `api`) & Jinja2 templating |
| **Authentication** | ![Flask-Login](https://img.shields.io/badge/Flask--Login-2563eb?style=flat-square&logo=python&logoColor=white) | Session lifecycle management & custom role-based route decorators |
| **ORM & Database** | ![SQLAlchemy](https://img.shields.io/badge/Flask--SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white) | Relational modeling, unique constraints, and local persistent storage |
| **Frontend UI** | ![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=flat-square&logo=bootstrap&logoColor=white) ![HTML5](https://img.shields.io/badge/Jinja2_%20_HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) | Responsive role-specific dashboards, modals, and Inter typography |
| **API Specification** | ![OpenAPI](https://img.shields.io/badge/OpenAPI-3.0-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white) | Machine-readable schema for JSON endpoints in `api.yaml` |

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="getting-started"></a>
## 🚀 Getting Started

### Prerequisites
- **Python** `3.8+`

### Installation & Setup

1. **Clone the repository**:
   ```bash
   git clone https://github.com/j-pushkaraj/MAD_1_Placement_Portal_Application.git
   cd MAD_1_Placement_Portal_Application
   ```

2. **Create and activate a virtual environment**:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate       # Windows: .venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Initialize the SQLite database & seed the Admin account**:
   ```bash
   python setup_db.py
   ```
   > Creates `instance/placement_portal.db` and seeds the default Institute Placement Cell administrator.

5. **Launch the Flask server**:
   ```bash
   python app.py
   ```
   > Open **`http://127.0.0.1:5005`** in your browser.

### 🔑 Default Credentials

| Role | Username | Password | Email |
|---|---|---|---|
| **Admin (Placement Cell)** | `admin` | `admin123` | `admin@institute.edu` |

> Students and Companies can self-register directly via `/register/student` and `/register/company`. Newly registered companies require Admin approval before logging in.

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="routes-and-api"></a>
## 🔌 Routes & JSON API

<details open>
<summary><strong>Click to expand / collapse JSON REST API & Role Routes</strong></summary>

### 📡 JSON REST API (`/api` — OpenAPI 3.0 Spec in `api.yaml`)
| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/students` | Returns all registered students (`id`, `full_name`, `department`, `cgpa`, `placement_status`). |
| `GET` | `/api/companies` | Returns all registered companies (`id`, `name`, `approval_status`, `is_blacklisted`). |
| `GET` | `/api/drives` | Returns all placement drives (`id`, `company`, `job_title`, `status`, `deadline`). |
| `GET` | `/api/applications` | Returns all student applications (`id`, `student`, `drive`, `company`, `status`, `date`). |

### 🌐 Web Application Blueprints
| Prefix | Key Routes | Role Access |
|---|---|---|
| `/` | `/`, `/login`, `/register/student`, `/register/company`, `/logout` | Public / Auth |
| `/admin` | `/dashboard`, `/companies` (approve/reject/blacklist/delete), `/students` (place/reset/blacklist/delete), `/placed-students`, `/drives`, `/applications`, `/placement-history` | Admin Only |
| `/company` | `/dashboard`, `/profile`, `/drives`, `/drive/edit/<id>`, `/drive/close/<id>`, `/drive/delete/<id>`, `/drive/<id>/applications`, `/application/<id>/status/<status>`, `/applications/all/<status_filter>` | Approved Company |
| `/student` | `/dashboard`, `/drives`, `/drive/<id>`, `/apply/<id>`, `/profile`, `/history` | Student Only |

</details>

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

<a id="structure"></a>
## 📂 Project Structure

```text
MAD_1_Placement_Portal_Application/
├── app.py                         # Flask app initialization, auth & file upload routes (Port 5005)
├── models.py                      # SQLAlchemy models (User, Company, Student, PlacementDrive, DriveJob, Application)
├── setup_db.py                    # One-time database creation & default admin seeder
├── admin.py                       # Admin Blueprint (/admin/*)
├── company.py                     # Company Blueprint (/company/*)
├── student.py                     # Student Blueprint (/student/*)
├── api.py                         # JSON REST API Blueprint (/api/*)
├── api.yaml                       # OpenAPI 3.0.0 specification for /api endpoints
├── requirements.txt               # Python dependencies (Flask, Flask-SQLAlchemy, Flask-Login)
├── static/
│   ├── css/style.css              # Custom portal styling
│   └── uploads/                   # Auto-created resumes/ & logos/ upload directories
├── templates/
│   ├── base.html                  # Role-aware Bootstrap 5.3 navigation layout
│   ├── index.html & login.html    # Landing & authentication views
│   ├── admin/                     # 7 admin templates (dashboard, companies, students, drives, placed, history, applications)
│   ├── company/                   # 8 company templates (dashboard, drives, edit_drive, applications, all_applications, profile, pending, register)
│   └── student/                   # 6 student templates (dashboard, drives, drive_details, history, profile, register)
└── README.md
```

<div align="center">
  <img src="https://raw.githubusercontent.com/j-pushkaraj/j-pushkaraj/main/assets/divider.svg?v=3" width="100%" alt="" />
</div>

## 👤 Author

<div align="center">

Built by **[Pushkaraj Joshi](https://github.com/j-pushkaraj)** · Repository: [MAD_1_Placement_Portal_Application](https://github.com/j-pushkaraj/MAD_1_Placement_Portal_Application)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a8a,50:2563eb,100:38bdf8&height=110&section=footer" width="100%" alt="Footer Wave" />

</div>
