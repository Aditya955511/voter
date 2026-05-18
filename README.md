# 🗳️ VoterAssist — Indian Voter Education & Assistance Platform

An interactive, AI-powered voter education platform built specifically for Indian citizens. It guides users through the complete Indian election process, provides voting assistance, and offers multilingual support — all deployed as a fast static site on Netlify.

---

## 🌐 Live Demo

> **Frontend (Netlify):** https://electionhelp.netlify.app/*

---

## 📸 Features Overview

| Feature | Description |
|---|---|
| 🏠 **Home Page** | Introduction to the platform with quick navigation |
| 📚 **About Elections** | Explanation of the Indian election system with ECI links |
| 🗳️ **Voting Guide** | Eligibility checker, voting day guidance, pictured booth walkthrough |
| 🪪 **Voter ID Assistance** | Step-by-step Form 6 registration guide with document checklist |
| 🇮🇳 **National Elections** | Full Lok Sabha process from nomination to PM appointment |
| 🏛️ **State Elections** | Vidhan Sabha process from nomination to Chief Minister appointment |
| 🏘️ **Local Body Elections** | Panchayat & Municipality process at grassroots level |
| 🤖 **Smart Assistant** | Decision tree chatbot + FAQ accordion + ECI 1950 helpline |
| 🌐 **Language Switcher** | 9 Indian languages via Google Translate (custom UI, no branding) |

---

## 🧠 Smart Assistant (No API Required)

The floating **Voter Assistant** widget in the bottom-right corner provides guided help without any backend or API key:

### 🔀 Decision Tree Guide
Navigate through 5 main topic flows:
- 📋 **Voter Registration** — How to register, required documents, check status
- 🗳️ **Voting Day Help** — Find polling booth, what to carry, EVM/VVPAT guide
- 🪪 **Voter ID Issues** — New application, corrections, lost EPIC card
- 📚 **Election Information** — Types of elections, how PM is elected, Model Code of Conduct
- 📞 **ECI Helpline** — Tap-to-call 1950 button

### ❓ FAQ Accordion
6 common voter questions with animated expandable answers.

### 📞 ECI Helpline 1950
- Tap-to-call **1950** button always visible in the widget footer
- Instant call from any mobile device

---

## 🌍 Language Support

The platform supports **9 Indian languages** via a custom language switcher in the navbar:

| Language | Native Script |
|---|---|
| English | English |
| Hindi | हिन्दी |
| Bengali | বাংলা |
| Tamil | தமிழ் |
| Telugu | తెలుగు |
| Marathi | मराठी |
| Gujarati | ગુજરાતી |
| Kannada | ಕನ್ನಡ |
| Punjabi | ਪੰਜਾਬੀ |

---

## 🗂️ Project Structure

```
election/
├── frontend/               # Next.js 15 App (Deployed on Netlify)
│   ├── src/
│   │   ├── app/
│   │   │   ├── page.tsx              # Home Page
│   │   │   ├── about/page.tsx        # About Indian Elections
│   │   │   ├── voting-guide/page.tsx # Voting Guide + Pictured Walkthrough
│   │   │   ├── voter-id/page.tsx     # Voter ID Assistance
│   │   │   └── elections/
│   │   │       ├── national/page.tsx # Lok Sabha + PM Appointment
│   │   │       ├── state/page.tsx    # Vidhan Sabha + CM Appointment
│   │   │       └── local/page.tsx    # Panchayat & Municipality
│   │   ├── components/
│   │   │   ├── SmartAssistant.tsx    # Decision Tree + FAQ + Helpline widget
│   │   │   └── LanguageSwitcher.tsx  # 9-language custom dropdown
│   │   └── app/globals.css           # Global styles + Google Translate overrides
│   ├── public/
│   │   ├── queue_at_polling_booth.png
│   │   ├── polling_officer.png
│   │   └── evm_machine.png
│   ├── next.config.ts                # output: 'export' for Netlify static deploy
│   └── package.json
├── backend/                # Express.js API (optional, for local development)
│   ├── server.js
│   ├── routes/
│   │   ├── ai.js
│   │   └── election.js
│   ├── controllers/
│   │   └── chatController.js
│   ├── models/
│   │   ├── User.js
│   │   └── FAQ.js
│   └── package.json
├── netlify.toml            # Netlify build configuration
└── .gitignore
```

---

## 🛠️ Tech Stack

### Frontend
| Technology | Purpose |
|---|---|
| **Next.js 15** | React framework with App Router |
| **Tailwind CSS 4** | Utility-first styling |
| **Framer Motion** | Smooth animations |
| **Lucide React** | Icon library |
| **Google Translate API** | Multilingual support |

### Backend *(local only)*
| Technology | Purpose |
|---|---|
| **Node.js + Express** | REST API server |
| **Mongoose** | MongoDB ODM |
| **@google/genai** | Gemini 2.5 Flash AI |
| **dotenv** | Environment variable management |

---

## 🚀 Getting Started (Local Development)

### Prerequisites
- Node.js 18+
- npm

### 1. Clone the repository
```bash
git clone https://github.com/Aditya955511/voter.git
cd voter
```

### 2. Run the Frontend
```bash
cd frontend
npm install
npm run dev
```
Frontend runs at: **http://localhost:3000**

### 3. Run the Backend *(optional)*
```bash
cd backend
npm install
```

Create a `.env` file inside `backend/`:
```env
GEMINI_API_KEY=your_gemini_api_key_here
PORT=5000
```

Then start the server:
```bash
npm run dev
```
Backend runs at: **http://localhost:5000**

---

## 🌐 Deployment (Netlify)

This project is configured for **static export** on Netlify.

### `netlify.toml`
```toml
[build]
  base = "frontend"
  command = "npm run build"
  publish = "out"
```

### Steps
1. Push to GitHub
2. Connect the repo on [netlify.com](https://netlify.com)
3. Netlify will auto-detect the `netlify.toml` and deploy

> The frontend has **zero runtime server dependency** — it works fully as a static site.

---

## 🔗 Official ECI Links Used

| Resource | URL |
|---|---|
| Election Commission of India | https://eci.gov.in/ |
| Voters' Services Portal | https://voters.eci.gov.in/ |
| Electoral Roll Search | https://electoralsearch.eci.gov.in/ |
| ECI Voter Helpline | 1950 (Toll Free) |

---

## 📄 Pages & Routes

| Route | Page |
|---|---|
| `/` | Home |
| `/about` | About Indian Elections |
| `/voting-guide` | Voting Guide |
| `/voter-id` | Voter ID Assistance |
| `/elections/national` | National Elections (Lok Sabha) |
| `/elections/state` | State Elections (Vidhan Sabha) |
| `/elections/local` | Local Body Elections |

---

## 🙌 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you would like to change.

---

