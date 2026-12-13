# Daily Log

<img src="icon-512.png" width="96" align="right" alt="Daily Log icon">

A personal daily task tracker in a single HTML file. Plan your day, track hours on tasks, and level up a game-style profile with achievements.

**Live site:** https://hallens.github.io/daily-log/

## Features

- **Day page** â€“ add tasks, tag them, star the important ones, and tick them off.
- **Time tracking** â€“ press â–¶ on a task to track hours, or link a task to the focus timer (15, 25 or 50 minutes).
- **Mood, notes and a quote of the day** for every day.
- **History** â€“ hours on record, a 20-week heatmap, hours by tag and by weekday, and searchable past days.
- **Profile** â€“ level and XP, recent activity in hours, a card per tag, best days and an achievement showcase.
- **Achievements page** â€“ 45+ achievements in bronze, silver, gold and diamond. Rare ones stay hidden until you earn them.
- **Custom tags** â€“ create your own, like *Pathology*, each with its own card, hours and achievements.
- Light and dark themes, phone-friendly layout, and an app icon for the iPhone Home Screen.

## Use it on iPhone

1. Open the live site in **Safari**.
2. Tap **Share**, then **Add to Home Screen**.
3. Tap **Add**. The Daily Log icon is used automatically.

## Where your data is stored

This version saves everything in your browser's local storage, on that device only. Nothing is sent anywhere. Different browsers and devices don't share data, and clearing your browser's website data deletes it.

## Run it locally

It's one static file. Open `index.html` in a browser, or serve the folder:

```
npx serve .
```

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app: HTML, CSS and JavaScript |
| `icon.svg` | App icon source |
| `icon-1024.png`, `icon-512.png` | App icon for the Home Screen and favicon |
