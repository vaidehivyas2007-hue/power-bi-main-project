<div align="center">

# 🎓 STUDENT PERFORMANCE ANALYTICS DASHBOARD 🎓

## 📊 Academic • Attendance • Behavior Insights

### ⚡ A Power BI Project by **Vaidehi Vyas** ⚡

═══════════════════════════════════════

[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Measures-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://learn.microsoft.com/en-us/dax/)
[![Data Model](https://img.shields.io/badge/Data%20Model-4%20Tables-4CAF50?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://powerbi.microsoft.com/)
[![Theme](https://img.shields.io/badge/Theme-SoftDark-2B2B3C?style=for-the-badge&logo=darkreader&logoColor=white)](https://powerbi.microsoft.com/)
[![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)](#)

<br/>

> ### *"Data tells a story — a good dashboard makes everyone able to read it."*

</div>

---

## 🧭 Quick Navigation

<div align="center">

| | | | |
|:--:|:--:|:--:|:--:|
| [📌 Overview](#-overview) | [🎯 Problem](#-problem-statement) | [✨ Features](#-key-features) | [🏗️ Structure](#️-project-structure) |
| [🗄️ Data Model](#️-data-model) | [🔄 Workflow](#-project-workflow) | [📊 Pages](#-report-pages) | [🧮 DAX](#-dax-measures) |
| [🎛️ Interactivity](#️-interactivity--navigation) | [🛠️ Tech Stack](#️-tech-stack) | [📈 Insights](#-results--insights) | [🏆 Advantages](#-advantages) |
| [🚀 Run It](#-how-to-open-the-project) | [📄 License](#-license) | [👤 Author](#-author) | [🙏 Thanks](#-acknowledgements) |

</div>

---

## 📌 Overview

The **Student Performance Analytics Dashboard** is an interactive **Power BI** report that brings **scores, attendance and behavior records** together in one clean, easy-to-read view. Teachers and administrators can see how a class is performing, spot students who need support, and open any individual student's profile with a single click.

<div align="center">

### 🎯 Project at a Glance

| 🗄️ **4** | 📄 **3** | 🔖 **2** | 🎚️ **4** | 🌙 **1** |
|:---:|:---:|:---:|:---:|:---:|
| Data Tables | Report Pages | Bookmark Views | Slicers | Custom Theme |

</div>

**This project is designed to:**

- 🔗 Combine four related tables into one connected **data model**
- 📚 Track **academic performance** across subjects, classes and terms
- 🗓️ Monitor **attendance** and **behavior patterns** next to marks
- 👤 Provide a **drillthrough student profile** for personal insight
- 🎨 Present everything in a modern, presentation-ready **SoftDark** layout

---

## 🎯 Problem Statement

> **🎯 Objective:** Build an interactive business-intelligence dashboard that analyses student academic performance, attendance and behavior, and helps decision makers act on the findings.

Schools often keep marks, attendance and discipline records in separate places, which makes it hard to see the full picture of a student or a class. This project solves that by modelling all the data together and visualising it in one report.

| 📂 Table | 🏷️ Type | 🔍 Description |
|:--------|:-------:|:--------------|
| 🧑‍🎓 **Students** | Dimension | Student details such as name, class and section |
| 📝 **Scores** | Fact | Subject-wise scores recorded for each term |
| 🗓️ **Attendance** | Fact | Attendance records used to calculate attendance % |
| 🚦 **Behavior** | Fact | Behavior type, date and notes for each student |

---

## ✨ Key Features

| | Feature | Description |
|:-:|:--------|:------------|
| 📊 | **KPI Cards** | Total Students, Avg Score, Avg % Score and Attendance % at a glance |
| 🍩 | **Behavior Distribution** | Donut chart showing the share of each behavior type |
| 📶 | **Subject & Class Analysis** | Clustered column chart of average score by subject and class |
| 📈 | **Term-wise Trend** | Line chart showing performance across terms |
| 🏷️ | **Performance Category** | Students grouped into categories using a calculated measure |
| 🎚️ | **Smart Slicers** | Filter the page by Subject, Term, Class and Section |
| 🔍 | **Drillthrough Profile** | Open a student's personal page straight from the table |
| 💬 | **Report Tooltip** | Hover over a visual to see a mini card with trend and attendance |
| 🔖 | **Bookmark Views** | One-click switch between *Academic View* and *Behavioral View* |
| 🌙 | **Custom Theme** | Soft dark theme for a professional, easy-on-the-eyes look |

---

## 🏗️ Project Structure

```
📦 student-performance-powerbi/
│
├── 📄 power_bi_final_project.pbix   ← Power BI report (entry point)
│
└── 📄 README.md                     ← Project documentation
```

---

## 🗄️ Data Model

The model uses a **star-style design** where the `Students` table connects to the three fact tables.

```
                    ┌───────────────────┐
                    │  🧑‍🎓 STUDENTS      │   ← Dimension
                    │  Name · Class      │
                    │  Section           │
                    └─────────┬─────────┘
            ┌─────────────────┼─────────────────┐
            ▼                 ▼                 ▼
   ┌─────────────────┐ ┌───────────────┐ ┌─────────────────┐
   │  📝 SCORES      │ │ 🗓️ ATTENDANCE │ │  🚦 BEHAVIOR    │
   │  Subject · Term │ │ Present /     │ │  BehaviorType   │
   │  Score          │ │ Absent        │ │  Date · Notes   │
   └─────────────────┘ └───────────────┘ └─────────────────┘
```

---

## 🔄 Project Workflow

```
        📥 Raw Student Data
                │
                ▼
   🔧 Load & Clean in Power Query
                │
                ▼
        🗄️ Build Data Model
                │
                ▼
        🧮 Write DAX Measures
                │
     ┌──────────┼───────────┐
     ▼          ▼           ▼
 🏫 Academic  👤 Student   💬 Tooltip
    Page       Profile       Page
              (Drillthrough)
     └──────────┼───────────┘
                ▼
   🔖 Bookmarks · Buttons · Theme
                │
                ▼
   ✅ Final Interactive Dashboard
```

---

## 📊 Report Pages

### 🏫 Page 1 — Academic *(Main Dashboard)*

> 🌟 The landing page with a complete overview of academic performance.

| 🧩 Section | 📈 Visual | 💡 Insight Provided |
|:----------|:---------|:-------------------|
| 🔢 KPI Cards | Card | Total Students · Avg Score · Avg % Score · Attendance % |
| 🎚️ Filters | Slicers | Subject · Term · Class · Section |
| 📶 Score Analysis | Clustered Column Chart | Avg Score by Subject and Class |
| 📈 Trend | Line Chart | Performance Trend by Term |
| 🍩 Behavior | Donut Chart | Behavior Types Distribution |
| 📋 Student List | Table | Name · Class · Section · Avg % Score · Performance Category |
| 📝 Summary | Text Box | Key takeaways in plain language |
| 🔘 Navigation | Buttons | Switch between Academic and Behavioral views |

### 👤 Page 2 — Student Profile *(Drillthrough)*

> 🪪 A hidden page that opens from a student's name — a personal report card.

| 🧩 Section | 📈 Visual | 💡 Insight Provided |
|:----------|:---------|:-------------------|
| 🪪 Identity | Cards | Name · Class · Section |
| 🏅 Result | Cards | Avg % Score · Performance Category · Attendance % |
| 📊 Subjects | Clustered Bar Chart | Score by Subject |
| 📈 Progress | Line Chart | Score Trend by Term |
| 🍩 Behavior | Donut Chart | Behavior Types Distribution |
| 🗒️ Records | Table | Behavior Type · Date · Notes |
| ⬅️ Back | Button | Return to the main dashboard |

### 💬 Page 3 — Tooltip *(Report Page Tooltip)*

> ⚡ A compact hidden page (400 × 300) that appears on hover.

| 📈 Visual | 🎯 Purpose |
|:---------|:----------|
| Card — Avg % Score | Quick score reference |
| Card — Attendance % | Quick attendance reference |
| Line Chart — Avg % Score by Term | Mini performance trend |

---

## 🧮 DAX Measures

| 🔢 Measure | 📖 Purpose |
|:----------|:----------|
| `Total Students Full` | Total students in the current filter context |
| `Avg Score` | Average of the raw scores |
| `Avg % Score` | Average score expressed as a percentage |
| `Attendance %` | Share of attendance records marked present |
| `Behavior Count per Type` | Number of behavior records for each behavior type |
| `Total Behavior Records` | Total behavior records for the selected student |
| `Performance Category` | Groups students into performance bands by % score |

---

## 🎛️ Interactivity & Navigation

| ⚙️ Capability | 🖱️ How It Works |
|:-------------|:----------------|
| 🎚️ **Slicers** | Subject, Term, Class and Section filter every visual on the page |
| 🔍 **Drillthrough** | Right-click a student → *Drillthrough* → *Student Profile* |
| 💬 **Tooltip Page** | Hover on a visual to see a mini dashboard |
| 🔖 **Bookmarks** | `Academic View` and `Behavioral View` toggled with action buttons |
| ⬅️ **Back Button** | Returns from Student Profile to the Academic page |
| 🌙 **Theme** | Custom **SoftDark** theme on the Fluent 2 base theme |

---

## 🛠️ Tech Stack

<div align="center">

![Power BI](https://img.shields.io/badge/Power%20BI%20Desktop-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=flat-square&logo=microsoftexcel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Data Modelling](https://img.shields.io/badge/Data%20Modelling-6A1B9A?style=flat-square)
![Drillthrough](https://img.shields.io/badge/Drillthrough-E64A19?style=flat-square)
![Bookmarks](https://img.shields.io/badge/Bookmarks-00897B?style=flat-square)
![Tooltips](https://img.shields.io/badge/Tooltips-C2185B?style=flat-square)

</div>

| 🧰 Tool | 🎯 Purpose |
|:-------|:----------|
| 📊 **Power BI Desktop** | Report design and publishing |
| 🔧 **Power Query** | Data loading and cleaning |
| 🧮 **DAX** | Calculated measures and categories |
| 🗄️ **Data Modelling** | Relationships between Students, Scores, Attendance and Behavior |
| 🎨 **SoftDark Theme** | Consistent dark visual identity |
| 🔖 **Bookmarks & Buttons** | Navigation and view switching |
| 🔍 **Drillthrough & Tooltips** | Detailed, context-aware exploration |

---

## 📈 Results & Insights

<div align="center">

| 📊 **~50%** | 📅 **Term 3** | 🍩 **~20% each** | ⚠️ **20.5%** | ✅ **19.6%** |
|:---:|:---:|:---:|:---:|:---:|
| Average score | Best term | Behavior split | Disruptive (highest) | Absent without notice (lowest) |

</div>

- 📊 **Overall Performance** — The average score is around **50%**, leaving clear room for improvement.
- 📅 **Best Term** — **Term 3** records the highest performance.
- 🍩 **Balanced Behavior Mix** — Behavior types are almost evenly split, at roughly **20% each**.
- ⚠️ **Top Behavior Concern** — **Disruptive** behavior is the highest at **20.5%**.
- ✅ **Lowest Category** — **Absent without notice** is the lowest at **19.6%**.
- 👤 **Individual Focus** — Any student's full story is one click away on the profile page.

---

## 🏆 Advantages

| 🌟 Advantage | 📝 Detail |
|:------------|:---------|
| 🎓 **Educator Friendly** | Non-technical users can explore data without writing a query |
| 🔄 **Fully Interactive** | Every slicer, chart and table responds to the others instantly |
| 🧩 **Single Source of Truth** | Scores, attendance and behavior live in one connected model |
| 🎯 **Early Intervention** | Quickly identifies low-performing or at-risk students |
| 🎨 **Professional Design** | Clean SoftDark theme with a consistent layout |
| 🔍 **Deep Dive Ready** | Drillthrough and tooltips add detail without clutter |
| 🧪 **Extensible** | New terms, subjects or measures can be added easily |
| 📱 **Mobile Layout** | Mobile view configured for key visuals on the Academic page |

---

## 🚀 How to Open the Project

<details open>
<summary><b>👉 Click to view the steps</b></summary>

<br/>

1. 📥 Download or clone this repository.
2. 💻 Install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free).
3. 📂 Double-click **`power_bi_final_project.pbix`** to open the report.
4. 🎚️ Use the **slicers** to filter and the **buttons** to switch between *Academic View* and *Behavioral View*.
5. 🔍 **Right-click a student** in the table → *Drillthrough* → *Student Profile*.

</details>

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

```
MIT License — Free to use, modify, and distribute with attribution.
```

---

## 👤 Author

<div align="center">

### ✨ Vaidehi Vyas ✨

> *"Every dashboard starts with a question — and ends with an answer someone can act on."*

**🎓 Role:** Aspiring Data Analyst | Power BI Enthusiast \
**📍 Location:** India \
**🛠️ Skills:** Power BI · DAX · Data Modelling · Data Visualization · Dashboard Design

</div>

---

## 🙏 Acknowledgements

- 📚 [Microsoft Power BI Docs](https://learn.microsoft.com/power-bi/) — Official Power BI documentation
- 🧮 [DAX Guide](https://dax.guide/) — Complete DAX function reference
- 🎨 [Microsoft Learn — Power BI Training](https://learn.microsoft.com/training/powerplatform/power-bi) — Guided learning paths
- 📖 [SQLBI](https://www.sqlbi.com/) — Data modelling and DAX best practices
- 💬 [Power BI Community](https://community.fabric.microsoft.com/) — Problem-solving support
- 📖 [Kaggle Learn](https://www.kaggle.com/learn) — Data analysis courses

---

<div align="center">

*Made with ❤️ and ☕ by **Vaidehi Vyas** — Last updated: 03 December, 2026*


</div>
