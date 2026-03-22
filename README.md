# 💰 WealthWise India — Bharat ka Finance OS

A full-featured personal finance dashboard built with React + Recharts, designed for Indian users.

---

## 🚀 Quick Start

### Prerequisites
- [Node.js](https://nodejs.org) v18+ (download LTS)

### Run the app

```bash
# 1. Install dependencies
npm install

# 2. Start development server
npm run dev

# 3. Open in browser
# http://localhost:5173
```

---

## 🔐 Demo Login Credentials

| Role  | Email                    | Password    |
|-------|--------------------------|-------------|
| User  | arjun@email.com          | arjun123    |
| User  | priya@email.com          | priya123    |
| Admin | admin@wealthwise.in      | admin@123   |

---

## 📱 Features

### User Dashboard
- **Overview** — Net worth, income/expense summary, NIFTY50 mini chart
- **Analytics** — Budget vs actual spending, cash flow, tax-saving insights
- **Portfolio** — NSE/BSE stock holdings (RELIANCE, TCS, INFY, HDFC...)
- **Transactions** — Full CRUD — add, edit, delete UPI/NEFT/cash entries
- **Goals** — SIP targets, EMI goals, savings milestones with contributions
- **Profile** — Account details, PAN, city, plan info

### Admin Panel
- Platform overview with all users' financials
- Per-user export and bulk export of CSV reports

### Indian-specific
- ₹ currency with `en-IN` locale formatting (lakhs/crores)
- NSE/BSE stocks — RELIANCE, TCS, INFY, HDFC, WIPRO
- NIFTY 50 & SENSEX ticker
- Indian cities, PAN numbers, local utility bills
- Zomato, Swiggy, MSEDCL, BRTS transaction examples
- SIP/EMI goal labels

---

## 🛠 Tech Stack

| Tool       | Purpose                  |
|------------|--------------------------|
| React 18   | UI framework             |
| Vite 5     | Build tool & dev server  |
| Recharts   | Charts & data viz        |
| CSS-in-JS  | Styling (inline styles)  |

---

## 📁 Project Structure

```
wealthwise/
├── public/
│   └── favicon.svg
├── src/
│   ├── App.jsx       ← entire app (components, pages, data)
│   ├── main.jsx      ← React entry point
│   └── index.css     ← global reset
├── index.html
├── package.json
├── vite.config.js
└── README.md
```

---

## 📦 Build for Production

```bash
npm run build
# Output goes to /dist folder
```

---

Built with ❤️ for India 🇮🇳
