# Abhi Photo Studio — Full-Stack Web Solution

A cinematic, dark-aesthetic photography platform with a public **Visitor Portal**,
an interactive **Rating system**, and a token-gated **Admin Operational Dashboard**.

This repository ships **two cooperating layers**:

1. **`/` (root)** — the production **React + Vite + Tailwind** frontend. Because it
   is served as a static SPA, it includes a faithful, fully-interactive simulated
   backend (`src/lib/api.ts`, persisted to `localStorage`) that mirrors the exact
   REST contract below. This makes the portal + dashboard work end-to-end in any
   static host with zero infrastructure.
2. **`/server`** — the production **Node.js / Express / Mongoose** API implementing
   the identical contract against MongoDB. Point the frontend at it by swapping the
   `api` calls for `fetch('/api/...')` (same shapes, drop-in).

---

## 1. Directory Schema (MVC separation)

```
abhi-photo-studio/
├── index.html                  # SPA shell (fonts, title)
├── src/                        # ── Frontend (View) ──
│   ├── App.tsx                 # Hash router: #/ portal · #admin dashboard
│   ├── lib/
│   │   ├── types.ts            # Shared domain contract (FE + BE parity)
│   │   └── api.ts              # Simulated REST backend (localStorage)
│   └── components/
│       ├── Portal.tsx          # Hero, filtered portfolio, booking, reviews
│       ├── Admin.tsx           # Login gate + dashboard (gallery/reviews/bookings)
│       ├── StarRating.tsx      # Hoverable 5-star widget (read + write modes)
│       └── Toast.tsx           # Global notification provider
│
└── server/                     # ── Backend (Express / Mongoose) ──
    ├── .env.example            # Environment manifest (see §3)
    ├── package.json
    └── src/
        ├── server.js           # App bootstrap, middleware, route mounting
        ├── seed.js             # Idempotent admin bootstrap
        ├── config/
        │   └── db.js           # Mongoose connection (Model layer infra)
        ├── models/             # ── Model ──
        │   ├── User.js         # Admin (bcrypt password hashing)
        │   ├── Gallery.js
        │   ├── Booking.js
        │   └── Review.js       # isApproved defaults false
        ├── controllers/        # ── Controller ──
        │   ├── authController.js
        │   ├── bookingController.js
        │   ├── galleryController.js
        │   └── reviewController.js
        ├── routes/             # ── View/Route binding ──
        │   ├── authRoutes.js
        │   ├── bookingRoutes.js
        │   ├── galleryRoutes.js
        │   └── reviewRoutes.js
        └── middleware/
            ├── auth.js         # JWT Bearer protection (admin-only)
            ├── upload.js       # multer multi-file storage routing
            └── error.js        # asyncHandler + central error handler
```

---

## 2. RESTful Endpoint Contract

| Method | Path                     | Access  | Purpose                                        |
|--------|--------------------------|---------|------------------------------------------------|
| POST   | `/api/auth/login`        | Public  | Admin credential authentication → JWT          |
| GET    | `/api/bookings`          | Admin   | Lookup all appointment slots                   |
| POST   | `/api/bookings`          | Public  | Customer booking intake (status=pending)       |
| PUT    | `/api/bookings/:id`      | Admin   | Update booking status                          |
| GET    | `/api/gallery`           | Public  | Fetch portfolio (optional `?category=`)        |
| POST   | `/api/gallery`           | Admin   | Multi-file upload (`multipart` `images[]`)     |
| DELETE | `/api/gallery/:id`       | Admin   | Remove an asset                                |
| POST   | `/api/reviews`           | Public  | Submit review — **forces `isApproved=false`**  |
| GET    | `/api/reviews/approved`  | Public  | Approved reviews feeding the public stream     |
| GET    | `/api/reviews`           | Admin   | Full moderation queue                          |
| PUT    | `/api/reviews/:id`       | Admin   | Approve / toggle visibility                    |
| DELETE | `/api/reviews/:id`       | Admin   | Delete a review                                |

---

## 3. Environment Manifest (`server/.env`)

```ini
NODE_ENV=development
PORT=5000
CLIENT_ORIGIN=http://localhost:5173

MONGO_URI=mongodb://127.0.0.1:27017/abhi_photo_studio

JWT_SECRET=replace-with-a-long-random-string
JWT_EXPIRES_IN=8h

ADMIN_USERNAME=admin
ADMIN_PASSWORD=studio123

UPLOAD_DIR=uploads
MAX_UPLOAD_MB=10
```

> An `.env.example` is provided — copy it to `.env` and fill real values.
> A SQLite/Sequelize swap only requires replacing `config/db.js` + the `models/*`
> schema definitions; controllers and routes remain unchanged.

---

## 4. Setup & Run

### Frontend (this repo root)
```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # → dist/
```

Open the site, click **Admin** (top-right) and sign in with the demo
credentials **`admin` / `studio123`**.

### Backend (`/server`)
```bash
cd server
cp .env.example .env       # then edit values
npm install
npm run dev                # http://localhost:5000  (seeds admin on boot)
```

---

## 5. Security Notes
- Admin routes are protected by a JWT Bearer middleware (`middleware/auth.js`);
  the simulated client mirrors this with a structured, expiring token.
- Review submissions are forced to `isApproved=false` server-side — client
  payloads cannot self-approve. Only approved records ever reach the public feed.
- Passwords are stored as bcrypt hashes (`User.createWithPassword`).
- Uploads are mimetype-filtered and size-limited via multer.
