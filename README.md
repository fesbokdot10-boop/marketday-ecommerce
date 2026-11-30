# Marketday

A responsive online marketplace starter for customers, independent sellers, and marketplace administrators. The storefront supports product discovery, a shopping bag, pre-orders, order tracking, seller product management, and admin seller approvals and marketplace CRUD.

For the system overview, objectives, feature modules, database design, interface screenshots, and testing results, see the [System Documentation](docs/system-documentation.md).

## Run locally

```sh
npm install
npm run dev
```

Without Supabase environment variables, the app starts in **preview mode** with sample products and browser-local demo accounts. Use **Try a demo account** to preview customer, seller, or admin screens. Preview data is stored in this browser and is not suitable for real orders or authentication.

## Connect Supabase

1. Create a Supabase project and copy `.env.example` to `.env`.
2. Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` to the project URL and anon/public key.
3. Run [`supabase/schema.sql`](./supabase/schema.sql) in the Supabase SQL Editor.
4. Create an account with the seller role to submit an application. A new seller remains pending until an administrator approves them.
5. Promote the first administrator from the Supabase SQL Editor:

   ```sql
   update public.profiles
   set role = 'admin', seller_status = 'approved'
   where id = (select id from auth.users where email = 'admin@example.com');
   ```

   Change the email to the account that should administer the marketplace.
6. Restart the dev server after changing environment variables.

The browser uses only the Supabase anon key; never put a service-role key in frontend code. Row-level security protects marketplace data and each customer’s saved cart. The `place_order` database function validates the customer, seller approval, product availability, stock, and price in a transaction, then clears the cart atomically.

Product image uploads use the public `product-images` Storage bucket created by the schema. JPEG, PNG, WebP, and GIF files up to 5 MB are supported; uploads are limited to approved sellers and admins.

## Deploy on GitHub Pages

The workflow in `.github/workflows/deploy.yml` builds and deploys the site whenever changes are pushed to the default branch. The project is configured for the `marketday-ecommerce` repository path.

Add these repository **Actions secrets** before deploying:

- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_ANON_KEY` (the Supabase public/anon key only)

The public anon key is included in the frontend build by design; database access must remain protected by RLS. Never add a Supabase service-role key to repository files or Actions secrets used by this frontend. After the first deployment, set the Pages URL in Supabase Auth URL Configuration as the site URL and an allowed redirect URL if email or recovery links are used.

## Roles

- **Customer:** browse and search active products, add in-stock goods or eligible pre-orders to a bag, place orders, and track status.
- **Seller:** apply for approval; approved sellers can create, edit, and remove their own listings and update fulfillment status for their orders.
- **Admin:** approve or reject seller applications, manage marketplace accounts and product listings, and update any order.

The admin screen is restricted to profiles with the `admin` role. Signup accepts only customer or seller roles; the database trigger ignores requests to self-register as admin.
