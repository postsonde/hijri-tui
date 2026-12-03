# ☪ hijri-tui
> **⚡ RAW INTERFACE // postsonde·**<br>
>**Terminal UI for the Islamic Hijri calendar  🌑 🌒 🌓 🌔 🌕 🌖 🌗 🌘 with lunar phases, Sunnah fasting days, and holy days — styled in the Dracula dark theme.** Powered by [Textual](https://textualize.io) and the [AlAdhan Islamic Calendar API](https://aladhan.com).



<p align="center">
  <img src="screenshot_hijri.gif" alt="Hijra Terminal Suite Demo" width="85%" />
</p>



## ✨ Features

- **Native Hijri Calendar Grid:** Months start on the 1st of the Hijri month and follow the Islamic week (`Al-Ahad` to `Al-Sabt`).
- **Daily Lunar Phases:** Displays the corresponding moon phase (`🌑` to `🌘`) for every day of the lunar cycle.
- **Color-Coded Highlights (Dracula Theme):**
  - 🟧 **Today:** Highlighted with a double orange border (`#FFB86C`).
  - 🟩 **Official Holy Days:** Highlighted in green (`#50FA7B`) with highest priority.
  - 🟨 **Ayyam al-Bid (13th, 14th & 15th):** Highlighted in soft yellow (`#F1FA8C`).
  - 🟦 **Sunnah Fasting Days (Al-Athnayn & Al-Khamees):** Highlighted in cyan (`#8BE9FD`).
  - 🟪 **Jumu'ah (Friday):** Highlighted in purple (`#BD93F9`).
- **Live Day Details Sidebar:** Shows Hijri date (English & Arabic), Gregorian date, lunar phase name, and fasting/holiday notes while navigating.
- **Gregorian Overlay Toggle:** Press `g` anytime to toggle Gregorian dates and weekday labels on the calendar tiles.

---

## 📦 Installation

![Bash](https://img.shields.io/badge/Bash-000000?logo=gnubash&logoColor=50FA7B)
![Shell](https://img.shields.io/badge/Shell-50FA7B) [![PyPI](https://img.shields.io/pypi/v/hijri-tui?color=1E40AF&logo=pypi&logoColor=FFD43B)](https://pypi.org/project/hijri-tui/) Install globally in an isolated environment using [pipx](https://pypa.io):


```bash
pipx install hijri-tui
```

### Run

![Bash](https://img.shields.io/badge/Bash-000000?logo=gnubash&logoColor=50FA7B)
![Shell](https://img.shields.io/badge/Shell-50FA7B)

```bash
hijri
```

---

## ⌨️ Keybindings

| Key | Action |
| :--- | :--- |
| `←` `→` `↑` `↓` | Navigate across days in the calendar grid |
| `n` | Next Hijri month |
| `p` | Previous Hijri month |
| `t` | Jump back to today's Hijri date |
| `g` | Toggle Gregorian dates & weekday names |
| `Ctrl+P` | Open Textual command palette |
| `q` | Quit application |

---

## 🙏 Credits

- Calendar & Hijri conversion data provided by the [AlAdhan API](https://aladhan.com).
- Color palette based on the [Dracula Theme](https://draculatheme.com).

---

## 📄 License

* [![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)  **🄯** ![All Lights Returned](https://img.shields.io/badge/All%20Lights%20Returned-D4AF37) **©** [postsonde](https://postsonde.github.io)·

---

## ☪ Islamic Terminal Suite (Dracula Theme)
> **⚡ RAW INTERFACE // postsonde·**<br>
> A minimalist suite of Islamic terminal applications bundle built with Python & [Textual](https://textualize.io), styled in the [Dracula](https://draculatheme.com) dark theme.

<p align="center">
  <img src="islamic-tui-suite.gif" alt="Islamic Terminal Suite Demo" width="85%" />
</p>

| App | Command | Description |
| :--- | :--- | :--- |
| **[salah-tui](https://github.com/postsonde/salah-tui.git)** | `salah` | Islamic prayer times mapping the sun path on the horizon, Hijri date & calculation methods |
| **[hijri-tui](https://github.com/postsonde/hijri-tui.git)** | `hijri` | Native Hijri calendar with lunar phases, Sunnah fasting & holy days |
| **[quran-tui](https://github.com/postsonde/quran-tui.git)** | `quran` | Study the Holy Quran with 100+ translations, side-by-side view & bookmarks |
| **[asma-tui](https://github.com/postsonde/asma-tui.git)** | `asma` | Learn the 99 Names of Allah with flashcards, streak quiz & directory |

---
<p align="center"><code>Status: Active | postsonde.github.io | License: GNU GPLv3 | Simulated Gemini/Web Hybrid</code></p>
