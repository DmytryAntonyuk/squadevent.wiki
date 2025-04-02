# 🎮 Discord Event Manager Bot

A powerful Discord bot for organizing gaming events with player/team registration, participation confirmation, squad distribution, and seamless integration with **Google Sheets**.

---

## 🚀 Features

### 🛠️ Admin Tools
- `/create_event` – create new event with parameters like slots, queue, server name, confirmation and deadline time.
- `/close_event` – manually close registration.
- `/sync` – synchronize bot commands with Discord.
- `/setlang` – switch localization (`en`, `ru`, `uk`).

---

## 👤 Registration

### Slash Commands
- `/register` – register a solo player by `event_id`.
- `/register_team` – register a team with number of players and squads.
- `/cancel_registration` – cancel a player or team registration by name.

### Interactive Buttons
- **Register** – starts the registration process (solo/team).
- **Cancel** – cancel the current registration.
- **Confirm Participation** – available before event start.
- **Show Participants** – shows last 5 registered players.
- **Show Squads** – shows current squad assignments.

---

## 📩 Participation Confirmation

- Sends DM confirmation requests automatically `X` hours before the event.
- Supports individual and team confirmations.
- Confirmation status and timing are saved in Google Sheets.

---

## 📊 Progress Bar

- Dynamic visual progress:
  - Green = registered slots
  - Red = queued slots
  - Gray = available
- Updates in real-time after each registration/cancellation.
- Displayed inside the event message as a visual indicator.

---

## 🧾 Google Sheets Integration

- Each event has its own sheet.
- Master sheet includes event status, participant counts, server details, etc.
- Updates automatically on any change.

---

## 🔄 State Management

- Uses `state.json` to store active events and their message/channel IDs.
- Fully restores all event messages with buttons on bot restart.
- `/refresh` command allows manual sync from Google Sheets.

---

## 🌍 Localization

- Fully multilingual: English, Russian, Ukrainian.
- All messages, buttons, modals, and commands are translated.
- Server-wide language settings via `/setlang`.

---

## 📌 Rules and Logic

- One solo and one team registration per user per event.
- Max squads: `floor(players / 9) + 1`.
- Events auto-close on reaching registration + queue limit.
- Confirmation must be submitted before the configured deadline.

---

## ✅ Built With

- [discord.py](https://github.com/Rapptz/discord.py) (UI Modals, Buttons, Views)
- [Google Sheets API](https://developers.google.com/sheets/api)
- Python 3.11+

---

## 📷 Screenshots

_(Add screenshots of UI, buttons, progress bar, DM confirmation messages, etc.)_

---

## 📄 License

MIT

---

## 🙌 Contributing

Coming soon: development guide, setup instructions, and roadmap.

---

