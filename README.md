<div align="center">

<img src="assets/banner.svg" alt="VORTEX HUD — Local Windows Desktop Copilot" width="100%" />

<p><strong>A local-first Windows AI desktop copilot with a spinning Arc Reactor HUD, voice &amp; gesture control, UI automation, FSRS study coach, and Telegram remote.</strong></p>

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-f59e0b?style=flat-square&logo=windows&logoColor=ffd166&labelColor=0b1320" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/Python-3.12-f59e0b?style=flat-square&logo=python&logoColor=ffd166&labelColor=0b1320" alt="Python 3.12" />
  <img src="https://img.shields.io/badge/Storage-Local%20SQLite%20WAL-f59e0b?style=flat-square&logo=sqlite&logoColor=ffd166&labelColor=0b1320" alt="Local SQLite WAL" />
  <img src="https://img.shields.io/badge/License-MIT-f59e0b?style=flat-square&labelColor=0b1320" alt="MIT License" />
</p>

<br />

<img src="assets/hud-preview.svg" alt="Arc Reactor HUD Interface Preview" width="430" />

</div>

---

I built this because most desktop assistants either live inside a browser tab or get in the way while you're actually working. This one sits cleanly on your Windows desktop as a lightweight Tkinter Arc Reactor HUD, connects to a multimodal voice &amp; vision engine, and keeps your memory, study schedules, and reminders on disk in SQLite.

Works out of the box in **Hinglish** (`JARVIS.bat`) or **English** (`JARVIS_eng.bat`) sharing the same local memory.

---

## Core Pillars

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>1. Hands-Free Control (Voice + Gestures)</h3>
      <ul>
        <li><strong>Multi-trigger wake:</strong> Say <code>"Hey Jarvis"</code> (offline wake word), clap twice, hit <code>Ctrl+Alt+J</code>, or type directly in the HUD.</li>
        <li><strong>Interruptible speech:</strong> Audio ducking lowers background music/videos while listening, and you can interrupt replies mid-sentence.</li>
        <li><strong>Webcam hand gestures:</strong> On-demand MediaPipe recognizer for ✌️ wake, ✋ play/pause, 👉/👈 track skip, 👍/👎 volume, and ✊ stop speaking (auto-offs when idle).</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>2. Smart Study Coach (FSRS + Planner)</h3>
      <ul>
        <li><strong>FSRS flashcards:</strong> Anki-style spaced repetition (<code>again</code> / <code>hard</code> / <code>good</code> / <code>easy</code>) with due-card counts right on the HUD status bar.</li>
        <li><strong>Backlog &amp; mistake planner:</strong> Schedules daily lecture targets by exam weightage, logs weak chapters in a mistake diary, and generates mixed practice sets.</li>
        <li><strong>Focus &amp; notes:</strong> Intent-guarded Pomodoro sessions with active-window distraction nudges, plus rendered Markdown + MathJax HTML notes saved locally.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>3. Persistent Local Memory &amp; Protocols</h3>
      <ul>
        <li><strong>SQLite WAL core:</strong> Conversations, facts, contacts, study logs, usage stats, and reminders live in a single local <code>jarvis_memory.db</code> file.</li>
        <li><strong>Reminders &amp; timers:</strong> Exact timers and one-off or repeating (<code>daily</code> / <code>weekly</code>) reminders checked in the background.</li>
        <li><strong>Custom protocols:</strong> Chain multi-step routines like <code>"night protocol"</code>, <code>"study protocol"</code>, or define your own from chat.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>4. Windows UI Automation + Telegram Remote</h3>
      <ul>
        <li><strong>Direct desktop control:</strong> Launch/close Start Menu apps, control volume, brightness, media keys, clipboard, files, and power state (<code>lock</code>, <code>sleep</code>, <code>shutdown</code>).</li>
        <li><strong>UI Automation + Vision:</strong> Reads live foreground window controls (<code>screen_controls</code> / <code>click_control</code>) or falls back to screen-grab vision when needed.</li>
        <li><strong>Telegram uplink:</strong> Pair your phone once via a 6-digit HUD code to send commands, voice notes, or photos remotely—and receive files, alerts, or screenshots back.</li>
      </ul>
    </td>
  </tr>
</table>

---

<details>
<summary><strong>Quickstart (3-step setup)</strong></summary>

1. **Clone &amp; create a virtual environment (Windows 10/11, Python 3.12):**
   ```powershell
   git clone https://github.com/manishships/vortex-hud.git
   cd vortex-hud
   py -3.12 -m venv .venv
   .venv\Scripts\python -m pip install -r requirements.txt
   ```

