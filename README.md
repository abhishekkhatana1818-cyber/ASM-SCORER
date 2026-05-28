# 🏏 ASM — Abhi Sport Manager

A professional, mobile-first cricket scoring app that runs entirely in a single HTML file.  
Features live scoring, Firebase real-time sync, DLS calculator, scorecards (image & PDF), and match history.

---

## ✨ Features

- Live ball-by-ball scoring
- Real-time live match broadcasting (Firebase)
- DLS (Duckworth-Lewis-Stern) method calculator
- Man of the Match selection
- Scorecard export as image or PDF
- Match history (local storage)
- Community "All Records" board (Firebase)
- Player registry
- Coin toss helper
- Resume interrupted matches

---

## 🚀 Quick Start

### 1. Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/asm-cricket-scorer.git
cd asm-cricket-scorer
```

### 2. Set up Firebase

The **Live** and **All Records** features require a Firebase Realtime Database.

1. Go to [https://console.firebase.google.com](https://console.firebase.google.com)
2. Click **Add project** and follow the steps
3. In your project, go to **Build → Realtime Database → Create Database**
4. Choose a region and set rules to:
   ```json
   {
     "rules": {
       ".read": true,
       ".write": true
     }
   }
   ```
   *(For production, tighten these rules as needed)*
5. Go to **Project Settings → Your apps → Web** and register a new web app
6. Copy your Firebase config values

### 3. Add your Firebase config

Open `index.html` and find the `firebaseConfig` block (search for `YOUR_API_KEY`).  
Replace all placeholder values with your own:

```js
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
  databaseURL: "https://YOUR_PROJECT_ID-default-rtdb.REGION.firebasedatabase.app",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_PROJECT_ID.firebasestorage.app",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### 4. Deploy

Since ASM is a single HTML file, you can host it anywhere:

- **GitHub Pages**: Push to a repo, enable Pages under Settings → Pages → Deploy from branch
- **Netlify / Vercel**: Drag and drop the folder
- **Local**: Just open `index.html` directly in your browser

---

## 📁 File Structure

```
asm-cricket-scorer/
├── index.html      # The entire app — HTML, CSS, and JS in one file
├── README.md       # This file
├── .gitignore      # Prevents accidental credential commits
└── LICENSE         # MIT License — use freely, do not modify
```

---

## ⚠️ Important Notes

- **Do not commit your real Firebase credentials** to a public repo. The `.gitignore` is set up to help, but always double-check before pushing.
- The app works **offline** for local scoring. Firebase is only needed for Live and All Records features.
- All local match data is stored in the browser's `localStorage`.

---

## 📄 License

This project is licensed under the **MIT License** — you may use and deploy it freely, but **you may not modify, resell, or redistribute altered versions** of the source code. See [LICENSE](LICENSE) for full terms.

---

*Built with ❤️ for cricket lovers.*
