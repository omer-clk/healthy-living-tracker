# Healthy Life & Habit Tracker

A terminal-based personal health tracking system written in Python with SQLite.

![Healthy Life & Habit Tracker screenshot](docs/screenshot.png)

## About The Project

This is a console application designed to help users track daily health habits, nutrition, and personal recovery goals. All user data is securely stored in a local SQLite database (`veriler.db`).

## Features

### 1. User & Admin System
* User registration and login system with secure SQL queries.
* **Admin Panel:** View registered users and read feedback saved in `geribildirimler.txt`.

### 2. Daily Health Tracking
* **Water Tracking:** Track daily water intake (in liters) with dynamic health reminders.
* **BMI Calculator:** Calculate Body Mass Index using height and weight, showing your status (Underweight, Normal, Overweight).
* **Calorie Counter:** Select from a built-in food menu (32 items) and log portions to track daily calories.
* **Workout Log:** Record whether you completed at least 30 minutes of exercise today.

### 3. Habit & Health Counters
* **Quit Smoking Tracker:** Tracks smoke-free days and displays real body recovery milestones (heart rate, nicotine clearance, lung capacity). Can be reset if needed.
* **Quit Alcohol Tracker:** Tracks clean days and shows organ regeneration progress (sleep quality, liver health).
* **Menstrual Cycle Tracker:** Calculates elapsed days, predicts the next period date (based on a 28-day cycle), and alerts the ovulation window (days 12–16).

### 4. Feedback System
* Users can submit feedback directly from the console, which is saved to a text file for admins to review.

## Built With

* **Python 3**
* **SQLite3** (Built-in database)
* **Modules:** `sqlite3`, `os`, `datetime`

## Getting Started

### Requirements

- Python 3 (no external packages needed)

### Run

```bash
python saglikli_yasam_takip_sistemi.py
```

On first run, `veriler.db` is created automatically.