2. **Configure local keys &amp; profile:**
   ```powershell
   copy keys.env.example keys.env
   ```
   - Add your multimodal AI engine API key (and optional speech/Telegram tokens) inside `keys.env`.
   - Create `config_local.py` (gitignored) with your name, city, and target exam date:
     ```python
     USER_NAME = "Alex"
     HOME_CITY = "Delhi"
     BOARD_EXAM_DATE = "2027-02-15"
     ```

3. **Launch:**
   - Double-click **`JARVIS.bat`** for the HUD (Hinglish) or **`JARVIS_eng.bat`** (English).
   - Run **`Self Test.bat`** or **`Mic Test.bat`** anytime to verify mic levels, TTS, database state, and system tools.

</details>

<details>
<summary><strong>Project Architecture</strong></summary>

| Module | Responsibility |
|---|---|
| `jarvis.py` | Main entry point, tool registry (`ALL_TOOLS`), brain routing &amp; cooldown fallback, single-instance lock |
| `hud.py` / `hud_app.py` | Tkinter Arc Reactor HUD, thread-safe UI queue, inbox worker loop, confirmation prompt &amp; alerts |
| `brains.py` | Multimodal voice/vision/tool-calling engine wrappers with automatic backup routing |
| `voice.py` | Speech synthesis (`edge-tts`), audio FX, mixer auto-recovery, wake word (`openWakeWord`), clap detector, STT |
| `gestures.py` | On-demand MediaPipe webcam hand-gesture recognizer and wrist-swipe detector |
| `pc_control.py` | Windows UI Automation, Start Menu apps, volume/brightness, screen vision, MathJax note generator, power actions |
| `study.py` / `planner.py` | FSRS spaced-repetition scheduler, Pomodoro focus sessions, active-window screen-time tracker, backlog/mistake planner |
| `memory.py` | Thread-safe SQLite WAL persistence (`jarvis_memory.db`), contacts, repeating reminders, protocols, RSS news &amp; search |
| `proactive.py` | Startup briefing, battery thresholds, eye-break reminders, and evening review prompts |
| `telegram_bot.py` | Long-polling Telegram client with 6-digit pairing, voice/photo handling, and remote confirmation |
| `browser.py` | Dedicated Playwright browser session for web browsing, YouTube Music playback, and optional web chat |

</details>

<details>
<summary><strong>Voice &amp; Gesture Commands</strong></summary>

**Triggers**
- **Wake word:** `"Hey Jarvis"` (offline)
- **Clap wake:** Double clap (`👏👏`) — ignores typing and speaker playback
- **Global hotkey:** `Ctrl+Alt+J` (wakes when idle; stops speaking mid-reply)
- **HUD bar:** Type directly in the bottom input box at any time

**Webcam Gestures** (toggle with the `🖐` HUD button or say `"gesture mode on"`)

| Gesture | Action |
|---|---|
| ✌️ Victory (hold 0.5s) | Wake and start listening |
| ✋ Open palm (hold 0.7s) | Media Play / Pause |
| 👉 / 👈 Wrist swipe | Next / Previous track |
| 👍 / 👎 Thumb up / down | Volume `+10%` / `-10%` (hold to repeat) |
| ✊ Closed fist | Interrupt &amp; stop speaking |

**Example Prompts**
- `"45 minute Physics session shuru karo"` / `"Quiz lo"` / `"Aaj ka plan kya hai?"`
- `"Maths me 3D Geometry ke 4 lectures baaki hain"`
- `"Calculator kholo aur 12 times 8 calculate karo"`
- `"Night protocol chalao"` / `"Screen pe ye error samjhao"`
- `"Screenshot phone pe bhejo"` / `"10 minute ka timer lagao"`

</details>

<details>
<summary><strong>Privacy &amp; Local Storage</strong></summary>

- **Everything personal stays on your disk:** Chat logs, facts, contacts, flashcards, study history, and screen-time metrics are stored only in `jarvis_memory.db` (SQLite WAL).
- **Camera privacy:** The webcam is off by default, starts only on explicit gesture-mode toggle, processes frames locally in memory, and shuts off automatically after 10 minutes without a hand in frame.
- **Safety confirmations:** Actions like closing apps, running `.exe`/`.bat` files, restarting/shutting down, or sending files outside `Documents/JARVIS` require explicit `yes/no` confirmation (`ASK_BEFORE_RISKY = True`).
- **Git safety:** `keys.env`, `*.db*`, `*.log`, `config_local.py`, `browser_profile/`, `models/`, and `sounds/` are excluded in `.gitignore`.

</details>

---

## License

MIT — see [LICENSE](LICENSE).
