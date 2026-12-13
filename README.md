```markdown
# ✈️ Automated Flight Price Scraper & Alert System

A Python-based web scraping and price-monitoring tool that tracks round-trip flight deals on Kayak, structures the scraped data into Pandas DataFrames, visualizes flexible-date price trends, and sends automated email alerts when fares drop below a target threshold.

---

## 🚀 Key Features

- **Automated Browser Navigation:** Uses Selenium WebDriver with explicit waits (`WebDriverWait`) to handle dynamic JavaScript rendering, dismiss cookie pop-ups, and paginate through additional flight results.
- **Structured Data Extraction:** Parses HTML flight cards with BeautifulSoup and Regex to extract prices, airlines, departure/arrival schedules, layover counts, and estimated flight durations for both outbound and inbound legs.
- **Automated Price Alerts:** Continuously monitors routes on a scheduled loop (every 5 hours) and triggers an automated SMTP email notification with a direct booking link whenever the lowest fare drops below a user-defined target price.
- **Flexible-Date Trend Visualization:** Scrapes flexible-date pricing tables, formats the results into JSON, and plots price trends over time using Matplotlib while gracefully filtering out unavailable dates.

---

## 🛠️ Tech Stack

- **Language:** Python 3
- **Web Automation & Scraping:** Selenium, BeautifulSoup4, Regular Expressions (`re`)
- **Data Processing & Visualization:** Pandas, Matplotlib
- **Notifications:** Python `smtplib` & `email.mime` (Gmail SMTP with TLS encryption)

---

## 📁 Project Structure

```text
flight-scrapper/
├── my_final_project.py   # Main production script: scheduled scraper + SMTP price-alert system
├── Scraper.py            # Extended scraper with flexible-date table parsing & Matplotlib graphing
├── web_navigation.py     # Modular Selenium helper functions (pop-ups, pagination, error handling)
├── graph_test.py         # Standalone Matplotlib visualization prototype for price-over-time data
├── requirements.txt      # Project dependencies
└── beautiful soup/       # Initial BeautifulSoup web-scraping exercises and prototypes

```

---

## ⚙️ Setup & Installation

### 1. Prerequisites

* Python 3.8+
* Google Chrome & matching [ChromeDriver](https://chromedriver.chromium.org/) installed on your system.

### 2. Clone the Repository & Install Dependencies

```bash
git clone [https://github.com/AdiRodriguez/flight-scrapper.git](https://github.com/AdiRodriguez/flight-scrapper.git)
cd flight-scrapper
pip install -r requirements.txt

```

### 3. Configure Environment Variables (For Email Alerts)

To enable email notifications without exposing credentials in code, set the following environment variables (if using Gmail, generate a [Google App Password](https://myaccount.google.com/apppasswords)):

```bash
export SENDER_EMAIL="your_email@example.com"
export RECEIVER_EMAIL="recipient_email@example.com"
export SMTP_USERNAME="your_email@example.com"
export SMTP_PASSWORD="your_app_password_here"

```

### 4. Configure Search Parameters & Run

Update the route, dates, and target price in `my_final_project.py` (or `Scraper.py` for graphing):

```python
from_location = "LON"      # 3-letter IATA airport code
to_location = "TYO"        # 3-letter IATA airport code
date_start = "2023-10-28"  # YYYY-MM-DD
date_end = "2023-11-25"    # YYYY-MM-DD
target_price = 500

```

Run the automated price monitor:

```bash
python my_final_project.py

```

Or run the flexible-date scraper & price trend visualizer:

```bash
python Scraper.py

```

---

## 📌 Technical Notes

* **Dynamic Selectors:** Because travel aggregators like Kayak frequently rotate obfuscated CSS class names (e.g., `nrc6-inner`, `f8F1-price-text`), selectors in the scraping functions may need to be updated if the site's DOM changes.
* **Headless Mode:** Chrome runs with a visible window by default for debugging; uncomment `--headless`, `--no-sandbox`, and `--disable-gpu` in `chrome_options` for background or server deployment.

```

That's ready to paste straight into a `README.md` file at the root of your repo. If you have a screenshot of the Matplotlib graph or the Pandas output table, dropping one into the README makes it even stronger for recruiters.

```
