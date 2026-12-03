# TrendAura — Curated Thrift & Streetwear E-Commerce + Admin Platform

**Pre-Loved. Still Legendary.**
Dadri, Greater Noida, Delhi NCR · Instagram: `@trendsaura0011`

Built on a **100% Zero-Budget Stack**:
- **Frontend**: HTML5, CSS3, Vanilla JS (`public/`)
- **Backend**: Node.js + Express (`server/`)
- **Database, Auth & Image Storage**: Supabase Free Tier (`supabase/`)
- **Hosting**: Render Free Web Service + GitHub Free

---

## 1. Supabase Setup & Migration

### Option A: Fresh Database
1. Create a free project at [supabase.com](https://supabase.com).
2. Open **SQL Editor** and run `supabase/schema.sql`.
3. Optionally run `supabase/seed.sql` to populate sample curated thrift products across all 9 categories and sample coupons (`AURA10`, `THRIFT150`).

### Option B: Upgrading an Existing TrendAura Database (Preserves Existing Data)
1. Open **SQL Editor** and run `supabase/migrations/001_upgrade_trendaura.sql` first (adds new columns to `public.products` without dropping existing rows).
2. Then run `supabase/schema.sql` (uses `CREATE TABLE IF NOT EXISTS` and idempotent policy creation to add all 17 tables, RLS policies, `product-images` storage bucket policies, and transactional order RPCs).

### Creating Your First Admin Account
1. In Supabase Dashboard → **Authentication → Users → Add User**, create your admin user with Email & Password (mark Email Confirmed).
2. In **SQL Editor**, grant admin access in `public.admin_roles`:
   ```sql
   insert into public.admin_roles (user_id, email, role, is_active)
   select id, email, 'super_admin', true
   from auth.users
   where email = 'your-admin@email.com'
   on conflict (email) do update set is_active = true;
   ```
3. Also set `ADMIN_EMAIL=your-admin@email.com` in your `.env` / Render environment variables.

### Storage Bucket (`product-images`)
`supabase/schema.sql` automatically creates the `product-images` bucket with:
- Public read access for published product images
- Admin-only upload/update/delete (`public.is_admin(auth.uid())`)
- 5 MB file size limit (`image/jpeg`, `image/png`, `image/webp`)

---

## 2. Local Development

```bash
npm install
cp .env.example .env
# Fill in SUPABASE_URL, SUPABASE_PUBLISHABLE_KEY, SUPABASE_SECRET_KEY, ADMIN_EMAIL
npm test
npm start
```

- Storefront: `http://localhost:3000`
- Admin Dashboard: `http://localhost:3000/admin`
- Health Check: `http://localhost:3000/api/health`

---

## 3. GitHub & Render Free Deployment

1. Push the repository to GitHub (`.gitignore` excludes `node_modules` and `.env`).
2. Create a new **Web Service** on [render.com](https://render.com) connected to your GitHub repo:
   - **Runtime**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Health Check Path**: `/api/health`
3. Add all environment variables from `.env.example` in Render → **Environment** (keep `SUPABASE_SECRET_KEY` server-only).
4. In Supabase → **Authentication → URL Configuration**, add your Render URL (e.g., `https://trendaura.onrender.com`) to **Site URL** and **Redirect URLs**.

### Free-Tier Limitations Disclosure
- **Render Free Web Service**: Spins down after 15 minutes of inactivity; the first request after sleep takes ~30–50 seconds.
- **Supabase Free Tier**: 500 MB database storage, 1 GB file storage (`product-images`), 50,000 monthly active users, and pauses after 7 days of zero database activity.
- **Payments**: Zero-budget launch uses **Cash on Delivery (COD)** and **Manual UPI Verification** (orders remain `pending_verification` until verified by admin).
- **Email Notifications**: Optional; no paid SMTP is required because all orders appear in `/admin`.

---

## 4. Production Deployment & Manual Testing Checklist

- [ ] `GET /api/health` returns `{ status: "ok", supabaseConfigured: true, adminConfigured: true }`.
- [ ] Storefront loads published products from `/api/products` (not `purchase_cost`).
- [ ] Category filters, Gender filter, Spotlight tabs, Search modal, and Product Detail modal work on mobile & desktop.
- [ ] Guest cart persists in `localStorage` and merges on customer login.
- [ ] Checkout validates stock on the server, deducts inventory transactionally, and applies valid coupons (`AURA10`).
- [ ] UPI orders default to `payment_status = 'pending_verification'`, never auto-marked `paid`.
- [ ] Unauthenticated requests to `/api/admin/*` return `401`; non-admin customer tokens return `403`.
- [ ] Admin can upload images to `product-images`, add/edit/archive/soft-delete products, bulk-update stock, manage orders, print invoices, inspect customer timelines, and export CSVs.
