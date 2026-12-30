# 📱 Phone Tycoon Simulator

> **Build your smartphone manufacturing empire from a small workshop to a 140-city global tech giant.**

![World Map — 7 Continents & 140 Cities](showcase/world_map.jpg)

---

## 🌟 Overview

**Phone Tycoon Simulator** is a deep, cross-platform mobile business & industrial tycoon simulation built with **Flutter**, **Firebase**, and **Google Play Billing**. Players design and scale smartphone production lines across 25 device generations, manage raw material supply chains, negotiate live B2B dealer contracts and auctions, build high-tech Company Facilities, and expand a **Global Branch Network** spanning **7 continents, 28 countries, and 140 major cities**.

> 🔒 **Note:** This public repository serves as the project showcase and documentation. The full application source code is maintained in a separate private repository.

---

## ✨ Key Features

### 🌍 Global Branches (7 Continents · 28 Countries · 140 Cities)
- **3-Level Interactive Map Explorer:** Seamlessly zoom from the **World Map (7 Continents)** → **Continent Map (28 Countries)** → **Country Map (5 Major Cities / Research Bases per country)**.
- **Tier-Gated Progression & Dynamic Economy:** Cities scale from entry markets (`1.0x`) to Flagship VIP hubs (`5.0x` cost, `3.0x` hourly profit) with Lv.1 → Lv.5 upgrades (`1.65x` scaling), Lv.2 Manager slots (`+20%`), Lv.3 Franchise licensing (`+25%–40%`), and **Continent Dominance Bonuses (`+15%`)**.
- **Antarctica Research Bases:** Specialized polar research stations (`McMurdo`, `Amundsen-Scott`, `Palmer`, `Rothera`, `Esperanza`) that directly cool your Cloud Data Center and boost Golden Chip generation.

### 🏭 Company Facilities & Synergy Engine
Build and manage **6 upgradable industrial facilities** (Lv.1 → Lv.5) with live health/maintenance cycles, 2-hour **Overclock (`+30%`)**, and executive manager assignments:

| Facility | Role & Synergy |
| :--- | :--- |
| **Solar Power Plant** | Cuts factory power bills (`-10% → -45%`) & feeds Green Brand bonus in Europe/Australia |
| **Chip & Motherboard R&D Center** | Cuts BOM costs (`-6% → -25%`) & boosts Asia, Europe, and North America branches |
| **Recycling & Refurbishing Plant** | Cuts scrap/defect rates (`-15% → -60%`) & sells refurbished devices automatically |
| **Logistics & Distribution Hub** | Cuts shipping/customs (`-8% → -35%`) & lowers Global Branch country taxes |
| **Automated QA & Testing Campus** | Cuts warranty claims (`-12% → -50%`), boosts Franchise income (`up to +40%`) & Reputation |
| **Cloud Data Center & AI Farm** | Cuts infrastructure costs (`-10% → -40%`), generates Golden Chips, and synergizes with Antarctica bases |

<table>
  <tr>
    <td><img src="showcase/solar_plant.jpg" alt="Solar Power Plant" width="380"/></td>
    <td><img src="showcase/chip_rd_center.jpg" alt="Chip & Motherboard R&D Center" width="380"/></td>
  </tr>
  <tr>
    <td><img src="showcase/recycling_plant.jpg" alt="Recycling & Refurbishing Plant" width="380"/></td>
    <td><img src="showcase/branch_storefront.jpg" alt="Global Flagship Branch" width="380"/></td>
  </tr>
</table>

### ⚙️ Deep Manufacturing, Supply Chain & Corporate Finance
- **25 Smartphone Generations:** Dedicated production machines (`Mk.1 → Mk.5`), component fabrication, quality/defect simulation, and 1:1:1:1 phone-scaled raw material kits.
- **Supply Exchange & Logistics Fleet:** Dynamic commodity pricing, warehouse expansion, trucks/ships/cargo planes, live cargo tracking, and external B2B freight contracts.
- **Dealers, Live Auctions & Negotiation:** Recurring retail contracts, spot orders, real-time 60-second competitive auctions, and reputation-gated VIP Retail Networks.
- **Corporate Banking & Taxes:** Dynamic credit ratings (`D → AAA`), business loans, term deposits, VAT/ÖTV/Customs/Corporate/Payroll tax cycles, and unpaid payroll management.
- **Cloud Save, Global Leaderboards & 5 Languages:** Real-time Firebase Cloud Save with conflict resolution, Monthly & All-Time Leaderboards, server-verified Google Play Billing (consumables, non-consumables & subscriptions), and full localization in **Turkish, English, German, Spanish, and Portuguese**.

---

## 🛠️ Tech Stack

- **Client:** Flutter (Dart), Provider / Riverpod state management, Custom Canvas & Interactive Map Engine
- **Backend:** Firebase Auth (Google / Apple Sign-In), Cloud Firestore, Firebase Cloud Functions (Node.js 22 / TypeScript)
- **Monetization:** Server-verified Google Play Billing (`verifyPlayPurchase`, RTDN webhook, subscription sync) & Google AdMob (Interstitial & Rewarded)
- **Audio & Engagement:** Looping background soundtrack (`audioplayers`), multilingual scheduled local notifications, Daily Login Rewards, and Lucky Wheel

---

## 👤 Developer

Developed by **Alpi Studios (Fettah Alperen KIRCA)** ([@alperennkirca](https://github.com/alperennkirca))
