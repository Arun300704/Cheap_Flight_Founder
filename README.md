# ✈️ Cheap Flights Finder

A Python-based flight tracking and alert system that automates the search for low-cost flights and notifies users in real-time. The project integrates multiple APIs and tools to streamline flight data collection, management, and notification.

---

## 🚀 Features

- 🔍 Flight Search Automation using **Amadeus API**
- 📊 Data Management with **Google Sheets API (Sheety)**
- 📱 Real-time Alerts through **Twilio API**
- 📧 Email Notifications using **smtplib**
- 👤 User Behavior Analysis and tailored notifications
- 🧱 Object-Oriented Design for modular, maintainable, and scalable code
- 💸 Saves users money by identifying and alerting on early, low-fare bookings

---

## 🧰 Tech Stack

### Programming Language
- Python

### APIs Used
- Amadeus (Flight Data)
- Sheety (Google Sheets Integration)
- Twilio (SMS Alerts)

### Libraries & Tools
- requests
- datetime
- smtplib
- Google Sheets (Lightweight Database)

### Design Principles
- Object-Oriented Programming (OOP)
- DRY (Don't Repeat Yourself)
- Modular Architecture

---

## 📌 How It Works

The flow of the program can be understood from the image below.

### Program Flow

1. **Flight Data Initialization**
   - User enters cities and preferred travel details into a Google Sheet.

2. **IATA Code Lookup**
   - Fetches IATA codes using the Amadeus API.
   - Updates the Google Sheet automatically.

3. **Price Check**
   - Retrieves flight prices and availability from the Amadeus API.

4. **Alert Trigger**
   - If the ticket price falls below the target price:
     - 📱 Sends an SMS via Twilio.
     - 📧 Sends an email with flight details.

5. **Logging & Monitoring**
   - Tracks interactions for user behavior analysis and optimization.

---

## 📈 Benefits

- ✅ Automates tedious flight searches
- ✅ Reduces human error in tracking the best deals
- ✅ Saves users money with early-bird alerts
- ✅ Reduces manual work by **80%** through automation