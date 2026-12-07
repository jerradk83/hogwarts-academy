# Hogwarts Academy - Task Timers & Discord Launcher

A dedicated cooldown timer and event clock widget built specifically for the **Hogwarts Academy** Discord server game, with desktop and iPhone / mobile web support.

🌐 **Live GitHub Pages:**
- **Desktop Edition:** [https://jerradk83.github.io/hogwarts-academy/](https://jerradk83.github.io/hogwarts-academy/)
- **Mobile Edition:** [https://jerradk83.github.io/hogwarts-academy/mobile.html](https://jerradk83.github.io/hogwarts-academy/mobile.html)

---

## ⚡ Features & How It Works

1. **📚 Left-Hand Spellbook Tabs & Side Panel Workspace:**
   - **Left Sidebar Navigation:** Click any chapter tab on the left (**Activities**, **Daily**, **Creatures**, **Quidditch**, **Classroom**, **Riddle**, **Forest**, **Secret Quest**, **Event**, **Great Hall**) to open its tasks and timers in the main screen on the right.
   - **Live Tab Badges & Capture Tracker:** Each tab displays active running timers (`⏳`) and the sidebar pins a live **⏰ CAPTURE** CST countdown.
   - **Condensed 3-Column Grid Table & View Switcher:** Easily switch between **⊞ 3-Column Grid** and **☰ Compact Table** view right from the top control bar.

2. **⏰ CAPTURE TIME (CST Quarter-Hour Clock):**
   - Positioned in **Activities** (plus a live sidebar countdown across all tabs).
   - Accurately tracks **Central Standard Time (CST) - Chicago** (`America/Chicago`).
   - Counts down to every 15-minute mark of the hour (`:00`, `:15`, `:30`, `:45`, e.g., 1:00 PM, 1:15 PM, 1:30 PM, 1:45 PM).
   - At every quarter-hour strike, sounds a magical chime, triggers an alert popup, and displays a direct button to the **Capture** channel on Discord (Server: `1566057824159793233`, Channel: `1566456160368730213`).

3. **Organized Tabs & Channels (Server `1566057824159793233`):**
   - **⚡ Activities:** All current cooldown timers (`EXPLORE`, `WORK`, `PET TREAT`, `CAREER WORK`, `HARVEST MANDRAKE`, `BEAST TRAIN`, `BEAST FEED`, `QUIDDITCH`, `DIVINATION`, `RIDDLE`) + Capture Clock.
   - **☀️ Daily (`1566456138067738849`):** `/daily` (24h), `/quests` (24h), `/questclaim` (24h)
   - **🐉 Creatures (`1566456160368730213`):** `/beast feed` (6h), `/beast train` (4h)
   - **🧹 Quidditch (`1566456162906542130`):** `/quidditch` (5m)
   - **📚 Classroom (`1566456166177837126`):** `/lesson` (2m), `/runes` (4m), `/teach` (1h)
   - **🧩 Riddle (`1566456166177837126`):** `/riddle` (4m), `/hidden` (4m), `/divination` (4h)
   - **🌲 Forest (`1566456169814560918`):** `/explore location:Chamber of Secrets` (3m), `/harvest` (2h)
   - **🗝️ Secret Quest (`1566456171018190989`):** `/story` (5m), `/secret` (Instant / No Timer)
   - **🎉 Event (`1566456172150661170`):** `/event status`, `/event play`, `/boss attack` (Instant / No Timer)
   - **🏰 Great Hall (`1566456173505552414`):** `/work` (30m), `/career talent` (2h)

3. **🔥 Floo Network Real-Time Cross-Device Sync:**
   - Tap or click **🔥 Floo Sync** at the top of the page.
   - Enter the **same secret passphrase** (e.g. `hogwarts-jerrad-83`) on both your PC and your iPhone.
   - Starting, pausing, or resetting a timer on one device instantly updates the other in real time via secure, silent background sync!
   - Even when away or backgrounded, returning to the page automatically catches up with the latest timer status.

4. **Streamlined 1-Click "Copy & Open" Action:**
   - Each timer card and completion popup includes a **⚡ Copy & Open** button.
   - When clicked:
     1. Automatically copies the slash command (e.g. `/explore location:Chamber of Secrets`) to your clipboard.
     2. Immediately launches your installed Discord client and switches directly to the task channel.
     3. In Discord, simply hit `Ctrl+V` (or "Paste" on mobile) and `Enter` / Send.
   - **Manual Control Preserved:** The timer does **not** auto-start; it stays reset and ready until you manually click **▶️ Start**.

5. **Automatic Screen Alert & Sound Notification:**
   - When any cooldown finishes, an on-screen popup appears with quick action buttons.
   - A magical chime audio alert sounds using the browser's built-in Web Audio API.

---

## 📱 iPhone / Mobile Edition ([`mobile.html`](file:///c:/Users/jerra/Downloads/hogwarts-academy/mobile.html))

Specially crafted for iPhone and Safari:
- **Direct iOS Discord Launching:** Tapping **⚡ Copy & Open** copies the incantation to your iPhone clipboard and prompts iOS to open the native **Discord mobile app** directly in that channel.
- **Dedicated Mobile Capture Time Clock:** Always visible at the top with a CST countdown and 1-tap Discord jump button.
- **Large Touch Targets:** Thumb-friendly buttons with haptic vibration support.
- **Screen Wake Lock:** Includes a **🕯️ Keep Screen On** toggle so your iPhone doesn't sleep while waiting on timers.
- **Background Timer Sync:** Automatically catches up when switching back from Discord to Safari.
- **PWA (Add to Home Screen):** Tap Safari's **Share** button ➔ **Add to Home Screen** to run it as a full-screen standalone iPhone app.

---

## 🚀 How to Launch

### On Your PC:
- **Option 1:** Visit the live GitHub Pages link: [https://jerradk83.github.io/hogwarts-academy/](https://jerradk83.github.io/hogwarts-academy/)
- **Option 2:** Double-click [`index.html`](file:///c:/Users/jerra/Downloads/hogwarts-academy/index.html) or [`Launch-Widget.bat`](file:///c:/Users/jerra/Downloads/hogwarts-academy/Launch-Widget.bat) to run locally.

### On Your iPhone:
- **Option 1:** Open [https://jerradk83.github.io/hogwarts-academy/mobile.html](https://jerradk83.github.io/hogwarts-academy/mobile.html) in Safari and tap **Share ➔ Add to Home Screen**.
- **Option 2:** Double-click [`Host-For-iPhone.bat`](file:///c:/Users/jerra/Downloads/hogwarts-academy/Host-For-iPhone.bat) on your PC and navigate to the displayed local Wi-Fi URL.
