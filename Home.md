# Health Tracker - User Manual

![image](https://github.com/user-attachments/assets/96ecd01e-9004-4d13-8ed7-0d9372b1acc0)


**Version:** 1.0  
**Team Name:** SE Team05  
**Members:** Do Davin & Thy Sethasarakvath  

---

## Table of Contents
1. [Introduction](#1-introduction)
2. [Getting Started](#2-getting-started)
   - [System Requirements](#system-requirements)
   - [Installation](#installation)
3. [How to Use](#3-how-to-use)
   - [First Launch](#31-first-launch)
   - [Main Menu](#32-main-menu)
4. [Feature Guides](#4-feature-guides)
   - [BMI Calculator](#-bmi-calculator)
   - [Step Tracker](#-step-tracker)
   - [Water Tracker](#-water-tracker)
   - [Sleep Tracker](#-sleep-tracker)
   - [Heart Tracker](#-heart-tracker)
5. [Troubleshooting](#5-troubleshooting)
6. [Support](#6-support)

---

## 1. Introduction

The **Health Tracker** is a Java-based console application that helps users monitor key health metrics:

- ✅ **BMI (Body Mass Index)**
- ✅ **Daily Steps**
- ✅ **Water Intake**
- ✅ **Sleep Quality**
- ✅ **Heart Rate Analysis**

All data is stored in **MySQL** for progress tracking.

---

## 2. Getting Started

### System Requirements

| Component | Requirement |
|-----------|-------------|
| **OS** | Windows 10/11, macOS, or Linux |
| **Java** | Version 17+ |
| **MySQL** | Version 8.0+ |
| **RAM** | Minimum 4GB |

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/health-tracker.git
   cd health-tracker

2. Set up MySQL:

* Import the provided database.sql into MySQL Workbench

* Update database credentials in the code if needed

3. Run the application:

```bash
javac src/Main.java
java src.Main

```
## 3. How to Use
#### 3.1 First Launch
When you start the application, you'll be prompted to enter:

1. Name (letters only, e.g. John Doe)
2. Age (between 15-100)
3. Gender (M or F)

#### 3.2 Main Menu
After entering your details, you'll see this menu:

```
╔════════════════════════════════════════╗
║          Health Tracker Menu           ║
╠════════════════════════════════════════╣
║  1. BMI Calculator                     ║
║  2. Step Tracker                       ║
║  3. Water Tracker                      ║
║  4. Sleep Tracker                      ║
║  5. Heart Tracker                      ║
║  6. Exit                               ║
╚════════════════════════════════════════╝
```
## 4. Feature Guides
## 📊 BMI Calculator
**How to use:**

1. Select **Option 1**

2. Enter:

* Your weight in kg (e.g. 70)
* Your height in meters (e.g. 1.75)

**Example Output:**
```
Health Report for Mr. John Doe:

BMI: 22.86
GENDER: M
AGE: 25

Your weight is within a healthy range!
```

## 🚶 Step Tracker
**How to use:**

1. Select **Option 2**

2. Enter:

* Steps taken today (e.g. 5000)
* Your daily step goal (e.g. 8000)
* Your weight in kg (for calorie calculation)

**Example Output:**
```
Total steps today: 5000 steps
Your step goal: 8000 steps
You need 3000 more steps to reach your goal!
Calories burned today: 250.00 calories
```
## 💧 Water Tracker
**How to use:**

* Select **Option 3**
* Set your daily water goal in liters (e.g. 2.5)
* Log each time you drink water (e.g. 0.5)

**Example Output:**
```
Total Water Intake: 1.5 L
Goal: 2.5 L
Hydration Level: Hydrated

Water Intake History:
The Number of Intake 1: 0.50 L
The Number of Intake 2: 1.00 L
```
## 😴 Sleep Tracker
**How to use:**

1. Select **Option 4**

2. Enter:

* Sleep start time (e.g. 23:00)
* Wake-up time (e.g. 07:00)
* Minutes awake during night

**Example Output:**
```
Total Time in Bed: 8.00 hours
Total Sleep Duration: 7.50 hours
Sleep Efficiency: 93.75%
Sleep Quality: Excellent! Keep it up!
```
## ❤️ Heart Tracker
**How to use:**

1. Select **Option 5**

2. Enter:

* Resting heart rate (e.g. 60)
* Current heart rate (e.g. 120)

Example Output:
```
Max Heart Rate: 195 BPM
Your Current Heart Rate: 120 BPM
Your Heart Rate Reserve: 60 BPM
Heart Rate Zone: Fat Burn Zone
```
## 5. Troubleshooting

### 🛠️ Common Issues and Solutions

| Issue | Symptoms | Solution |
|-------|----------|----------|
| **Database connection fails** | "Database connection error" message | 1. Verify MySQL service is running<br>2. Check credentials in `connectionToDatabase()`<br>3. Ensure `PASSWORD` environment variable is set |
| **Invalid input errors** | "Invalid input!" messages | 1. Enter numbers for weight/age<br>2. Use correct formats (e.g. `1.75` for height)<br>3. Follow on-screen instructions |
| **Color display issues** | Strange symbols or no colors | 1. Use a modern terminal (Windows Terminal/iTerm2)<br>2. Enable ANSI color support |
| **App crashes on startup** | Immediate termination | 1. Verify Java 17+ is installed (`java -version`)<br>2. Check for missing dependencies |
| **Step tracking errors** | Incorrect calorie calculations | 1. Enter weight in kg (20-200 range)<br>2. Ensure step count is positive number |



## 6. Support

### 📬 Contact Options

| Support Method | Availability | Response Time |
|----------------|--------------|---------------|
| **GitHub Issues** | 24/7 | 1-2 business days |
| **Email Support** | Mon-Fri, 9AM-5PM | <24 hours |
| **Community Forum** | 24/7 | Variable |

### 🐞 Reporting Bugs

**Required Information:**
1. Exact steps to reproduce the issue
2. Expected vs actual behavior
3. Screenshots of error messages
4. Environment details:
   ```plaintext
   - OS: [e.g. Windows 11]
   - Java Version: [from `java -version`]
   - MySQL Version: [e.g. 8.0.32]

### 📧 Contact Information
**Primary Support:**
```
Email: thy.sethasarakvath7547@gmail.com
GitHub: https://github.com/Scar-king/Project-Health-Tracker.git/issues
```
**Emergency Contact:**
```
Phone: +855 969337547
