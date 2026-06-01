# Astro Lab — Little Rock Indian School, Brahmavar
## Setup Guide

---

## 1. Create a free Firebase project (5 minutes)

1. Go to https://console.firebase.google.com
2. Click **"Create a project"** → Name it `astrolab-lris` → Disable Google Analytics → Create
3. In the left sidebar → **Build** → **Realtime Database**
4. Click **"Create Database"** → Choose **Singapore** region → Start in **Test mode** → Enable
5. In the left sidebar → ⚙️ **Project Settings** → **Your apps** → Click **</>** (Web)
6. Register app name: `Astro Lab` → Copy the `firebaseConfig` object shown

---

## 2. Paste the config into both HTML files

Open `index.html` and `admin.html` in any text editor (Notepad, VS Code).

Find this block in both files:
```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_PROJECT.firebaseapp.com",
  ...
};
```

Replace it with your actual config from Firebase, e.g.:
```javascript
const firebaseConfig = {
  apiKey: "AIzaSyABC123...",
  authDomain: "astrolab-lris.firebaseapp.com",
  databaseURL: "https://astrolab-lris-default-rtdb.asia-southeast1.firebasedatabase.app",
  projectId: "astrolab-lris",
  storageBucket: "astrolab-lris.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

---

## 3. Deploy to Netlify (free, 2 minutes)

1. Go to https://netlify.com → Sign up free
2. Drag and drop the entire `astrolab3` folder onto the Netlify dashboard
3. You get a URL like `https://lris-astrolab.netlify.app`
4. (Optional) Go to **Site settings → Change site name** → set a nicer name
5. Share the URL with all teachers!

---

## 4. How it works

- **Teachers** visit the URL, see the live timetable, click any open slot to register
- **Registrations** are saved in Firebase and visible to everyone instantly
- **Admin page** (`/admin.html`) is PIN-protected — PIN is **7002**
- **Incharge teacher** tab lets you set the lab incharge visible to all
- **CSV export** available in admin dashboard

---

## 5. Schedule details

- Covers **July 2026 to February 2027**
- **Saturdays, Sundays** and **Indian national holidays** are excluded:
  - Jul 17: Muharram | Aug 15: Independence Day | Sep 25: Dussehra
  - Oct 2: Gandhi Jayanti | Oct 20-21: Diwali | Nov 4: Guru Nanak Jayanti
  - Nov 19: Eid-e-Milad | Dec 25: Christmas | Jan 14: Makar Sankranti
  - Jan 26: Republic Day | Feb 12: Maha Shivaratri
- **Classes**: 1A to 10H (80 sections total)
- **8 periods per day**

---

## 6. To change the Admin PIN

Open `js/admin.js` and change this line near the top:
```javascript
const ADMIN_PIN = '7002';
```

---

## Files

```
astrolab3/
├── index.html        Main timetable + registration site
├── admin.html        PIN-protected admin dashboard
├── img/school.png    School aerial photo (hero image)
├── css/
│   ├── style.css     Main styles
│   └── admin.css     Admin / PIN gate styles
└── js/
    ├── calendar.js   Holiday & date logic (Jul 2026–Feb 2027)
    ├── app.js        Timetable, registration, Firebase
    └── admin.js      PIN auth, stats, CSV export
```
