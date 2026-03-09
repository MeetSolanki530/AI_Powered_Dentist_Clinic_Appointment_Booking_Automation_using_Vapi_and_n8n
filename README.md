# AI Dentist Clinic Automation 🦷🤖

This project demonstrates how to automate dentist clinic appointment booking using an **AI voice assistant**.

The system acts as a **virtual receptionist** that can talk to patients, check appointment availability, suggest time slots, collect booking details, and schedule appointments automatically.

The goal is to **reduce manual work for clinic staff** and provide a smooth appointment booking experience for patients.

---

# How It Works

1. A patient interacts with the **AI voice assistant**.
2. The AI asks for the preferred **date and time**.
3. The system checks the clinic calendar for availability.
4. If the time is available, the AI collects patient details.
5. The appointment is then **automatically booked**.
6. A confirmation message and email can be sent to the patient.

---

# Features

* AI voice receptionist for clinics
* Automatic appointment availability checking
* Suggests alternative time slots if unavailable
* Collects patient details
* Automatically books appointments
* Sends confirmation messages
* Reduces manual scheduling work

---

# Tech Stack

This project is built using the following tools:

* **Vapi** – AI Voice Assistant for handling conversations
* **n8n** – Workflow automation and logic handling
* **Google Sheets / Google Calendar** – Appointment storage and scheduling

---

# Workflow Overview

```
Patient Call
     ↓
Vapi Voice AI
     ↓
n8n Automation Workflow
     ↓
Check Availability
     ↓
Book Appointment
     ↓
Store in Google Calendar / Sheets
     ↓
Send Confirmation
```

---

# Future Improvements

* Direct phone call integration using **Twilio with Vapi**
* SMS confirmations
* Appointment reminders
* Rescheduling and cancellation automation
* Multi-clinic support
* Admin dashboard for managing bookings

---

# Use Cases

This system can help:

* Dentist clinics
* Medical clinics
* Hospitals
* Service businesses that require appointment scheduling

---

# Benefits

* Saves staff time
* 24/7 appointment booking
* Faster response to patients
* Reduces missed calls
* Improves clinic efficiency

---

# Demo

This repository demonstrates a **working AI receptionist system for dentist clinics** using modern automation tools.

---

# 🎥 Demo Video

Watch the full walkthrough of the system here:

[https://www.youtube.com/watch?v=g5kku6V8Y-M](https://www.youtube.com/watch?v=g5kku6V8Y-M)
