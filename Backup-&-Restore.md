# Backup & Restoration Guide

This document outlines the key procedures and conventions for backing up and restoring data and dashboards within our organization.

---

## Rolling Back an Update to a SQL Table

When a recent update to a SQL table needs to be reverted, follow these steps:

1. **Identify the Update**  
   Determine the exact update or transaction that needs to be rolled back (e.g., based on timestamp, transaction ID, or change log).

2. **Verify Backup Availability**  
   Confirm that a backup or snapshot of the table exists prior to the update.

3. **Restore Process**  
   - If point-in-time recovery is enabled, restore the table or database to the required state using your database management tools (e.g., `pg_restore`, `mysqldump`, or cloud provider restore).  
   - Alternatively, use SQL scripts or transaction logs to reverse the changes manually.

4. **Test Restored Data**  
   Verify that the data is consistent and accurate post-rollback.

5. **Communicate Changes**  
   Inform stakeholders of the rollback and any potential impacts.

---

## Tableau Workbook Naming Convention

To maintain clarity and consistency, all Tableau workbook files should be named following this pattern:

```
[DashboardName]_[LIVE|EXTRACT].twbx
```

- **DashboardName**: The specific name of the dashboard (e.g., SalesPerformance, CustomerOverview).  
- **LIVE / EXTRACT**: Indicates the data connection type:  
  - **LIVE**: Workbook connects directly to the live data source.  
  - **EXTRACT**: Workbook uses a Tableau data extract (.hyper or .tde).

**Example:**  
`SalesPerformance_LIVE.twbx`  
`CustomerOverview_EXTRACT.twbx`

---

## Rolling Back an Update to Webflow

If a recent change to the Webflow site needs to be undone, use the following process:

1. **Access Webflow Dashboard**  
   Log in to the Webflow project dashboard.

2. **Navigate to the Backup/Restore Section**  
   - Go to the **Settings** of the project.  
   - Click on the **Backups** tab.

3. **Select the Appropriate Backup**  
   Review the list of available backups (snapshots saved automatically or manually).

4. **Restore Backup**  
   Choose the backup version prior to the update you want to rollback and click **Restore**. Confirm the action.

5. **Verify Site Functionality**  
   Once restored, preview the site and test key functions to ensure the rollback was successful.

6. **Publish the Site**  
   If the restored version looks good, publish the site to make the rollback live.

---

For questions or further assistance with backup and restoration procedures, please contact the Data or Webflow admin team.
