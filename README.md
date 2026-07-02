# Google Analytics 4 & Python Integration

A Python project that demonstrates how to integrate with the Google Analytics 4 (GA4) Data API, retrieve website analytics, process the results, and visualize key performance metrics.

This project is designed for developers, data analysts, and digital marketers who want to automate Google Analytics reporting using Python.

---

# 📖 Project Overview

Google Analytics 4 provides valuable insights into website traffic and user behavior.

This project demonstrates how to connect to the GA4 Data API, authenticate using a Service Account, retrieve analytics reports, and transform the returned data into meaningful visualizations.

The generated reports help marketers and analysts monitor website performance without manually navigating the GA4 interface.

---

# ✨ Features

- Authenticate with Google Analytics 4
- Connect to the GA4 Data API
- Retrieve website analytics
- Convert API responses into Pandas DataFrames
- Analyze website traffic
- Visualize key metrics
- Automate analytics reporting

---

# 📊 Metrics Retrieved

The project demonstrates how to retrieve and analyze:

- Sessions
- Active Users
- New Users
- Screen/Page Views
- Top Pages
- Top Countries
- Device Categories
- User Engagement Metrics

---

# 📈 Visualizations

The notebook generates charts such as:

- Website Traffic
- Top Pages
- Top Countries
- Device Distribution
- User Metrics
- Engagement Metrics

---

# 🛠️ Technologies

- Python
- Google Analytics Data API
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

# 📂 Project Structure

```
Google-Analytics-4-Python-Integration/

│
├── notebook.ipynb
├── screenshots/
│   ├── Top_Pages.png
│   ├── Top_Countries.png
│   ├── Devices.png
│   ├── Traffic.png
│   └── Users.png
│
├── requirements.txt
└── README.md
```

---

# 📸 Screenshots

## Website Traffic

![Traffic](screenshots/Traffic.png)

---

## Top Pages

![Top Pages](screenshots/Top_Pages.png)

---

## Top Countries

![Countries](screenshots/Top_Countries.png)

---

## Devices

![Devices](screenshots/Devices.png)

---

## Users

![Users](screenshots/Users.png)

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/karimhenish/Google-Analytics-4-Python-Integration.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

# ⚙️ Configuration

Create a Google Cloud Service Account.

Download the JSON credentials file.

Enable the Google Analytics Data API.

Grant the Service Account access to your GA4 property.

Update:

```python
PROPERTY_ID = "YOUR_PROPERTY_ID"
KEY_FILE = "service_account.json"
```

---

# 🔒 Security

For security reasons, **do not upload**:

- Service Account JSON credentials
- Property IDs that belong to production websites
- API secrets

Use your own credentials when running the notebook.

---

# 💼 Business Use Cases

- Marketing Analytics
- Website Performance Monitoring
- Automated Reporting
- SEO Analysis
- Dashboard Automation
- Data Engineering Pipelines

---

# 🔮 Future Improvements

- Export reports to Excel
- Generate PDF reports
- Interactive dashboard using Streamlit
- Email automation
- Scheduled reporting
- Multi-property support

---

# 👨‍💻 My Contribution

This project was fully developed by me.

Responsibilities included:

- Google Analytics API integration
- Authentication workflow
- Data extraction
- Data transformation
- Visualization
- Automated reporting

---

# 👤 Author

**Karim Maher**

Data Science • Digital Marketing • Flutter