# AI-Powered Travel Ecosystem: Frontend

The web app of AI-Powered Travel Ecosystem, a full-stack travel platform where people discover tours, plan trips with an AI concierge, book and pay.

Backend: [ai-travel-ecosystem-backend](https://github.com/Mohamedzaiid/ai-travel-ecosystem-backend)

## What it does

- **AI travel concierge**: a chat window, also reachable from search, that helps travellers find a tour or shape a custom trip
- **Tour discovery**: destinations, categories, filters, search suggestions and similar tours
- **Interactive maps**: tour locations with React-Leaflet
- **Booking**: Stripe checkout and a page with the user's own bookings
- **Accounts**: sign up, log in, profile and a wishlist
- **Admin dashboard**: manage tours, users, bookings and reviews, with charts for the key numbers
- **Light and dark themes** and smooth page transitions

## Built with

| Area | Tools |
| --- | --- |
| Framework | Next.js 15 (App Router), React 19 |
| Styling | Tailwind CSS 4, Radix UI, Motion |
| Maps | React-Leaflet |
| Charts | Recharts |
| Data | Axios, Next.js route handlers in front of the backend API |

## Run it locally

```bash
git clone https://github.com/Mohamedzaiid/ai-travel-ecosystem-frontend.git
cd ai-travel-ecosystem-frontend
npm install
npm run dev
```

To use your own backend, create a `.env.local` file:

```env
NEXT_PUBLIC_BACKEND_URL=http://localhost:5000
NEXT_PUBLIC_API_URL=http://localhost:5000/api/v1
```

Next.js already uses port 3000, so set `PORT=5000` for the backend.

## Structure

```
app/(pages)/     Pages: tours, destinations, search, account, dashboard
app/api/         Route handlers that talk to the backend
app/components/  UI, chat, tours, dashboard and layout components
app/providers/   Auth, wishlist, data and theme state
lib/             API clients, animations and helpers
```

## Author

Mohamed Zaid, AI and Software Engineer
[GitHub](https://github.com/Mohamedzaiid) · [LinkedIn](https://www.linkedin.com/in/mohamed-zaid-7b52881b3/)
