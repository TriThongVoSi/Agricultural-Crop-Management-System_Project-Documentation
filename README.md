<p align="center">
  <img src="3. Designs/1. Actor Farmer/b.1 Dashboard.png" alt="ACM Platform - Farmer Dashboard" width="800"/>
</p>

<h1 align="center">🌾 Agricultural Crop Management System (ACM)</h1>
<h3 align="center">Business Analyst Documentation Repository</h3>

<p align="center">
  <em>End-to-end BA artifacts for a comprehensive agricultural crop management web platform — from requirements elicitation to UI/UX design, database modeling, and QA testing.</em>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Role-Business%20Analyst-blue?style=for-the-badge" alt="Role"/>
  <img src="https://img.shields.io/badge/Methodology-Agile%20%2F%20Scrum-green?style=for-the-badge" alt="Methodology"/>
  <img src="https://img.shields.io/badge/Documents-240%2B%20Artifacts-orange?style=for-the-badge" alt="Documents"/>
  <img src="https://img.shields.io/badge/UML%20Diagrams-190%2B-purple?style=for-the-badge" alt="Diagrams"/>
</p>

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [My Role & Responsibilities](#-my-role--responsibilities)
- [Key Deliverables](#-key-deliverables)
- [System Architecture & Actors](#-system-architecture--actors)
- [Core Functional Modules](#-core-functional-modules)
- [Repository Structure](#-repository-structure)
- [BA Artifacts in Detail](#-ba-artifacts-in-detail)
- [UI/UX Design Showcase](#-uiux-design-showcase)
- [Tools & Technologies Used](#-tools--technologies-used)
- [Skills Demonstrated](#-skills-demonstrated)

---

## 🌱 Project Overview

**Agricultural Crop Management (ACM)** is a full-featured web-based platform designed to digitize and streamline the entire agricultural crop lifecycle — from farm setup and seasonal planning to harvest tracking, supply chain management, and AI-powered farming assistance.

The system empowers **farmers** to manage their farms efficiently while providing **administrators** with comprehensive monitoring, audit, and governance capabilities. A notable feature is the **QR Traceability** module, enabling end-to-end product traceability from field to buyer.

### 🎯 Problem Statement

Vietnamese farmers often rely on manual record-keeping (paper notebooks, memory), leading to:
- Loss of critical farming data across seasons
- Inability to trace product origin for food safety compliance
- Inefficient resource allocation and cost management
- Lack of data-driven decision-making support

### 💡 Solution

ACM provides a centralized digital platform that covers the full crop lifecycle with integrated modules for farm management, task planning, expense tracking, harvest recording, inventory control, and AI-assisted farming recommendations.

---

## 👤 My Role & Responsibilities

As the **Business Analyst** on this project, I was responsible for:

| Area | Responsibilities |
|------|-----------------|
| **Requirements Elicitation** | Conducted stakeholder interviews, gathered and documented functional/non-functional requirements |
| **Business Requirements Document** | Authored the BRD (v0.5) defining project scope, objectives, and business rules |
| **User Stories & Acceptance Criteria** | Wrote detailed user stories with clear acceptance criteria for development team |
| **UML Modeling** | Created 190+ UML diagrams including Use Case, Activity, Sequence, Class, and Domain diagrams |
| **UI/UX Prototyping** | Designed 33 high-fidelity screens in Figma for both Farmer and Admin actors |
| **Software Requirements Specification** | Produced a comprehensive SRS document covering all functional specifications |
| **Database Design** | Collaborated on database schema design and data dictionary |
| **Sprint Planning** | Participated in Agile/Scrum ceremonies, managed Product Backlog and Sprint planning |
| **QA & Testing** | Created test cases, managed bug tracking, and maintained Q&A documentation |
| **Stakeholder Communication** | Facilitated meetings, produced meeting minutes, and managed customer references |

---

## 📦 Key Deliverables

| # | Deliverable | Description | Format |
|---|------------|-------------|--------|
| 0 | **Project Scope** | Defined project boundaries, in-scope/out-of-scope features | `.docx` |
| 1 | **BRD** | Business Requirements Document v0.5 + User Stories | `.docx` |
| 2 | **UML Diagrams** | 190+ diagrams across 5 diagram types × 22 functional modules | `.png` |
| 3 | **UI/UX Designs** | 33 high-fidelity Figma screens for Farmer (24) and Admin (9) flows | `.png` + Figma |
| 4 | **View Descriptions** | Detailed screen-by-screen element specifications | `.xlsx` |
| 5 | **Database Design** | Database schema, entity relationships, and data dictionary | `.xlsx` |
| 6 | **Presentation** | Project presentation deck for stakeholders | `.pptx` |
| 7 | **Customer References** | Competitor analysis and reference materials | `.docx` |
| 8 | **Meeting Minutes** | Project estimation and meeting records | `.xlsx` |
| 9 | **Q&A** | Requirement clarification Q&A, function list, and QA test cases | `.xlsx` |
| 10 | **SRS** | Software Requirements Specification (comprehensive) | `.docx` / `.pdf` |
| 11 | **ACM Documents** | Product Backlog and Bug List for sprint tracking | `.xlsx` |

---

## 🏗 System Architecture & Actors

The system supports **3 primary actors** with distinct use cases:

<p align="center">
  <img src="2. Diagrams/Use Case/SystemUseCase.png" alt="System Use Case Diagram" width="600"/>
</p>

### Actor Roles

| Actor | Description | Key Capabilities |
|-------|------------|-----------------|
| **🧑‍🌾 Farmer** | Primary user — farm owner/operator | Manage farms, seasons, tasks, expenses, harvests, inventory, incidents; use AI Assistant |
| **🔧 Admin** | System administrator | Manage users & roles, configure system settings, monitor & audit, manage documents, view reports |
| **🛒 Buyer** | Product buyer/consumer | Verify QR traceability, view permitted farm/lot information |

### Domain Model

<p align="center">
  <img src="2. Diagrams/Domain/Domain.png" alt="ACM Domain Diagram" width="800"/>
</p>

### Class Diagram

<p align="center">
  <img src="2. Diagrams/Class/Class.png" alt="ACM Class Diagram" width="800"/>
</p>

---

## ⚙ Core Functional Modules

The system comprises **22 functional modules**, each fully documented with Use Case, Activity, and Sequence diagrams:

### 🧑‍🌾 Farmer Modules

| # | Module | Description |
|---|--------|-------------|
| 0 | **Sign In / Sign Up** | Authentication & user registration |
| 1 | **Global Search** | Cross-module search for plots, seasons, tasks, documents |
| 2 | **Manage Notifications** | Real-time notification management |
| 9 | **Manage Farms & Plots** | CRUD operations for farms and cultivation plots |
| 10 | **Manage Seasons** | Seasonal crop planning and lifecycle management |
| 11 | **Plan & Track Tasks** | Task creation, assignment, scheduling, and status tracking |
| 12 | **Maintain Field Logs** | Daily field activity recording with weather data |
| 13 | **Track Expenses** | Agricultural expense categorization and tracking |
| 14 | **Manage Suppliers & Supplies** | Supplier directory and supply lot management |
| 15 | **Manage Inventory** | Warehouse management, stock-in/stock-out operations |
| 16 | **Harvest & Create Lot** | Harvest batch recording with quality metrics (grade, moisture %) |
| 17 | **Generate/Verify QR Traceability** | End-to-end product traceability via QR codes |
| 18 | **Manage Incidents** | Incident reporting, severity classification, and resolution tracking |
| 19 | **View Documents** | Access admin-published agricultural documents and guidelines |
| 21 | **AI Assistant** | AI-powered farming recommendations, pest identification, yield prediction |

### 🔧 Admin Modules

| # | Module | Description |
|---|--------|-------------|
| 3 | **Adjust Farmer** | Farmer account management (CRUD) |
| 4 | **Adjust Buyer** | Buyer account management (CRUD) |
| 5 | **Adjust Document** | Create and manage agricultural documents for farmers |
| 6 | **View Reports** | Dashboard analytics — user distribution, season status, risky seasons, inventory health |
| 7 | **Monitoring & Audit** | System-wide audit logging and user activity monitoring |
| 8 | **System Settings** | Platform configuration management |

---

## 📁 Repository Structure

```
📦 AgriculturalCropManagementSystem-BusinessAnalyst-Document
│
├── 📄 0. Project Scope.docx                    # Project scope definition
├── 📄 BẢN MÔ TẢ YÊU CẦU SẢN PHẨM.xlsx        # Product requirement description (Vietnamese)
├── 📄 Sprint1.xlsx                              # Sprint 1 planning
│
├── 📂 1. BRD/
│   ├── Agricultural_Crop_Management_BRD_v0.5.docx  # Business Requirements Document
│   └── User Story.docx                             # User Stories with acceptance criteria
│
├── 📂 2. Diagrams/
│   ├── 📂 Use Case/         # 3 Use Case diagrams (Admin, Farmer, System)
│   ├── 📂 Activity/         # 99 Activity diagrams across 22 modules
│   ├── 📂 Sequence/         # 94 Sequence diagrams across 22 modules
│   ├── 📂 Class/            # Class diagram with entity attributes
│   └── 📂 Domain/           # Domain model showing business relationships
│
├── 📂 3. Designs/
│   ├── 📂 1. Actor Farmer/  # 24 high-fidelity UI screens (Farmer flows)
│   ├── 📂 2. Actor Admin/   # 9 high-fidelity UI screens (Admin flows)
│   └── Link Figma.docx      # Link to interactive Figma prototype
│
├── 📂 4. View descriptions/
│   ├── View Description.xlsx  # Detailed view/screen element specifications
│   └── List Description.xlsx  # List view specifications
│
├── 📂 5. Database/
│   └── DB Sheet - ACM.xlsx    # Database schema & data dictionary
│
├── 📂 6. Presentation/
│   └── Presentation.pptx     # Stakeholder presentation deck
│
├── 📂 7. Customer References/
│   └── ACM Reference links.docx  # Competitor analysis & reference links
│
├── 📂 8. Meeting Minutes/
│   └── ACM Estimate.xlsx      # Project estimation & meeting records
│
├── 📂 9. Q&A/
│   ├── ACM QA.xlsx                                      # QA test cases
│   ├── ACM List of Questions.xlsx                       # Requirement clarification Q&A
│   └── AgriculturalCropManagementWebsite_FunctionList.xlsx  # Complete function list
│
├── 📂 10. SRS/
│   ├── ACM_SRS.docx           # Software Requirements Specification (Word)
│   └── ACM_SRS.pdf            # Software Requirements Specification (PDF)
│
└── 📂 11. ACM Documents/
    ├── Product Backlog.xlsx   # Product Backlog with prioritized items
    └── Bug List.xlsx          # Bug tracking & issue management
```

---

## 📑 BA Artifacts in Detail

### 1. Business Requirements Document (BRD)

The BRD v0.5 defines the project's business context, objectives, scope, stakeholder analysis, and high-level requirements. Accompanied by a comprehensive User Story document with detailed acceptance criteria following the format:

> *"As a [actor], I want to [action], so that [benefit]"*

### 2. UML Diagrams (190+ Diagrams)

A comprehensive set of UML diagrams organized by functional module:

| Diagram Type | Count | Purpose |
|-------------|-------|---------|
| **Use Case** | 3 | System-level actor-use case relationships |
| **Activity** | 99 | Step-by-step workflow flows for each operation |
| **Sequence** | 94 | Object interaction and message exchange patterns |
| **Class** | 1 | System entity structure with attributes and relationships |
| **Domain** | 1 | High-level business concept relationships |

Each of the **22 functional modules** has its own set of Activity and Sequence diagrams covering all CRUD operations (Create, Read/Search, Update, Delete) and specialized workflows.

### 3. UI/UX Designs (33 Screens)

High-fidelity Figma prototypes designed for both Farmer and Admin personas:

**Farmer Portal (24 screens):** Sign In/Up → Dashboard → Farms & Plots → Seasons → Tasks → Field Logs → Expenses → Harvest → Suppliers & Supplies → Inventory → Documents → Incidents → AI Assistant

**Admin Portal (9 screens):** Sign In → Admin Dashboard → Users & Roles → Farms & Plots → Crops & Varieties → Reports → AI Chats (Audit) → Documents → Create Document

### 4. Software Requirements Specification (SRS)

A comprehensive SRS document (~12 MB) covering:
- Functional requirements for all 22 modules
- Non-functional requirements (performance, security, usability)
- System constraints and dependencies
- Interface specifications

### 5. Database Design

Database schema with entity-relationship mappings covering 15+ core entities including: Farm, Plot, Season, Task, FieldLog, Expense, Harvest, Lot, Supplier, Inventory, SupplyItem, Incident, Document, QR_Traceability, Notification, AuditLog, SystemSettings, and user entities (Admin, Farmer, Buyer).

### 6. QA & Testing

- **Test Case Documentation:** Comprehensive QA test cases across all modules
- **Function List:** Complete enumeration of system functions with acceptance criteria
- **Bug Tracking:** Centralized bug list with severity, priority, and resolution status

---

## 🎨 UI/UX Design Showcase

### Farmer Portal

<table>
  <tr>
    <td><img src="3. Designs/1. Actor Farmer/a.1 Sign in.png" width="400"/><br/><em>Sign In</em></td>
    <td><img src="3. Designs/1. Actor Farmer/b.1 Dashboard.png" width="400"/><br/><em>Farmer Dashboard</em></td>
  </tr>
  <tr>
    <td><img src="3. Designs/1. Actor Farmer/c.1 Farms & Plots.png" width="400"/><br/><em>Farms & Plots</em></td>
    <td><img src="3. Designs/1. Actor Farmer/d.1 Seasons.png" width="400"/><br/><em>Seasons Management</em></td>
  </tr>
  <tr>
    <td><img src="3. Designs/1. Actor Farmer/e.1 Task Workspace.png" width="400"/><br/><em>Task Workspace</em></td>
    <td><img src="3. Designs/1. Actor Farmer/h.1 Harvest.png" width="400"/><br/><em>Harvest Management</em></td>
  </tr>
  <tr>
    <td><img src="3. Designs/1. Actor Farmer/j.1 Inventory.png" width="400"/><br/><em>Inventory</em></td>
    <td><img src="3. Designs/1. Actor Farmer/m.1 AI Assistant.png" width="400"/><br/><em>AI Assistant</em></td>
  </tr>
</table>

### Admin Portal

<table>
  <tr>
    <td><img src="3. Designs/2. Actor Admin/2. Admin Dashboard.png" width="400"/><br/><em>Admin Dashboard</em></td>
    <td><img src="3. Designs/2. Actor Admin/3. Users & Roles.png" width="400"/><br/><em>Users & Roles</em></td>
  </tr>
  <tr>
    <td><img src="3. Designs/2. Actor Admin/6. Reports.png" width="400"/><br/><em>Reports</em></td>
    <td><img src="3. Designs/2. Actor Admin/8. Documents.png" width="400"/><br/><em>Documents Management</em></td>
  </tr>
</table>

---

## 🛠 Tools & Technologies Used

| Category | Tools |
|----------|-------|
| **Documentation** | Microsoft Word, Microsoft Excel |
| **UI/UX Design** | Figma |
| **UML Modeling** | StarUML / Draw.io |
| **Presentation** | Microsoft PowerPoint |
| **Project Management** | Agile/Scrum methodology |
| **Version Control** | Git, GitHub |
| **Collaboration** | Meeting Minutes, Q&A Documentation |

---

## 💪 Skills Demonstrated

<table>
  <tr>
    <td>

**📊 Analysis & Modeling**
- Business requirements analysis
- Stakeholder interview & elicitation
- Use case modeling (UML 2.0)
- Activity & Sequence diagram creation
- Domain & Class modeling
- Data modeling & database design

</td>
    <td>

**📝 Documentation**
- BRD authoring
- SRS authoring (IEEE standard)
- User Story writing
- View description specification
- Product Backlog management
- Meeting minutes & reporting

</td>
  </tr>
  <tr>
    <td>

**🎨 Design & Prototyping**
- UI/UX wireframing
- High-fidelity prototyping (Figma)
- User flow design
- Information architecture

</td>
    <td>

**🔄 Agile & Process**
- Scrum ceremonies participation
- Sprint planning & estimation
- Bug tracking & QA testing
- Cross-functional team collaboration
- Stakeholder communication

</td>
  </tr>
</table>

---

## 📊 Project Statistics

| Metric | Count |
|--------|-------|
| Total Artifacts | **240+** files |
| UML Diagrams | **197** diagrams |
| UI/UX Screens | **33** high-fidelity designs |
| Functional Modules | **22** modules |
| System Actors | **3** (Admin, Farmer, Buyer) |
| Core Entities | **15+** database entities |

---

<p align="center">
  <strong>📬 Contact</strong><br/>
  <em>For any questions about this project or its artifacts, feel free to reach out.</em>
</p>

<p align="center">
  <a href="https://github.com/TriThongVoSi">
    <img src="https://img.shields.io/badge/GitHub-TriThongVoSi-181717?style=for-the-badge&logo=github" alt="GitHub"/>
  </a>
</p>

---

<p align="center">
  <em>This repository showcases the complete Business Analyst documentation produced for the Agricultural Crop Management System project.</em>
</p>
