# দৈনিক হিসাব (Dainik Hisab)

![Dainik Hisab](app/src/main/res/mipmap-xxxhdpi/ic_launcher_round.webp)

**Smart Personal Finance, Daily Expense, Budget, Debt, Savings & Grocery Manager for Android**

---

## Overview

**দৈনিক হিসাব (Dainik Hisab)** is a bilingual (**Bengali & English**) personal finance mobile app built to help individuals, students, and households manage all of their daily money activities in one place—even completely offline, with automatic encrypted cloud sync when online.

---

## App Screenshots

| Daily Dashboard | Smart Bazar Studio | AI Bondhu Assistant | Monthly Overview |
| :---: | :---: | :---: | :---: |
| ![Daily Dashboard](docs/screenshots/01_dashboard.png) | ![Smart Bazar Studio](docs/screenshots/02_smart_bazar_studio.png) | ![AI Bondhu Assistant](docs/screenshots/03_ai_bondhu_agent.png) | ![Monthly Overview](docs/screenshots/04_monthly_overview.png) |

| Debts & Receivables | Savings Goals | Financial Calculator Suite | Sign In & Cloud Sync |
| :---: | :---: | :---: | :---: |
| ![Debts & Receivables](docs/screenshots/05_debts_tracker.png) | ![Savings Goals](docs/screenshots/06_savings_goals.png) | ![Financial Calculator Suite](docs/screenshots/07_calculator_suite.png) | ![Sign In & Cloud Sync](docs/screenshots/08_sign_in.png) |

---

## How the App Works

### 1. Sign In, Offline Access & Security
- **Account & Sync:** Sign in with your mobile number and password to sync your records across devices, or continue seamlessly offline without internet.
- **PIN & Biometric Lock:** Enable a 4-digit PIN and Fingerprint/Biometric lock from Settings so your financial data locks automatically whenever you leave the app.
- **Language & Theme:** Switch instantly between **Bengali** and **English**, and toggle **Light / Dark Mode** anytime.

### 2. Daily Dashboard, Wallets & Khats
- **Live Balance Summary:** The home screen shows your total balance, today's income and expenses, monthly budget status, and daily spending limit with alerts if you cross your target.
- **Wallets & Accounts:** Keep separate balances for **Cash, bKash, Nagad, Rocket, DBBL, BRAC**, or custom accounts, and transfer money between accounts whenever needed.
- **Khat (Budget Envelopes):** Divide your available money into specific Khats (such as *Groceries*, *House Rent*, *Transport*). When you log an expense under a Khat, it automatically deducts from that budget envelope while keeping your remaining unallocated balance clear.
- **Quick Entry & Receipts:** Tap **+ Add Transaction** to log income or expenses with category, payment method, and notes, and generate shareable digital money receipts.

### 3. Smart Bazar Studio (Grocery Planner)
- **Custom Lists & Budget Caps:** Create separate lists (like *Weekly Bazar*, *Monthly Groceries*, or *Event Shopping*) and set a spending limit for each list to track estimated vs. actual spending and savings.
- **Full Item Control:** Add items quickly via custom presets or detailed entry with quantity steppers (`-` / `+`), units (kg, gram, liter, dozen, packet, etc.), unit price calculation, priority tags (*Urgent / Normal*), pins, shop names, and notes.
- **In-Store Shopping Mode & Bulk Tools:** Search, filter by category, switch between list/grouped/pinned views, turn on **In-Store Mode** while shopping, long-press to bulk mark/move/delete items, paste WhatsApp/text lists to import items automatically, and log purchased items directly into your daily expenses or share formatted memos.

### 4. Debts & Receivables (`ধার-দেনা খাতা`)
- **Track Both Sides:** Record money others owe you (**To Receive**) and money you owe others (**To Pay**) along with due dates and notes.
- **Installments & Receipts:** Record partial payments over time, track remaining balances with progress bars, settle debts in one tap, and share clean debt receipts.

### 5. Savings Goals (`সঞ্চয় লক্ষ্য`)
- **Goal Tracking:** Create savings targets (such as *Emergency Fund*, *New Laptop*, or *Family Tour*) with target amounts.
- **Deposits & Withdrawals:** Add deposits or withdraw funds anytime with visual progress indicators and a complete history for every goal.

### 6. Monthly Overview & Financial Health
- **Monthly Breakdown:** Review total monthly income, expenses, net savings rate, daily average spending, and your highest-spend day.
- **Comparison & Health Score:** Compare current spending against the previous month, view projected end-of-month expenses, and check your 0–100 **Financial Discipline Score**.

### 7. Financial Calculator Suite
- **Smart Calculator:** Perform daily calculations with quick shortcuts (`50/30/20` budget split, rounding, `+15% VAT`, `+5% Tax`) and add any result directly as an income or expense.
- **Built-in Tools:** Includes searchable calculation history, a **Zakat Calculator**, a **Loan / EMI Calculator**, and a **Cash Notes Counter** to count physical currency notes.

### 8. AI Bondhu (Interactive Finance Assistant)
- **Ask Anything:** Chat in Bengali, English, or Banglish to check your balance, spending summaries, or get budgeting guidance.
- **Permission-Based Actions:** Ask AI Bondhu to add expenses, create bazar items, record debts, update savings, or adjust app appearance/widgets—every change waits for your explicit confirmation button before saving.
- **Voice & Visuals:** Supports voice conversations and image tools right inside the chat screen.

---

## Tech Stack

- **Platform:** Android (Min SDK 24 – Target SDK 36)
- **Language & UI:** Kotlin, Jetpack Compose, Material Design 3
- **Local Storage:** Room SQLite (Offline-first)
- **Cloud & Security:** Firebase Firestore Sync, Firebase Authentication, End-to-End AES-256-GCM Encryption, Android Biometric & PIN Lock
- **AI Capabilities:** Gemini API & Offline Financial Answer Engine

---

## Developer

- **Md. Yousuf** — B.Sc. in CSE, North South University
- **Email:** `md.yousuf01@northsouth.edu`
