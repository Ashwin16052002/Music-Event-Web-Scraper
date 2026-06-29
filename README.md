# 🎵 Music Event Web Scraper

A Python application that continuously monitors a music events website for newly announced tours. When a new event is detected, the application stores it in a SQLite database and automatically sends an email notification.

This project demonstrates web scraping, HTML parsing, data extraction, database operations, and email automation using Python.

---

## 📌 Features

- 🌐 Scrapes live music event data from a website
- 🔍 Extracts event details using SelectorLib
- 💾 Stores events in a SQLite database
- 🚫 Prevents duplicate event notifications
- 📧 Sends email alerts for newly detected events
- 🔄 Continuously monitors the website at regular intervals

---

## 📂 Project Structure

```
Music-Event-Web-Scraper/
│
├── main.py                # Main application
├── extract.yaml           # Data extraction rules
├── data.db                # SQLite database
├── requirements.txt       # Python dependencies
├── README.md              # Project documentation
└── .gitignore             # Git ignored files
```

---

## 🛠️ Technologies Used

- Python 3
- Requests
- SelectorLib
- SQLite3
- SMTP
- SSL

---

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/Music-Event-Web-Scraper.git
```

### 2. Navigate to the Project Folder

```bash
cd Music-Event-Web-Scraper
```

### 3. Create a Virtual Environment (Optional)

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 📦 Required Python Packages

Install all dependencies using:

```bash
pip install requests selectorlib
```

or generate the requirements file using:

```bash
python -m pip freeze > requirements.txt
```

Example `requirements.txt`

```text
requests
selectorlib
```

---

## 🗄️ Database Setup

Create a SQLite database named **data.db**.

Create the following table:

```sql
CREATE TABLE events (
    band TEXT,
    city TEXT,
    date TEXT
);
```

---

## 📧 Email Configuration

Open **main.py** and update the following values:

```python
username = "your_email@gmail.com"
password = "your_app_password"

receiver = "receiver@gmail.com"
```

### Gmail Users

1. Enable Two-Factor Authentication.
2. Generate an App Password.
3. Replace `your_app_password` with the generated password.

> **Note:** Never use your actual Gmail password.

---

## ▶️ Running the Application

Run the following command:

```bash
python main.py
```

The application will:

1. Request the webpage.
2. Extract the latest music event.
3. Check whether the event already exists.
4. Save new events to the database.
5. Send an email notification.
6. Repeat every 2 seconds.

---

## 🔄 Application Workflow

```
Website
   │
   ▼
Requests Library
   │
   ▼
HTML Source
   │
   ▼
SelectorLib
   │
   ▼
Extract Event
   │
   ▼
SQLite Database
   │
 ┌─┴───────────────┐
 │                 │
Exists?         New Event
 │                 │
 ▼                 ▼
Ignore       Store in Database
                    │
                    ▼
            Send Email Notification
```

---

## 📚 Libraries Used

| Library | Description |
|---------|-------------|
| requests | Downloads webpage content |
| selectorlib | Extracts event information |
| sqlite3 | Stores events locally |
| smtplib | Sends email notifications |
| ssl | Provides secure email connection |
| time | Runs the scraper continuously |

---

## 🚀 Future Improvements

- Support multiple event websites
- Telegram notifications
- Discord notifications
- Slack integration
- HTML email templates
- Environment variables using `.env`
- Logging support
- Docker container
- Scheduled execution using APScheduler
- Deploy to Render or Railway
- Web dashboard for viewing events

---

## 📸 Example Output

```
Feng Suave, Minimalia City, 5.5.2089

[]

New event detected!
Event saved to database.
Email notification sent successfully.
```

When the application runs again:

```
Feng Suave, Minimalia City, 5.5.2089
[]
No upcoming tours
No upcoming tours
Feng Suave, Minimalia City, 5.5.2089
[('Feng Suave', 'Minimalia City', '5.5.2089')]
No upcoming tours
Lions of the IDE, Clone City, 6.5.2088
[]
No upcoming tours
Lions of the IDE, Clone City, 6.5.2088
[('Lions of the IDE', 'Clone City', '6.5.2088')]
No upcoming tours
```

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new feature branch.

```bash
git checkout -b feature-name
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push your branch.

```bash
git push origin feature-name
```

5. Open a Pull Request.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Ashwin V**

GitHub: https://github.com/Ashwin16052002

LinkedIn: https://www.linkedin.com/in/ashwin-v-5124992a9/

---
