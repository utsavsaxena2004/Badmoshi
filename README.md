# 🚙 BADMOSHI — Scorpio & Fortuner NH-44 Edition

[![Live Demo on Vercel](https://img.shields.io/badge/Live%20Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://badmoshi-azure.vercel.app/)
[![Three.js](https://img.shields.io/badge/Three.js-r128-000000?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org/)

## 📸 Screenshots

| Highway Cruise | Police Chase Challan |
| :---: | :---: |
| ![Badmoshi Highway Cruise](badmoshi-interface.png) | ![Badmoshi Challan](badmoshi-challan.png) |


A single-file 3D papercraft Indian highway driving simulator built with **Three.js (r128)**, **Web Audio API**, and the **iTunes Search API**. Cruise down an endless 4-lane one-way Indian expressway in a **Black Scorpio Classic S11** or **White Fortuner Legender**, race an AI **Hyundai Creta**, flash passing dippers to clear traffic, pay FASTag or smash through the NHAI Toll Naka, and download your itemized **Parivahan e-Challan PNG**.

## ✨ Features

### 🚘 Iconic Indian SUVs & Traffic
* **Black Scorpio Classic S11:** Recessed center hood scoop, 6-vertical chrome-slat grille, flared wheel arches, running boards, tall vertical D-pillar tower LED tail lamps, and 5-spoke alloys.
* **White Fortuner Legender:** Gloss-black floating roof, power-dome hood, split honeycomb grille with silver mustache trim, split L-shaped LED tail lamps, roof spoiler brake strip, and 6-spoke alloys.
* **Zero-Overlap Hinge-Spring Switcher:** Switch SUVs on the fly with a tactile papercraft pop-up animation.
* **One-Way Indian Traffic AI:** Hatchbacks, Sedans, MPVs, and `"HORN OK PLEASE"` All-India Permit highway trucks with spinning wheels, blinking indicators, and night-time headlight/taillight road pools.

### 🏁 Gameplay & Highway Events
* **One-Time 40s AI Hyundai Creta Race:** Automatically triggers after 30 seconds of normal cruising. Traffic density increases by **+40%**, the toll timer pauses, and a dual-tone Creta Facelift weaves naturally through traffic side-by-side before falling behind with highway banter (`"Are chalana to seekh le lala 😎"`).
* **1:30 NHAI Toll Plaza & Speed-Based FASTag:**
  * A 10-second advance warning and co-passenger popup (`"Bhai tod de naka, darte h kya? 😈🔥"`) appear ahead of the toll.
  * **Slow `<= 50 km/h`:** Seamless Auto-FASTag deduction (**₹120**) with green light and automatic barrier lift.
  * **Smash `> 50 km/h`:** Sends the red-and-white boom barriers flying and launches **2 Police PCR 112 Interceptors**.
* **PCR V-Block Standoff & Downloadable e-Challan PNG:**
  * The 2 PCR units overtake and box you in, prompting `"Gate kyu toda? License aur RC dikhao!"`
  * Choose **`📄 Yh lo (Show License)`** or **`😎 Nhi h`** → **`😎 Badmosh h jii`** (with bass drop + VIP horn).
  * Generates a **downloadable Parivahan e-Challan PNG** dynamically itemizing only the violations and utilities you actually used (Naka break, Z-Black tint, VIP Hooter, Pressure Horn, High-Beam Dipper, Overspeeding > 115 km/h, No License) along with your selected route and custom HSRP plate.

### 🌆 Atmosphere, Routes & Customization
* **3 Switchable Moods:** **☀️ Highway** (warm golden day), **🌧️ Monsoon** (falling rain streaks & overcast lighting), and **🌙 Party** (readable warm-indigo night with glowing streetlights, cat's-eye road studs, and illuminated skyscrapers).
* **5 City-to-City Routes:** Switch between `Chandigarh → Delhi (NH-44)`, `Agra → Noida (Yamuna Exp)`, `Jaipur → Delhi (NH-48)`, `Mumbai → Pune (Expressway)`, and `Ludhiana → Amritsar (NH-3)` — updating overhead NHAI gantries and e-Challan locations live.
* **Official White HSRP Plate Studio:** Customize your Indian RTO plate (`XX 00 XX 0000`) with the blue `IND` band, updating live on both front and rear bumpers.
* **3-Tier Indian Highway Surroundings:** 4 roadside tree species (Neem/Banyan, Eucalyptus/Safeda, Blooming Gulmohar, Ashoka), Punjabi Dhabas with fairy lights, Indian market shops with chajjas & blue rooftop Sintex water tanks, mid-rise apartments, and 10–20 story skyscrapers with blinking aviation beacons.

### 🎵 Auto-Playing Music & Procedural Audio
* **iTunes Search API + Desi Bass Fallback:** Batched playlist fetch cached in `localStorage` for 24 hours, live song search, auto-next progression, equalizer bars, and a built-in procedural Web Audio Desi Dhol/Bass groove if offline.
* **Procedural Foley:** Dual-tone VIP pressure horn, electronic VIP hooter, PCR sirens, FASTag beep, toll barrier smash, and cardstock pop-up flaps.

## 🎮 Controls

| Key / Input | Action |
| :--- | :--- |
| **`W` / `↑`** | Accelerate (up to 165 km/h) |
| **`S` / `↓`** | Brake / Slow down (triggers glowing brake lights & red asphalt pool) |
| **`A` / `D` or `←` / `→`** | Steer across 4 one-way lanes (with turn signals) |
| **`SHIFT`** | Flash Passing High-Beam Dipper (car ahead yields in 2.0s) |
| **`CAPS LOCK`** | Dual-tone Indian VIP Pressure Horn (0.6s blast) |
| **`TAB`** | Toggle VIP Hooter & hidden Red/Blue front grille strobes |
| **`T`** | Cycle Window Tint (`Clear` → `Light` → `Z-Black Illegal`) |
| **`L`** | Toggle Headlights |
| **`C`** | Cycle Camera (`Chase` / `Hero` / `Wide`) |
| **`M`** | Mute / Unmute Audio |

## 🚀 Running Locally & Deployment

This project is a **zero-build, single-file web application** (`index.html`), deployed live on Vercel at **[badmoshi-azure.vercel.app](https://badmoshi-azure.vercel.app/)**.

### Run Locally

> **Tip:** Open via a local HTTP server in **Chrome, Edge, or Brave** (avoid IDE built-in Simple Browser webviews, which often block `.m4a` iTunes audio playback).

```bash
# Option 1: Using npx serve
npx serve .

# Option 2: Using Python
python -m http.server 5500
```

Then open `http://localhost:3000` (or `http://localhost:5500`) in your browser.

### Deploy (1-Click Static Hosting)
* **Vercel / Netlify:** Drag and drop the folder containing `index.html`, or connect your GitHub repository with no build command required.
* **GitHub Pages:** Push `index.html` to your `main` branch and enable **Settings → Pages → Deploy from branch (`main` / `root`)**.

## 🛠️ Tech Stack
* **3D Engine:** [Three.js r128](https://threejs.org/)
* **Audio:** Web Audio API + iTunes Search API
* **Styling & UI:** Vanilla CSS3 (Dark Glassmorphism), Google Fonts (`Inter` & `JetBrains Mono`)

## 👨‍💻 Author

**Utsav Saxena**
* **LinkedIn:** [linkedin.com/in/utsavsaxena2004](https://linkedin.com/in/utsavsaxena2004)
* **GitHub:** [github.com/utsavsaxena2004](https://github.com/utsavsaxena2004)
* **LeetCode:** [leetcode.com/u/utsavsaxena2004](https://leetcode.com/u/utsavsaxena2004)
