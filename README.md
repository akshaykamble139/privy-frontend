# Privy Frontend

Privy is a secure, privacy-focused chat application.  
All messages are encrypted on the client before being sent to the server.  
This repository contains the React-based user interface for the Privy project.

## 🚀 Project Purpose

Privy aims to provide a fast and intuitive chat experience while ensuring complete privacy.  
The frontend handles:
- User interface and navigation
- Local key handling (E2EE in later phases)
- Chat screens and messaging UI
- Device and profile settings UI

The backend never receives plaintext messages — encryption happens in the browser.

---

## 🛠 Tech Stack

| Technology | Purpose |
|----------|--------|
| React + Vite | Frontend framework & bundler |
| TypeScript | Type-safe development |
| Tailwind CSS | Styling & responsive UI |
| React Router | Client-side routing |
| WebSockets (future) | Real-time messaging |
| Crypto APIs / libs (future) | End-to-end encryption |

---

## 📦 Features (Current Phase)

- Project setup
- Routing structure
- Placeholder screens:
  - Login
  - Register
  - Chats
  - Chat Window
  - Settings
  - Devices

> Next phases will add actual chat UI, WebSockets, and encryption logic.

---

## ▶️ Running the Frontend Locally

### Prerequisites
- Node.js 18+
- npm or yarn

### Install dependencies
```
npm install
```

Start development server
```
npm run dev
```
