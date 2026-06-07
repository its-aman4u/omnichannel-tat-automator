<div align="center">
  <h1>🚚 Omnichannel TAT Automation Engine</h1>
  <p><strong>Enterprise SLA Tracker: IMAP Fetching, Pandas Manipulation, and SMTP Distribution</strong></p>

  ![Hits](https://hits.seeyoufarm.com/api/count/incr/badge.svg?url=https%3A%2F%2Fgithub.com%2Fits-aman4u%2Fomnichannel-tat-automator&count_bg=%2379C83D&title_bg=%23555555&icon=&icon_color=%23E7E7E7&title=repository+views&edge_flat=false)
  ![License](https://img.shields.io/badge/License-Proprietary-blue)
  ![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
  ![Pandas](https://img.shields.io/badge/Data-Pandas-150458)
  ![Automation](https://img.shields.io/badge/Automation-SMTP%2FIMAP-FF4B4B)

  <br />
</div>

## 📖 Executive Summary
Managing Service Level Agreements (SLAs) and Turnaround Times (TAT) for high-volume omnichannel fulfillment centers is often a manual, error-prone process. 

The **Omnichannel TAT Automation Engine** is a headless Python system designed to completely remove human intervention from this reporting cycle. It autonomously fetches raw order data directly from system-generated emails, cleans and filters massive datasets (90,000+ rows daily) using Pandas, and auto-dispatches beautifully formatted HTML reports to stakeholders.

*(Note: To protect client confidentiality, only the sanitized **HTML Output Previews** are included in this public repository. The source code and raw data assets have been securely vaulted.)*

---

## 🏗️ Architectural Workflow

### 1. Autonomous Ingestion (IMAP)
Instead of relying on human operators to download CSVs, the engine utilizes Python's `imaplib` to monitor a dedicated inbox. It scans incoming emails for specific export links, securely connects to the data provider via session tokens, and downloads the raw `.csv` to a temporary sandbox environment.

### 2. High-Performance Data Manipulation (Pandas)
Once the raw file is downloaded (often containing upwards of 90,000 rows), the engine applies strict vectorized logic:
- **Exclusion Filters:** It instantly identifies and purges all `CANCELLED` and `UNFULFILLABLE` rows to prevent skewed SLA metrics.
- **TAT Calculation:** It compares dispatch timestamps against order timestamps, factoring in weekend logic and holiday exclusions to calculate the precise Turnaround Time (TAT).
- **Categorization:** It flags orders dynamically into `Within TAT` and `Out of TAT` categories based on client-specific SLA thresholds.

### 3. Automated Dispatch (SMTP)
The engine utilizes Jinja2 templates to generate a clean, responsive HTML email preview. It then compiles the final dataset into a multi-tabbed Excel workbook (`Working`, `TAT Summary`, `Diagnostics`) and dispatches it via secure SMTP protocols to the distribution list.

---

## 🔍 Output Previews
Please browse the `/output` folder to see the sanitized, auto-generated HTML templates that the system dispatches daily. These templates provide instantaneous, high-level visibility to management without requiring them to open the attached Excel files.

---

## ⚖️ License & Usage (Strictly Non-Commercial)

This conceptual overview and output schema is provided for **educational and portfolio evaluation purposes only**. 

**Commercial use, distribution, or reproduction of this workflow architecture is strictly prohibited** without explicit, written approval from the author. 

Please see the [LICENSE](LICENSE) file for complete details.

---
<div align="center">
  <i>Automated Reporting Architected by <b>Aman Singh</b> (Data Engineering & Automation)</i>
</div>
