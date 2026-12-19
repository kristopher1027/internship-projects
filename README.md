# Software Development Internship: 5 Mini-Projects (HTML/CSS/JavaScript)

Each task is in its own folder and is one self-contained `index.html`.
No installs, no libraries, no build step.

## How to run (all tasks)
1. Open the task's folder.
2. Double-click `index.html` (it opens in your browser).

| Folder | Task | Notes |
|---|---|---|
| task1-emi-calculator | Loan EMI Calculator | Enter amount, yearly rate %, tenure. Rate 0% is handled. |
| task2-weather-api | Fetch data from an API | Needs internet. Uses the free Open-Meteo API (no key). |
| task3-blog-app | Blog with local storage | Posts persist in your browser after refresh. |
| task4-number-guessing | Number guessing game | Random 1-100, hints, guess counter, Play again. |
| task5-contact-book | Contact book | Add, list, search by name, delete. Saved in local storage. |

## Quick test ideas
- EMI: 500000 at 8.5% for 5 years gives about 10,258.27 per month.
- EMI: 120000 at 0% for 12 months gives exactly 10,000.00.
- Blog/Contacts: add items, refresh the page, delete one, refresh again.
- Guessing: try 0, 101, blank, and 3.5 (all rejected and not counted).
- Weather: try a real city and a nonsense name (shows a clear error).
