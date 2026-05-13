# Nivedha IT — Management System

Full-stack coaching center management system with WhatsApp Bot simulator.

## Features
- Dashboard with live stats
- WhatsApp Bot (automated replies in English)
- Fee Management with bulk reminders
- Enquiry Tracker with Add / Edit / Delete / Search / Filter
- Student Management with Add / Edit / Delete / Search
- Batch Schedule with Add / Edit / Delete / Search
- Staff Management with Add / Edit / Delete / Search
- All lists sorted newest-first by date

## Run Locally
```bash
npm install
node server.js
# Open http://localhost:3000
```

## Deploy FREE on Render.com (5 minutes)

1. Go to https://github.com → Create new repository "nivedha-it"
2. Upload ALL files from this ZIP (keep folder structure)
3. Go to https://render.com → New → Web Service
4. Connect your GitHub repo
5. Settings:
   - Build Command: `npm install`
   - Start Command: `node server.js`
6. Click Deploy!

Live URL: https://nivedha-it.onrender.com

## Folder Structure
```
nivedha-it/
├── server.js          ← Backend (Node.js + Express)
├── package.json
├── render.yaml        ← Render deploy config
├── data/
│   └── db.json        ← Database (JSON file)
└── public/
    └── index.html     ← Frontend (entire UI)
```
