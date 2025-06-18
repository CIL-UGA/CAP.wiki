# 📦 Setup & Installation

This guide outlines how to access and set up the CAP project environment, including data sources, database access, and visualization tools.

---

## 🧾 1. Initial Data Collection

Initial data collection is maintained in Excel spreadsheets. Access the files here:

🔗 [CAP Excel Datasets – OneDrive Link](https://outlookuga-my.sharepoint.com/:f:/r/personal/kathryny_uga_edu/Documents/CAP%20Datasets?csf=1&web=1&e=vYhux3)

---

## 🐬 2. MySQL Database Access

To access the central SQL database, install [MySQL Workbench](https://dev.mysql.com/downloads/workbench/) (version 8 or newer), then use the following credentials:

```
Server: mdt-aws-dev.cthr7xwftrcv.us-east-1.rds.amazonaws.com
Port: 3306
Database: cap_database
User: admin
Password: reality1*
```

### Additional Notes:
- Connect using the **DEV** connection.
- Set `cap_database` as your **default schema** after connecting.

---

## 📊 3. Tableau Access

To work with data visualizations, install:

- [Tableau Desktop](https://www.tableau.com/products/desktop)
- [Tableau Public](https://public.tableau.com/)

### Connect Tableau Desktop to MySQL using:

```
Server: mdt-aws-dev.cthr7xwftrcv.us-east-1.rds.amazonaws.com
Port: 3306
Database: cap_database
User: admin
Password: reality1*
```

### Tableau Public Credentials:

```
Username: Scott.Guenther@uga.edu
Password: CAPDashboard25!
```

---

## 🌐 4. Webflow Access

To publish dashboards to the website, log into [Webflow](https://webflow.com/):

```
Username: kathryny@uga.edu
Password: NSFxCAP2025!
```

---

> ⚠️ **Important:** These credentials are intended for internal team use only. If this documentation is ever made public, you must remove or secure these credentials using environment variables or a password manager.
