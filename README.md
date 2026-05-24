# Nuristani Bot

A professional, secure, production-ready AI Crypto Trading Bot platform built with Next.js 14, TypeScript, Tailwind CSS, Prisma (PostgreSQL), Redis, Framer Motion, Zustand & full Binance integration.

## Features
- Mobile-friendly dark dashboard UI (neon green & purple)
- Binance Futures: live market, trading, account mgmt
- Realtime AI signals via Groq API
- Demo and Real trading logic (multi-leverage)
- Advanced charts (candles, indicators)
- Telegram alerts integration
- Advanced Risk Management & PnL tracking
- Secure: all secrets via `.env`, AES-256 encrypted, rate-limited backends

## Tech Stack
- **Frontend:** Next.js 14 App Router (TypeScript, Framer Motion, Zustand, Tailwind CSS)
- **Backend:** Next.js API, Node.js, Prisma, Redis
- **Database:** PostgreSQL
- **Charting:** TradingView Lightweight Charts or Recharts
- **AI:** Groq API
- **Exchange:** Binance REST/WebSocket
- **Messaging:** Telegram Bot API

## Structure
```text
src/
  app/
  components/
  lib/
  store/
  workers/
  types/
prisma/
.env.example
```

## Security Warning
**Never commit or expose your real API keys (Binance, Groq, Telegram)** in code, commit history, or the frontend!
All connection secrets must be stored in `.env` only.

**If you accidentally committed sensitive info:**
- Immediately revoke/delete all API keys/tokens (Binance, Groq, Telegram)
- Regenerate new keys
- Remove all traces from code and repo history

---

# مستندات پروژه
این مخزن شامل پیاده‌سازی کامل "پلتفرم فوق‌حرفه‌ای بات تریدینگ کریپتو مبتنی بر هوش مصنوعی نورستانی بوت" با تکنولوژی زیر است:
- Next.js 14 + TypeScript + Tailwind + Framer Motion + Zustand
- Prisma + PostgreSQL + Redis
- Binance REST + WebSocket
- Groq API
- Telegram Bot

## هشدار امنیتی
هیچگاه کلیدها یا اطلاعات حساس را در کد قرار ندهید. تمام کلیدها فقط در فایل `.env` نگهداری و رمزنگاری شوند.

## شروع سریع
1. Clone
2. Copy `.env.example` to `.env` and insert your own API keys (never share real keys)
3. Install with `npm i`
4. `npx prisma generate && npx prisma migrate dev`
5. `npm run dev`

برای پیشنهاد ویژگی یا مشارکت، issue یا PR باز کنید.
