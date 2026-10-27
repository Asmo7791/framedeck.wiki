Every widget sizes itself from the space it gets, from a 240 px round cooler screen up to a 4K monitor. Select a widget on the screen to change its settings in the right panel.

| Widget | What it shows |
|---|---|
| 🕒 Clock | Digital or analog time, any time zone |
| 📅 Date | Weekday and date, in your language (English, 简体中文, 繁體中文 and more) |
| Month calendar | This month with today marked |
| ⛅ Weather | Now and the week ahead, from [Open-Meteo](https://open-meteo.com). No API key needed |
| 📈 This computer | CPU, memory and uptime of the computer running FrameDeck |
| Countdown | Days until a date |
| Progress | How far through the year, month, week or day |
| Text | Any text: a note, quote or heading |
| Image & video | A photo, GIF or short looping video (up to 60 s; PNG, JPG, GIF, WebP, MP4, MOV, WebM) |
| Hacker News | Top stories right now; tap one to read |
| News feed | Headlines from 19 ready-made feeds (BBC, NPR, The Guardian, NYT, Al Jazeera, CNBC, The Economist, The Verge, Ars Technica, TechCrunch, Engadget, Wired, NASA, ScienceDaily, ESPN, BBC 中文…), or choose **Custom link…** and paste any RSS or Atom feed |
| World clocks | Several cities at a glance |
| Calendar events | Upcoming events from an iCal link (for example Google Calendar's "secret address in iCal format") |
| Sports scores | Live and recent games: NBA, NFL, MLB, NHL, college sports, soccer leagues, and **esports** (see below) |
| Crypto prices | Prices and 24 h change from CoinGecko |
| Air quality | US AQI and PM2.5 from Open-Meteo |
| Sun & moon | Moon phase, plus sunrise and sunset for a city |
| 🍅 Pomodoro timer | Focus sessions with short and long breaks; Start, Pause, Skip and Reset buttons, and an optional chime |
| 💧 Water tracker | Tap ＋ for each glass; daily goal, amount in ml or oz, and a reminder if it's been a while |
| ✅ Habit tracker | Tick off daily habits; shows the last 7 days and your streaks |
| 🧘 Move breaks | Counts down to your next break and suggests a stretch; tap Done after it |
| 🎵 Now playing | What Spotify or Apple Music is playing (Mac only) |
| Rotating text | Cycles through quotes, reminders or facts |
| Kraken stats | Liquid, CPU and GPU temperature when shown on an NZXT Kraken (see [[NZXT Kraken LCD]]) |
| Web page | Embeds a web page, such as a StreamElements overlay (some sites block embedding) |

## Tap-to-use widgets

The pomodoro, water, habit and move-break widgets have buttons. Use them on a tablet, phone or touch screen showing the screen (see [[Tablets and Phones]]), or in a display window with the mouse. Their progress is saved on the computer running FrameDeck, so every screen showing the same widget stays in step, and water and habits start fresh each day at midnight (that computer's time).

## Rainmeter skins

The **Rainmeter skin** widget shows skins made for Rainmeter. See [[Rainmeter Skins]].

## Esports

Pick an **Esports** league in the Sports scores widget.

No account is needed.

- **Dota 2** comes from [OpenDota](https://www.opendota.com): live and recent pro matches.
- **League of Legends, Counter-Strike 2, Valorant, Overwatch, Rainbow Six Siege and Rocket League** come from [PandaScore](https://pandascore.co) through FrameDeck's shared esports feed: live, upcoming and recent matches.
- If the shared feed is busy or down, make a free PandaScore account and paste your API token into the widget's **Your own PandaScore token** box. Your token goes straight to PandaScore and stays on your computer; other devices on your network never see it.

Type a team's short name or part of its name in **Only this team** to follow one team.

## Stream overlays (StreamElements and similar)

Overlay links made for OBS browser sources usually work in the **Web page** widget: paste the overlay link as the address. Overlays have a see-through background, so set the widget's **Background** to **None** to see your screen behind it.

- Sound usually plays in FrameDeck's own display windows. Phones, tablets and some browsers block it until you tap the page.
- The overlay link works like a password. While network sharing is on, other devices on your network can see it in the screen's settings.

Want something else? Make it yourself in Widget Studio: see [[Writing Widgets]]. You can also hover any built-in widget and click **✎** to change its code.
