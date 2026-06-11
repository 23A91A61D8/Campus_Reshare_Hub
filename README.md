
# 🎓 Campus ReShare Hub

### AI-Assisted Campus Lost & Found and Smart Student Marketplace Platform

[![Firebase](https://img.shields.io/badge/Backend-Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![HTML5](https://img.shields.io/badge/Frontend-HTML5%20%7C%20CSS3%20%7C%20JS-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![EmailJS](https://img.shields.io/badge/Notifications-EmailJS-0078D4?style=for-the-badge)](https://www.emailjs.com/)
[![AI Powered](https://img.shields.io/badge/AI-Smart%20Matching%20%7C%20Chatbot-8A2BE2?style=for-the-badge)](https://github.com/Akshatkeshri033/Cammpus-ReShare-Hub)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Problem Statement](#-problem-statement)
- [Solution](#-solution)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [System Architecture](#-system-architecture)
- [Core Workflow](#-core-workflow)
- [Modules](#-modules)
- [Database Structure](#-database-structure)
- [Future Enhancements](#-future-enhancements)
- [Getting Started](#-getting-started)
- [Contributing](#-contributing)
- [Author](#-author)

---

## 🧭 Overview

**Campus ReShare Hub** is a smart, campus-exclusive web application that solves two major student problems in one platform:

1. **Lost & Found Management** — Students can report lost items, upload found items, and receive AI-assisted match suggestions automatically.
2. **Academic Marketplace** — A trusted space for students to buy, sell, and wishlist second-hand academic products like books, calculators, gadgets, lab equipment, and cycles.

The platform integrates Firebase cloud services, real-time communication (chat, WhatsApp, calling), email notifications, and an AI chatbot assistant — creating a modern, end-to-end campus ecosystem.

---

## 🚨 Problem Statement

- Students frequently **lose important belongings** (ID cards, wallets, books, gadgets) inside campuses, and recovery methods are mostly manual and inefficient — limited to notice boards or informal social media posts.
- There is **no trusted platform** for students to buy or sell second-hand academic products within a verified campus environment.
- Public platforms like OLX or Facebook Marketplace **lack student verification**, campus-focused communication, and academic item categorization.

---

## 💡 Solution

Campus ReShare Hub provides a **centralized digital platform** where:

- Students report lost/found items and receive **AI-powered smart match suggestions** based on keyword overlap, category, location, and date.
- A **campus-exclusive marketplace** allows verified students to list, discover, wishlist, and purchase second-hand academic products safely.
- Built-in **communication tools** (real-time chat, WhatsApp integration, direct calling) eliminate dependency on third-party apps.
- An **AI chatbot assistant** guides students and admins across the platform for quick navigation and support.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🤖 AI Smart Matching | Keyword-overlap engine compares item categories, titles, descriptions, dates & locations to suggest matches |
| 🛒 Campus Marketplace | Upload, browse, and purchase second-hand academic products within campus |
| 💬 Real-time Chat | Instant buyer-seller and finder-owner communication |
| 📲 WhatsApp & Calling | Direct WhatsApp messaging and calling integration |
| 🧠 AI Chatbot Assistant | Dashboard chatbot for student and admin support |
| 🔔 Smart Notifications | Match alerts, product activity updates, and email notifications via EmailJS |
| ❤️ Wishlist Management | Save and track desired products in the marketplace |
| 🔐 Secure Authentication | Firebase-based login with role-based student and admin access |
| 📱 Responsive Design | Fully mobile-friendly and responsive interface |
| ☁️ Firebase Cloud | Real-time database, cloud storage, and hosting on Firebase |

---

## 🛠 Tech Stack

### Frontend
- HTML5, CSS3, JavaScript

### Backend & Cloud Services
- Firebase Realtime Database
- Firebase Authentication
- Firebase Hosting

### Notifications & Communication
- EmailJS
- WhatsApp Integration
- Direct Calling Features

### AI & Intelligence
- AI Chatbot Assistant (Microsoft Copilot assisted)
- Smart Keyword-Overlap Matching Logic

---

## 🏗 System Architecture

The platform follows a **layered cloud-based architecture**:

```
┌─────────────────────────────────────────┐
│              Student / Admin             │
│           (Browser Interface)           │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│           Frontend Layer                │
│       HTML5 + CSS3 + JavaScript         │
└────────────────┬────────────────────────┘
                 │
┌────────────────▼────────────────────────┐
│          Firebase Cloud Layer           │
│  Authentication │ Realtime DB │ Storage │
└────────┬────────┴──────┬────────────────┘
         │               │
┌────────▼──────┐  ┌─────▼──────────────┐
│  AI Matching  │  │   Communication    │
│    Engine     │  │  Chat / WA / Call  │
└───────────────┘  └────────────────────┘
         │
┌────────▼──────────────────────────────┐
│         Notification System           │
│     EmailJS + Match Alerts + Push     │
└───────────────────────────────────────┘
```

---

## 🔄 Core Workflow

```
1. User registers/logs in via Firebase Authentication
         ↓
2. User uploads a Lost or Found item report
         ↓
3. Firebase stores item data in real time
         ↓
4. AI smart matching engine compares item details
         ↓
5. Match suggestions are generated and displayed
         ↓
6. Notifications are sent to relevant users
         ↓
7. Users communicate via Chat, WhatsApp, or Call
         ↓
8. Marketplace users browse, wishlist, and buy products
         ↓
9. AI Chatbot assists users and admins throughout
```

---

## 📦 Modules

### 🔐 Authentication Module
- Login and logout functionality
- Firebase-based user verification
- Role-based access: Student & Admin

### 🔍 Lost & Found Module
- Upload lost/found item details (title, description, category, image, location)
- Real-time data storage via Firebase

### 🤖 AI Smart Matching Module
- Keyword overlap comparison across item fields
- Category and location-based matching
- Price suggestion and match confidence scoring

### 🛍 Marketplace Module
- Upload and manage academic products
- Category filtering and search
- Wishlist and campus-only access control

### 💬 Communication Module
- Real-time chat between matched users / buyers-sellers
- WhatsApp integration
- Direct calling support

### 🧠 AI Chatbot Assistant
- Embedded dashboard chatbot
- Navigational and query support for students and admins

### 🔔 Notification System
- Match alerts and product activity notifications
- Email notifications via EmailJS

### 🛡 Admin Dashboard
- Monitor item reports and marketplace listings
- Detect and flag suspicious activities
- Manage users, notifications, and match statistics

---

## 🗄 Database Structure

```
Firebase Realtime Database
│
├── users/
│   └── userId/
│       ├── name, email, contact
│       └── verificationStatus
│
├── lostItems/
│   └── itemId/
│       ├── title, description, category
│       ├── imageUrl, location, date
│       └── status (open / matched)
│
├── foundItems/
│   └── itemId/
│       ├── title, description, category
│       ├── imageUrl, location, date
│       └── matchStatus
│
├── marketplace/
│   └── productId/
│       ├── title, description, price
│       ├── category, imageUrl
│       └── sellerDetails, wishlistedBy[]
│
└── notifications/
    └── notificationId/
        ├── type (match / product / chat)
        ├── userId, message
        └── timestamp
```

---

## 🔮 Future Enhancements

- [ ] 🖼 AI Image Recognition for automatic item detection
- [ ] 📱 Mobile Application (Android & iOS)
- [ ] 📦 QR-Code based item tracking
- [ ] ⭐ Seller reputation and rating system
- [ ] 🌐 Multi-university platform support
- [ ] 🎙 Voice-based search functionality
- [ ] 📊 Advanced analytics dashboard for admins

---

## 🚀 Getting Started

### Prerequisites
- A modern web browser
- Internet connection (Firebase is cloud-hosted)
- Firebase project credentials

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/23A91A61D8/Campus_Reshare_Hub.git

# 2. Navigate into the project
cd Cammpus-ReShare-Hub

# 3. Open index.html in your browser
# OR serve locally using VS Code Live Server extension
```

### Firebase Configuration

Replace the Firebase config in your project with your own credentials:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  databaseURL: "YOUR_DATABASE_URL",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_STORAGE_BUCKET",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

---

## 🤝 Contributing

Contributions are welcome and appreciated!

```bash
# 1. Fork the repository
# 2. Create your feature branch
git checkout -b feature/YourFeatureName

# 3. Commit your changes
git commit -m "Add: YourFeatureName"

# 4. Push to the branch
git push origin feature/YourFeatureName

# 5. Open a Pull Request
```

---

