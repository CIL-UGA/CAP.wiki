# FAQ & Troubleshooting

This page contains frequently asked questions and solutions to common issues related to our SQL workflows, Tableau dashboards, and Webflow projects.

---

## ❓ Frequently Asked Questions

### **Q: How do I request access to the database or Tableau Server?**  
**A:** Submit a request to the Data or IT team via Slack or email. Include your GitHub username, the environment (dev/prod), and the level of access needed.

---

### **Q: What’s the difference between LIVE and EXTRACT in Tableau workbooks?**  
**A:**  
- **LIVE**: Connects directly to the data source and reflects real-time changes.  
- **EXTRACT**: Uses a static snapshot of the data (faster, more stable).  
Check the file name for either `_LIVE` or `_EXTRACT`.

---

### **Q: Can I reverse a Webflow change if I made a mistake?**  
**A:** Yes. Webflow automatically saves backup versions. Go to your project settings → **Backups** and restore a version from before the mistake.

---

## 🛠 Troubleshooting Common Issues


---

### **Issue: Tableau dashboard is not loading or looks blank**  
**Possible Causes:**  
- Broken data source connection  
- Filters returning no data  
- Recent workbook changes not published

**Steps to Fix:**  
1. Reopen the workbook in Tableau Desktop.  
2. Validate data sources and filters.  
3. Republish the dashboard to Tableau Server.  
4. Clear browser cache and retry.

---

## 💬 Still Have Questions?

If your issue isn’t listed here, please:
- Check the relevant project documentation folder
- Ask a team member for help
