# HabitKit

A small, private habit tracker that runs as a static website. Log daily check-ins, set measurable or weekly goals, see consistency on color-coded grids, and keep a portable JSON backup of your data.

## Open the app

Once GitHub Pages is enabled, visit:

https://obiwandac0die.github.io/HabitKit/

You can also open `index.html` directly in a modern browser. No build step, account, or external service is required.

## Features

- Daily, numeric-target, and times-per-week habits
- Custom schedules, colors, and icons
- Date navigation for reviewing and updating past check-ins
- Recent activity grids, streak counts, weekly chart, and yearly heatmap
- Dark and light themes
- JSON backup and validated restore
- Local browser storage; habit data is not uploaded

## Data and privacy

Habit data is stored in this browser's local storage on this device. It does not automatically sync to other browsers or devices. Download a backup before clearing browser data or moving devices. Restoring replaces the current habit list after confirmation.

## Publish with GitHub Pages

The workflow in `.github/workflows/pages.yml` deploys the repository whenever code is pushed to `main`. To enable it:

1. Open the repository's **Settings → Pages**.
2. Set the build and deployment source to **GitHub Actions** if it is not already selected.
3. Open **Actions** and check the **Deploy HabitKit to GitHub Pages** workflow.

After its first successful run, the app is available at the URL above.

## Run locally

Open `index.html` in a browser, or serve the repository directory with any static file server. The app is built with standard HTML, CSS, and JavaScript.

## License

MIT. See [LICENSE](LICENSE).
