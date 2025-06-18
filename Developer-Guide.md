# 🧑‍💻 Developer Guide

This guide outlines the structure of the CAP database and describes how to move data, build dashboards, and update the live website.

---

## 🗂️ 1. Database Schema

The CAP database contains several connected tables with clearly defined relationships and fields. You can view the full schema diagram here:

🔗 [View Database Schema in Figma](https://www.figma.com/board/2k1iPm1Ht1oEmNEpugTsyK/CAP-DB-Schema?node-id=0-1&p=f)

---

## 📥 2. Importing Excel Data into SQL

To move project data from Excel into the SQL database:

1. Open the Excel sheets provided in the CAP dataset.
2. Format the data to match the schema shown in the [Figma DB Schema](https://www.figma.com/board/2k1iPm1Ht1oEmNEpugTsyK/CAP-DB-Schema?node-id=0-1&p=f).
   - Ensure column names, data types, and relationships are consistent.
3. Save the cleaned Excel files as `.csv`.
4. Use **MySQL Workbench's Table Data Import Wizard** to import the `.csv` files into the appropriate tables in the `cap_database` schema.

---

## 📊 3. Creating and Publishing Tableau Dashboards

To publish new or updated dashboards to the website:

### Step 1: Connect Tableau to the Live Database

Use Tableau Desktop and connect to MySQL using these credentials:

```
Server: mdt-aws-dev.cthr7xwftrcv.us-east-1.rds.amazonaws.com
Port: 3306
Database: cap_database
User: admin
Password: reality1*
```

### Step 2: Create Dashboards

- Build visualizations using the **live SQL connection**.
- When the dashboard is finalized:
  1. Extract the data from the live connection (`Data` → `Extract Data...`).
  2. Save a new version of the workbook (indicate that it’s an extract in the file name).

### Step 3: Publish to Tableau Public

Use the following credentials:

```
Username: Scott.Guenther@uga.edu
Password: CAPDashboard25!
```

- Open the extracted workbook in **Tableau Public**.
- Publish it to the organization's Tableau Public profile.

---

## 🌐 4. Embedding Tableau Dashboards in Webflow

After publishing to Tableau Public:

### Step 1: Generate Webflow-Compatible Embed URL

- Copy the **embed code** from Tableau Public.
- Paste it into **ChatGPT** or AI assistant to extract the URL (e.g., from the `src` attribute of the iframe).
- This URL will be used for Webflow’s custom dropdown links.

### Step 2: Update Webflow Settings

Log in with:

```
Username: kathryny@uga.edu
Password: NSFxCAP2025!
```

- Locate the relevant page and dropdown link in Webflow.
- Update the **custom attribute** with the new Tableau dashboard URL.
- Publish the site to push the new dashboard live.

### Step 3: Update JavaScript (If Needed)

Webflow uses custom page-level JavaScript to load Tableau dashboards dynamically. If any IDs or dashboard structure changes, update the script accordingly.

---

> ✅ **Reminder**: Always double-check that the database structure and live dashboard match to ensure filters, links, and dropdowns work correctly in production.

