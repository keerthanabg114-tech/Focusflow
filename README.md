# 🎓 FocusFlow — Student Study & Task Planner

A modern, multi-page student study and task planner built with **Python** and **Streamlit**, using local JSON storage (`users.json` and `tasks.json`) with salted password hashing.

## ✨ Features
1. **Authentication & Security:** Salted PBKDF2-SHA256 hashing for passwords and security answers, brute-force lockout protection, and account recovery.
2. **Dashboard:** Time-of-day greeting, motivational quotes, daily goal progress rings, task summary cards, schedule grouping, and celebration balloons.
3. **Task Management:** Add, edit, delete, complete tasks, and track nested subtasks.
4. **Smart Scheduler:** Auto-prioritization by urgency & deadline with time-slot clash warnings.
5. **Time Tracking:** Log actual study minutes, track remaining time, and extend task durations.
6. **Smart Rescheduling:** Free-window slot finder with clash and deadline validation.
7. **Study Timer:** Focus/break timer with task linking and Web Audio ambient rain/white noise.
8. **Daily Planner & Calendar:** Color-coded monthly calendar and daily schedule view.
9. **Reminders & Exam Countdown:** Overdue/upcoming alerts, exam countdowns, and syllabus checklists.
10. **Reports, Insights & Rewards:** Daily study charts, 12-week GitHub-style consistency heatmap, subject analytics, CSV export, unlockable badges, and a growing virtual focus plant.

## 🚀 Run Locally
```bash
pip install -r requirements.txt
python -m streamlit run app.py
