# 🧪 Testing Instructions

Before publishing any updates to the CAP system, follow these steps to ensure data quality, dashboard integrity, and website performance.

---

## 🗃️ 1. SQL Data Quality Checks

Maintaining clean and consistent data in the SQL database is critical to ensure accurate visualizations and reporting.

### ✅ Test Checklist:
- **Check for NULL values**:
  - Ensure that NULLs are valid and intentional.
  - Replace unintended NULLs with `"N/A"` or appropriate default values.

- **Scan for outliers**:
  - Look through numeric and categorical fields for values that deviate significantly from the norm.
  - Bring any suspicious values to the attention of the team for review.

- **Ensure referential integrity**:
  - Check foreign key fields (e.g., project ID, product type) for missing or mismatched entries.

---

## 📊 2. Tableau Dashboard QA

Tableau often reveals issues during development that aren't obvious in raw SQL.

### ✅ Test Checklist:
- **Check for duplicates**:
  - Look for dimension or measure values that repeat due to minor variations (e.g., capitalization, extra spaces, misspellings).
  - Clean the underlying SQL data or use calculated fields to consolidate values.

- **Validate dashboard accuracy**:
  - Review all charts to ensure they reflect accurate totals, averages, and filters.
  - Confirm correct field types are used (e.g., dimensions vs. measures).

- **Test interactivity**:
  - Make sure filters, dropdowns, and actions work as expected.
  - If publishing an extract, confirm the data snapshot matches the live version.

- **Post-publish comparison**:
  - Once the dashboard is published to Tableau Public, verify:
    - The layout and formatting match the Desktop version.
    - All interactive features function properly.
    - No data is missing due to extract issues.

---

## 🌐 3. Webflow Site Testing

Before updating the live site, preview dashboard links and behavior.

### ✅ Test Checklist:
- **Initial publishing**:
  - Webflow only generates live links **after publishing**.
  - First, publish to the **staging URL** (e.g., `https://kathryns-superb-site-d90299.webflow.io`) to test.

- **Preview dashboards**:
  - Navigate to the updated dropdown or embedded dashboard section.
  - Confirm the correct dashboard loads and displays properly.
  - Check sizing, scrolling, responsiveness, and interactivity.

- **Final publish**:
  - If everything works on staging, push the site to the **custom domain** (e.g., `circularityinformatics.org`).

---

> 🛠️ **Tip:** It’s helpful to test on multiple browsers and screen sizes to catch UI-related issues in both Tableau and Webflow.
