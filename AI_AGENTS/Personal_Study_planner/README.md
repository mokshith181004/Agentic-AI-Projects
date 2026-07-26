# 📚 Personal Study Planner

## Overview

Personal Study Planner is an AI-powered study planning assistant built using **n8n** and the **Google Gemini API**. It creates personalized study schedules based on the user's subjects, exam dates, study hours, and learning priorities.

## Features

- 📅 Generates personalized study plans
- 📖 Accepts multiple subjects
- 📝 Considers examination dates
- ⏰ Plans according to available study hours
- 🎯 Prioritizes weak subjects
- 🔄 Updates the schedule when new exams or assignments are added
- 📚 Provides revision plans
- 💡 Gives daily study tips
- 🌟 Includes motivational reminders
- 🧠 Uses conversation memory for follow-up requests

## Tech Stack

- n8n
- Google Gemini API
- AI Agent
- Simple Memory

## Workflow

```
Chat Trigger
      │
      ▼
AI Agent
├── Google Gemini Chat Model
└── Simple Memory
      │
      ▼
Personalized Study Plan
```

## Sample Input

```
Subjects:
AI, DBMS, Operating Systems

Exam Dates:
AI - 15 August
DBMS - 18 August
Operating Systems - 21 August

Study Hours:
4 hours/day

Weak Subject:
AI

Assignments:
DBMS Assignment due on 10 August
```

## Sample Output

- Day-wise study timetable
- Revision schedule
- Subject priorities
- Daily motivation
- Study tips

## Future Enhancements

- 📊 Progress Tracker
- 📄 PDF Export
- 📅 Google Calendar Integration
- 📧 Email Reminders
- 📈 Weekly Performance Report

## Author

**Gadde Mokshith Reddy**