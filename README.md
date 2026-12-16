# The Command Centre

Discipline. Progress. Results.

The Command Centre is a personal operating system in one web app. Training, food, money, business, goals, habits, a calendar and a trading journal all live on one dashboard, with Jarvis, a built-in assistant, to run it by text or voice.

## Features

- **HQ dashboard**: widgets you can add, remove, resize and reorder, iPhone-style
- **Pages**: Today, Calendar, Finance, Training + Fuel, Business, Education, Goals, Habits, Missions, Analytics, Motivate, Vision, Debrief, Trader, Premium, Settings
- **Jarvis**: daily briefings, logging by voice or text, reminders, "Hey Jarvis" wake word and Talk mode
- **9 brand themes**: Teal, Emerald green, Electric blue, Purple, Crimson red, Orange, Gold, Silver, RGB rainbow
- **Privacy shield**: blur when you leave, blackout on screenshot keys, image hold-to-view

## Run it

It is a single static page with no build step. Open `index.html` in Chrome, or host the folder on GitHub Pages, Vercel or Netlify.

Data is saved in the browser on the device it is entered on (localStorage and IndexedDB).

## Jarvis modes

| Where it runs | What Jarvis can do |
|---|---|
| Plain website | Built-in commands: briefing, protein, calories, water, expenses, income, savings, workouts, missions, reminders, energy, themes, pages. Uses the browser voice and mic (Chrome or Edge). |
| Inside Claude | Everything above, plus open conversation, memory of facts and Canva designs. |

Planned: a private server for the Claude API and ElevenLabs voice, so the full Jarvis works on the website too. API keys must live on that server and never in this file.

## Licence

© 2026 Céilim Treacy, The Command Centre. All rights reserved. See `LICENSE`.
