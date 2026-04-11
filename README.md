# ✈️ VOYAGE — AI Travel Planner

> An intelligent travel planning app powered by Claude AI with live web search. Enter your budget and interests to instantly generate a full itinerary with real flight prices, hotel recommendations, and a detailed day-by-day plan.

![VOYAGE Travel Planner](https://img.shields.io/badge/Powered%20by-Claude%20AI-c8a96e?style=flat-square&labelColor=120d08)
![React](https://img.shields.io/badge/React-18-61dafb?style=flat-square&logo=react&labelColor=120d08)

---

## ✨ Features

- 🔍 **Live web search** — Claude searches the web in real-time for current flight prices, hotel reviews, and attraction info
- 💰 **Budget breakdown** — Splits your budget across flights, hotel, food, activities, and transport
- 🗺️ **Day-by-day itinerary** — Timed activities tailored to your interests
- 🏨 **Hotel recommendations** — With star ratings, reviews, and price per night
- ✈️ **Flight options** — Real airline routes and estimated prices
- ⭐ **Top attractions** — Matched to your chosen interests
- 📌 **Insider tips** — Practical travel advice for your destination
- 🌍 **Multi-currency support** — USD, EUR, GBP, ZMW, KES, NGN, ZAR

---

## 🚀 Getting Started

### Prerequisites

- Node.js 16+
- An [Anthropic API key](https://console.anthropic.com/)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/voyage-travel-planner.git
cd voyage-travel-planner

# 2. Install dependencies
npm install

# 3. Set up your API key
cp .env.example .env.local
# Then edit .env.local and add your key:
# REACT_APP_ANTHROPIC_API_KEY=sk-ant-...

# 4. Start the development server
npm start
```

Open [http://localhost:3000](http://localhost:3000) to view the app.

---

## 🔑 API Key Setup

1. Visit [console.anthropic.com](https://console.anthropic.com/) and create an account
2. Generate an API key
3. Copy `.env.example` to `.env.local`
4. Paste your key as `REACT_APP_ANTHROPIC_API_KEY`

> ⚠️ **Security Note**: This app currently calls the Anthropic API directly from the browser. This is fine for local development and demos, but **for production use** you should move the API call to a backend server (Express, Next.js API routes, etc.) to protect your API key.

---

## 🏗️ Project Structure

```
voyage-travel-planner/
├── public/
│   └── index.html
├── src/
│   ├── App.jsx          # Main application component
│   ├── App.css          # All styles
│   └── index.js         # React entry point
├── .env.example         # Environment variable template
├── .gitignore
├── package.json
└── README.md
```

---

## 🛠️ Built With

- **[React 18](https://react.dev/)** — UI framework
- **[Claude claude-sonnet-4-20250514](https://www.anthropic.com/claude)** — AI model with web search
- **[Anthropic API](https://docs.anthropic.com/)** — AI backend with `web_search_20250305` tool
- **Google Fonts** — Playfair Display + Cormorant Garamond

---

## 📦 Building for Production

```bash
npm run build
```

This creates an optimized build in the `build/` folder. Deploy to any static host (Vercel, Netlify, GitHub Pages, etc.).

> Remember to set `REACT_APP_ANTHROPIC_API_KEY` as an environment variable in your hosting platform.

---

## 🤝 Contributing

Pull requests are welcome! For major changes, please open an issue first.

---

## 📄 License

MIT — feel free to use, modify, and distribute.
