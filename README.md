# StudyPocket

StudyPocket is a free, mobile-friendly student productivity web app. It helps students organize study sessions, track assignments, count down to exams, use a focus timer, and calculate weighted grades.

## Features

- Dashboard overview
- Study planner with date, time, and duration
- Assignment tracker with due date, priority, notes, and completion status
- Exam countdown
- Focus timer with focus, short-break, and long-break modes
- Weighted grade calculator
- Browser-local data storage
- JSON data export

## Project structure

```text
studypocket/
├── index.html
├── manifest.json
├── README.md
├── css/
│   └── style.css
└── js/
    ├── app.js
    └── storage.js
```

## Run locally

Keep the folder structure intact and open `index.html` in a modern browser. For best results, host it on a static web host such as Cloudflare Pages.

## Deploy with Cloudflare Pages

1. Create a GitHub repository named `studypocket`.
2. Upload the contents of this folder to the repository root. Upload the folders `css` and `js` as folders; do not upload only the ZIP.
3. In Cloudflare, open **Workers & Pages** and create a Pages project.
4. Connect GitHub and choose the `studypocket` repository.
5. Select **None** for the framework preset.
6. Leave the build command blank.
7. Set the build output directory to `.`.
8. Deploy. Cloudflare will provide a `pages.dev` website address.

Dashboard wording can change over time.

## Data and privacy

StudyPocket does not require an account. The current version saves data in the browser's `localStorage` on the device and browser being used. Data does not automatically sync between devices. Clearing browser data may erase saved information. Use the **Export backup** button to download a JSON backup.

## Notes

This is an early foundation release. Test it in your browser before relying on it for important academic deadlines. The app currently exports backups but does not include an import/restore feature.
