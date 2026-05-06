# ⚡ ElectroSense — Live Electricity Tracker

A real-time electricity monitoring dashboard that reads live sensor data from Firebase Realtime Database and visualizes it with a sleek industrial HUD interface.

---

## 📋 Features

- **Live data** — Subscribes to Firebase with `onValue()` so the dashboard updates instantly when new sensor data arrives
- **6 live metrics** — Voltage, Current, Power, Frequency, Power Factor, Energy
- **Live trend chart** — Plots the last 20 readings for any selected metric
- **Reading log table** — Latest readings with timestamps
- **Session stats** — Min/max/count tracked for the session
- **GitHub Pages deployment** — One workflow file, auto-deploys on push

---

## 🔧 Setup Instructions

### Step 1 — Firebase Setup

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create or open your project
3. Click **Realtime Database** → **Create database** (choose a region)
4. Set rules to allow reading (for testing):
   ```json
   {
     "rules": {
       ".read": true,
       ".write": false
     }
   }
   ```
5. Go to **Project Settings → Your apps → Web app → Config** and copy your credentials

### Step 2 — Add Your Firebase Credentials

Open `index.html` and find this section near the bottom:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  databaseURL: "https://YOUR_PROJECT_ID-default-rtdb.firebaseio.com",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.appspot.com",
  messagingSenderId: "YOUR_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

Replace every `YOUR_...` value with your actual Firebase config.

### Step 3 — Set Your Database Path

If your sensor data is stored at a nested path (e.g. `/sensor/live`), update this line:

```javascript
const DATA_PATH = "/";   // change to "sensor/live" if needed
```

### Step 4 — Expected Database Structure

Your Firebase Realtime Database node should look like this:

```
/ (or your custom path)
├── current:   0.123
├── energy:    0.0045
├── frequency: 50.00
├── pf:        0.985
├── power:     28.5
└── voltage:   230.1
```

Your IoT device (ESP8266 / ESP32 / Arduino) should write to these keys continuously.

---

## 🚀 Deploy to GitHub Pages

### Step 1 — Create a GitHub Repository

```bash
git init
git add .
git commit -m "Initial commit - ElectroSense dashboard"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

### Step 2 — Enable GitHub Pages

1. Go to your GitHub repo → **Settings → Pages**
2. Under **Source**, select **GitHub Actions**
3. The workflow in `.github/workflows/deploy.yml` will auto-run

### Step 3 — Access Your Dashboard

After the workflow completes (~1 min), your site will be live at:
```
https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/
```

---

## 🛠 Customization

| Variable | Location | Purpose |
|---|---|---|
| `DATA_PATH` | `index.html` | Firebase DB path to your sensor node |
| `LIMITS` | `index.html` | Max values for progress bars (adjust to your sensor range) |
| `MAX_HISTORY` | `index.html` | Number of readings kept in session log |
| `firebaseConfig` | `index.html` | Your Firebase project credentials |

---

## 📦 Tech Stack

- **Firebase Realtime Database** (v10 modular SDK via CDN)
- **Vanilla HTML/CSS/JS** — zero build step required
- **GitHub Actions** → **GitHub Pages** for deployment
- **Google Fonts** — Orbitron · Share Tech Mono · Rajdhani

---

## 🔐 Security Note

For production use, add Firebase Authentication and tighten your database rules so only authenticated users can read data. Never expose write access publicly.
