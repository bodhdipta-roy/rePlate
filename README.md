# ♻️ RePlate

> **Don't Waste. RePlate.**
> *Connecting surplus food with communities in need through smart logistics.*

![Project Status](https://img.shields.io/badge/Status-In%20Development-yellow?style=flat-square)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=spring&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)

## 📖 Overview
**RePlate** is a full-stack hyperlocal logistics platform designed to tackle food waste. It serves as a real-time bridge between food donors (restaurants, grocery stores) and receivers (NGOs, food banks).

Unlike standard directory apps, RePlate uses **geo-location algorithms** and **automated shelf-life tracking** to ensure that food is rescued efficiently and safely before it expires.

## ✨ Key Features (MVP)
* **👥 Dual-Role Architecture:** Secure portals for **Donors** (inventory management) and **NGOs** (discovery & claiming).
* **🗺️ Live Hunger Map:** Interactive visualization using **Leaflet.js** to show available food pins in the user's vicinity.
* **⏳ Smart Expiration Engine:** Automated background processes (Spring Scheduler) that monitor food "Time-to-Live" (TTL) and auto-archive expired listings.
* **📍 Proximity Sorting:** Custom algorithms to rank donation listings based on distance using Haversine logic.

## 🛠️ Tech Stack

### Backend (The Core)
* **Language:** Java 17+
* **Framework:** Spring Boot 3.x
* **Database:** MySQL / PostgreSQL
* **Security:** Spring Security & JWT (Stateless Auth)
* **Utilities:** Lombok, Maven

### Frontend (The Interface)
* **Framework:** React.js
* **State Management:** React Hooks & Context API
* **Mapping:** React-Leaflet
* **Styling:** CSS Modules / Tailwind (Optional)

## 🚀 Roadmap & Future Additions
RePlate is designed for scalability. The following features are in the development pipeline:

- [ ] **Gamification & Leaderboards:** A "Green Score" system to incentivize frequent donors.
- [ ] **Real-time Notifications:** WebSocket integration to alert NGOs immediately when hot meals are posted nearby.
- [ ] **Volunteer Logistics Layer:** A third user role for "Runners" who transport food between locations.
- [ ] **AI-Driven Insights:** Predictive analytics to forecast waste trends based on historical data.
- [ ] **Mobile App:** React Native adaptation for on-the-go access.

## ⚙️ Local Setup

**Prerequisites:**
* Java JDK 17+
* Node.js & npm
* MySQL Server

**1. Clone the Repository**
```bash
git clone [https://github.com/your-username/RePlate.git](https://github.com/your-username/RePlate.git)
