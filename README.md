# Attendance-Tracker
AttendWise — Smart College Attendance Tracker
​A fast, mobile-first web app for tracking college attendance, calculating safe bunks per subject, planning full days off, and managing holidays—built as a single-file app with zero backend required.
​Live App: iamsahilsanjeev.github.io/Attendance-Tracker
​Features
​Daily Attendance Check-In (Today) — One-tap marking for Present, Absent, or Cancel, plus automatic absent tracking for unmarked classes after they end (or at the end of the day). Also supports one-off extra classes and quick single-day holidays.
​Per-Subject Targets & Bunk Calculator (Subjects) — No global 75% default. Set each subject's own minimum attendance percentage (0–100% or leave unset). Automatically shows how many classes you can safely bunk or must attend next to recover, includes prior attendance adjustments, and offers a What-If simulator.
​Multi-Select Holiday Calendar (Calendar) — Tap dates to toggle selection, use Shift + Click on desktop, or pick a date range to mark or remove labeled holidays in bulk. Holidays are excluded from attendance totals, auto-absent logic, and bunk math.
​Smart Day Off & Trip Planner (Day Off) — Highlights the safest full day off in your weekly routine while keeping every subject above its own target. Includes a Multi-Day Trip Simulator that automatically skips marked holidays.
​Routine Builder & Timetable Scanner (Routine) — Manually add, edit, or delete recurring weekly classes (lectures, labs, tutorials, rooms, and multi-unit classes), or scan a timetable image with Gemini AI to draft your schedule.
​History, Settings & Backup — Filterable attendance log, customizable semester start/end dates, dark/light theme toggle, and full JSON Export / Import backups.
​Tech Stack
​HTML5 & CSS3 (with Tailwind CSS via CDN)
​Vanilla JavaScript (ES6+)
​LocalStorage for instant, client-side persistence (no account or server needed)
​How to Install on Your Phone (PWA)
​1. Open iamsahilsanjeev.github.io/Attendance-Tracker in Chrome or Samsung Internet.
​2. Tap ⋮ (More) → Install and create shortcut → Install (or Add to Home screen).
​3. Launch AttendWise directly from your app drawer or home screen.
​Note: To enable full standalone PWA installation (no browser bar), make sure manifest.json, sw.js, icon-192.png, and icon-512.png are uploaded in the root of this repository alongside index.html.
​Data Storage & Backups
​All routines, subjects, attendance logs, and holidays are stored locally inside your browser's localStorage on your device.
​Clearing your browser's Cookies and site data or switching to a different browser/device will reset or isolate your data.
​Use History & Settings → Export JSON regularly to save a backup copy to your device or Google Drive, and Import JSON to restore or move your data to another device.
​Running Locally
​No build tools or dependencies required:
1. Download or clone this repository:
   git clone https://github.com/iamsahilsanjeev/Attendance-Tracker.git
2. Open index.html in any modern web browser.
Notes
​AI Timetable Scanner: The image-to-timetable scanner uses the Gemini API and requires your own API key if hosted outside Gemini Canvas. Manual routine entry works completely standalone.
​Cross-Device Sync: Data is local by default. Optional cloud sync can be added with Firebase Firestore or Supabase if you want real-time sync between your phone and laptop.
