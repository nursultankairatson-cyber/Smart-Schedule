# Smart Student Schedule

A responsive single-page web application built for **INF 106 — Introduction to ICT and Computer Systems** (**Track 2: Software Development, Topic S3**). **Smart Student Schedule** helps university students organize weekly classes, prevent classroom and time-slot conflicts, and track upcoming exam deadlines in real time.

## Links
- **Live Demo:** https://nursultankairatson-cyber.github.io/Smart-Schedule/
- **Source Code:** https://github.com/nursultankairatson-cyber/Smart-Schedule

## Key Features
- **Real-Time Class Tracking:** Automatically evaluates the current time every 60 seconds (`setInterval`) to highlight the ongoing lecture (*"Идёт сейчас"*) and preview the next upcoming class (*"Следующая"*).
- **Schedule Conflict Validation:** Checks time-interval intersections (`Start_A < End_B && End_A > Start_B`) before saving a new lesson, blocking invalid time ranges, overlapping classes, and double-booked classrooms.
- **Instant Search & Day Filtering:** Filters lessons dynamically by course title, instructor, room, or weekday, paired with quick-filter chips (*All Days, Today, Mon–Fri*).
- **Exam Countdown Tracker:** Sorts exams chronologically and displays color-coded urgency badges based on remaining days (Urgent `≤ 3 days`, Soon `≤ 7 days`).
- **Offline Persistence & Demo Mode:** Stores all user data locally in the browser via `localStorage` (`googleStyleSchedule_v4`) with XSS input sanitization (`escapeHtml`) and includes a one-click **Demo Data** button for live presentations.

## Project Structure
```text
Smart-Schedule/
├── index.html   # Semantic layout, search bar, day chips, exam sidebar, and modal form
├── style.css    # Responsive CSS Grid/Flexbox layout, custom variables, and status tags
└── script.js    # Time conversion, conflict detection, live status engine, and localStorage
