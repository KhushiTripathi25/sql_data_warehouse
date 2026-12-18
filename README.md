# ⚡ SQL DATA WAREHOUSE PROJECT

### 🚀 Turning Raw Data Into Business Intelligence!

<p align="center">
  <img src="https://img.shields.io/badge/SQL-Data%20Engineering-blue?style=for-the-badge&logo=microsoftsqlserver&logoColor=white" />
  <img src="https://img.shields.io/badge/Architecture-Medallion-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-In%20Progress-yellow?style=for-the-badge" />
</p>

---

## 🎯 What's Cooking?

Raw data is messy. Business decisions shouldn't be.

This project is all about building a **SQL-based Data Warehouse** that brings together data from CRM and ERP systems, transforms it into structured information, and prepares it for meaningful business analysis.

The mission? Turn scattered datasets into organized, analytics-ready data!

## 🧠 The Big Picture

**One pipeline. Three layers. Endless possibilities.**

```mermaid
flowchart TD
    A["📂 CRM Data"] --> B["🥉 BRONZE"]
    C["📂 ERP Data"] --> B
    B --> D["🥈 SILVER"]
    D --> E["🥇 GOLD"]
    E --> F["📊 Business Analytics"]
```

### 🥉 BRONZE — Raw & Unfiltered
Where the journey begins! Source data is collected and stored in its original form.

### 🥈 SILVER — Clean & Refined
Time to get things in shape! Data cleaning, standardization, and transformation happen here.

### 🥇 GOLD — Ready to Shine
The final layer! Structured and business-ready data designed for analytical consumption.

---

## 📦 Data Behind the Scenes

Two source systems power this project:

<details>
<summary>🔵 CRM — Customer Relationship Management</summary>

| Dataset | What's Inside |
|---|---|
| `cust_info.csv` | Customer information |
| `prd_info.csv` | Product information |
| `sales_details.csv` | Sales transaction details |

</details>

<details>
<summary>🟣 ERP — Enterprise Resource Planning</summary>

| Dataset | What's Inside |
|---|---|
| `CUST_AZ12.csv` | Customer-related information |
| `LOC_A101.csv` | Location-related information |
| `PX_CAT_G1V2.csv` | Product category information |

</details>

---

## 🛠️ My Tech Stack

<p align="left">
  <img src="https://skillicons.dev/icons?i=mysql,git,github,vscode" />
</p>

- **SQL:** Data querying and transformation
- **SQL Server:** Data warehouse development
- **CSV:** Source data management
- **Git & GitHub:** Version control

---

## 🗂️ Project Map

```text
📦 sql_data_warehouse
 ┣ 📂 datasets
 ┃ ┣ 📂 crm
 ┃ ┗ 📂 erp
 ┃
 ┣ 📂 doc
 ┃ ┣ 📜 data_catalog.md
 ┃ ┗ 📜 placeholder
 ┃
 ┣ 📂 scripts
 ┃ ┣ 📂 bronze
 ┃ ┣ 📂 silver
 ┃ ┗ 📂 gold
 ┃
 ┣ 📂 tests
 ┗ 📜 README.md
```

---

## ⚙️ How to Get Started

**Step 1 — Clone the repository**

```bash
git clone https://github.com/KhushiTripathi25/sql_data_warehouse.git
```

**Step 2 — Enter the project**

```bash
cd sql_data_warehouse
```

**Step 3 — Explore the layers**

Check out the `scripts/` directory and explore the Bronze, Silver, and Gold SQL scripts.

**Step 4 — Set up your SQL Server environment**

Use Microsoft SQL Server and SQL Server Management Studio (SSMS) to work with the database scripts.

---

## 💡 What I'm Exploring

- Building SQL-based data pipelines
- Understanding Data Warehouse Architecture
- Working with multiple source systems
- Data cleaning and transformation
- ETL concepts and implementation
- Medallion Architecture
- Data quality and validation

---

## 👩‍💻 The Developer Behind the Data

### Khushi Tripathi

**Computer Science Graduate | Aspiring Data Analyst | Data Enthusiast**

I enjoy exploring data, solving problems, and turning complex information into meaningful insights.

<p align="left">
  <a href="https://github.com/KhushiTripathi25">
    <img src="https://img.shields.io/badge/GitHub-Follow%20Me-black?style=for-the-badge&logo=github" />
  </a>
</p>

---

### ⭐ If you made it this far...

You clearly love data as much as I do!

Feel free to explore, fork, and share your thoughts.

**Keep querying. Keep learning. Keep building.** ⚡
