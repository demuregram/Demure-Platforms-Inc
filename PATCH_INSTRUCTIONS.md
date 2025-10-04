# TwitMonetize + Reels (Mock USD Wallet + Ads + Subscriptions + Reels)

This overlay adds **Reels (vertical short video)** with ad revenue sharing, plus the TwitMonetize base (wallets, tips, subs, unlocks, admin ads).

## Merge
Copy the `src/` and `public/` folders into your Next.js project root (Pages Router). The UI uses Tailwind, SWR, Headless UI, toast.

## Run
```bash
npm run dev   # or use a -p 3000 dev script if port 80 is blocked
```
Open:
- `/dashboard` — user wallet & quick actions
- `/reels` — reels feed (ad-monetized)
- `/reels/upload` — create a reel (URL-based in mock)
- `/admin` — monetization & ad settings

## Demo users (seeded)
`u_demo` (default), `u_bella`, `u_tech`, `u_luxe`, `u_viewer`  
Change with `.env.local`:
```
NEXT_PUBLIC_DEMO_USER_ID=u_viewer
```

## How Reels earn
- **Ads:** pre/mid/end-roll impressions logged by `<AdVideo/>` credit creator wallets via CPM model (creator share default 70%).
- **Unlocks:** set `premiumPriceCents` when creating the reel; viewers can pay to unlock (platform cut applies).
- **Tips:** viewers can send tips on each reel.

## Production notes
- Replace mock data provider with Firestore + Stripe/PayPal in Cloud Functions for real money flows and uploads (Firebase Storage).
- For paywalls, verify unlock/subscription server-side and secure media URLs (signed URLs).
