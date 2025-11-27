# MadAsGalaxyClock ⏱️✨

A futuristic **Tkinter** desktop clock inspired by an **Arc Reactor / sci-fi HUD**.

MadAsGalaxyClock is a fully animated **analog + digital clock** with:

- Galaxy-style background and drifting stars  
- Rotating **month / date / weekday rings**  
- Smooth, inertia-based ring rotation with mouse drag  
- Real-time analog hands with buttery-smooth second hand  
- Custom title bar, close button, and footer  
- Subtle glow / pulse animations in the center “reactor”  
- Optional tick sound and cute beeps when rings are rotated  

---

## ✨ Features

- 🕒 **Analog clock**
  - Hour, minute and smooth second hand
  - Red seconds arc and orbiting seconds dot

- 📅 **Rotating calendar rings**
  - Outer ring: **Months**
  - Middle ring: **Dates (1–31)**
  - Inner ring: **Weekdays (Mon–Sun)**
  - Current month/date/day is **auto-aligned at 12 o’clock**, highlighted, larger and bolder

- 🌀 **Inertia & Drag**
  - Drag any ring with **left mouse button**:
    - Month band (outer)
    - Date band (middle)
    - Weekday band (inner)
  - Rings **follow momentum** for a while, then gently **auto-snap back** to correct real-time position
  - Each ring plays a different **“cute” beep** when rotated (if sound is available)

- 🌌 **Galaxy background**
  - Multiple glow layers behind the clock
  - Random stars drifting slowly for a spacey, hologram feel

- 💠 **Arc Reactor Core**
  - Pulsing layered glow in the center
  - Animated halo and HUD ring with flickering color

- 🎧 **Tick Sound (optional)**
  - Optional per-second tick
  - Toggle via **“Tick sound”** checkbox

- 🖥️ **Custom Window UI**
  - No OS title bar (using `overrideredirect(True)`)
  - Custom top bar with title: **MadAsGalaxyClock**
  - Custom ❌ close button (top right)
  - Window is **draggable** by grabbing the title bar
  - Footer with **“Developed by Ashish Kumar”** — clickable  
    - Opens an **About** popup with developer info

---

## 🛠️ Tech Stack

- **Language**: Python
- **GUI**: Tkinter (standard library)
- **Modules used**:
  - `tkinter`
  - `math`
  - `random`
  - `datetime`
  - `winsound` (optional, Windows-only for tick & beeps)

---

## ▶️ How to Run

```bash
# 1. Clone the repository
git clone https://github.com/your-username/MadAsGalaxyClock.git
cd MadAsGalaxyClock

# 2. Run with Python
python MadAsGalaxyClock.py
