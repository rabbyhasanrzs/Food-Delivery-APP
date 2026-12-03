# RabbY — Food Delivery App

Native Android food-delivery app built in **Java 11** with **XML layouts** — a university
Mobile App Development course project (lab final).

> **Status:** lab-final build, on branch `feature/phase-1-foundation`.
> The branch is under review via Pull Request; `main` is untouched.
> Prices below are **DEMO values only** — final prices are pending and must not be
> treated as real menu prices.

## What it does

- **Splash** → routes to Home when signed in, otherwise to Signup/Login
- **Signup / Login** — local accounts only, stored in SQLite; login is remembered
  (SharedPreferences). Social icons on Signup are display-only: tapping one shows
  "Social login is not available in this demo".
- **Home** — burger list in a 2-column grid, search, favourites, category chips
  (All / Combos / Sliders / Classic)
- **Product Details** — portion stepper (1–10), spicy slider (Mild / Medium / Hot),
  with live price updates
- **Checkout & Payment** — direct checkout, **no separate Cart screen**.
  Total = subtotal + tax (5%, rounded) + delivery fee (৳30). Payment is demo only
  (Cash on Delivery or Demo Card) — no real payment is processed.
- **Order Success** — order number and total, then back to Home

Deliberately deferred until after the final: User Profile, Order History,
toppings/sides beyond the current customisation.

## Tech

- Java 11, XML layouts, Material Design, red-and-white RabbY theme
- **SQLite** (`rabby.db`) — `users`, `foods`, `orders` tables; no backend, no Firebase
  on this branch
- **RecyclerView** + `FoodAdapter`, **Intents** between screens,
  **SharedPreferences** (`SessionManager`) for the remembered login
- Currency is **Bangladeshi Taka (৳) only, integer Taka** — never USD, never float

## Demo menu (DEMO prices, not final)

| Item | Price |
| --- | --- |
| Cheeseburger | ৳350 |
| Veggie Burger | ৳300 |
| Chicken Burger | ৳320 |
| Fried Chicken Burger | ৳340 |

Example: 2 × Chicken Burger ৳320 = ৳640 + tax ৳32 + delivery ৳30 = **৳702**.

## How to run

1. Check out `feature/phase-1-foundation` and pull.
2. Open the project in **Android Studio**.
3. Sync Gradle, then **Run** on a phone or emulator.
4. Register a local account (password 6+ characters), then order.

## Firebase note

Real-time order tracking and a dynamic menu via Firestore live on the **separate**
branch `feature/firebase-tracking` — not on this branch, so the lab-final build
stays untouched. That branch needs `google-services.json` in `app/` and a build
in Android Studio; see its Pull Request for details.

## Project structure

```
app/src/main/java/com/example/fooddelivery/
├── SplashActivity.java        Launcher; routes on login state
├── SignupActivity.java        Registration (local only)
├── LoginActivity.java         Local login
├── HomeActivity.java          Burger grid, search, favourites
├── ProductDetailActivity.java Quantity, spicy, customisation
├── PaymentActivity.java       Demo payment, order total
├── FoodAdapter.java           RecyclerView adapter (the "waiter")
├── Food.java                  Food model
├── DatabaseHelper.java        SQLite: users / foods / orders
└── SessionManager.java        Remembered login (SharedPreferences)
```

## Author

MD RABBY HASAN ([@rabbyhasanrzs](https://github.com/rabbyhasanrzs)) —
CSE student, Dhaka International University.
Portfolio: https://personal-branding-livid.vercel.app/
