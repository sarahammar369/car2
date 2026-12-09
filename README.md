# My Car Hub

A single-page personal car-ownership hub for a new driver in Egypt. No build step and no dependencies to install: everything is in `index.html`.

## What's inside

- **Course, 15 days, Words, Curriculum, Advanced driving:** study checklists with progress gauges and Learn / Videos search buttons
- **Egypt papers, Abroad:** document checklists, document log with expiry dates
- **Maintenance, Calendar:** car details, check guides, schedule with next-due dates and a month calendar
- **Expenses:** expected-expense budget plus an expense log
- **Shopping, Accessories:** checklists with Noon and Amazon search buttons
- **Dream cars:** photos, suggested model year, links to search in Egypt
- **Videos:** top channels and the video learning paths
- **PDFs & notes:** save PDFs on your device and read them in the page

## Run it

Open `index.html` in a browser.

## Publish on GitHub Pages

1. Create a new repository and upload all files in this folder (including `.nojekyll`).
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then **Save**.
4. After a minute your page is live at `https://<your-username>.github.io/<repo-name>/`.

## Good to know

- Your ticks, notes, photos and saved PDFs are stored in your own browser (localStorage and IndexedDB). They do not sync between devices or browsers, and they are tied to the web address you open the page from.
- The page loads Google Fonts and, when you open a PDF, pdf.js from cdnjs, so those need an internet connection.
- Check Egyptian rules and fees with the Traffic Authority; the intervals in the maintenance schedule are starting points, so follow your owner's manual.
