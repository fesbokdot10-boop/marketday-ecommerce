# Project Proposal

## Project Title

**Marketday: A Web-Based Three-Role E-Commerce and Ordering Marketplace**

## Background of the Study

Independent makers and small sellers often depend on scattered social media messages, informal payment arrangements, and manual record keeping to sell their goods. Customers may find it difficult to locate reliable listings, compare products, place orders, or track fulfillment. Sellers also need structured tools for product updates, inventory, and approved access to the platform, while administrators need control over seller applications and marketplace records.

Marketday is a responsive web marketplace that connects customers, independent sellers, and administrators in one system. It provides product discovery and search, shopping-bag and checkout workflows, product and stock management, seller approval, order tracking, and administrative oversight. The system uses browser-local demo data when Supabase is not configured, allowing interface demonstrations without live accounts, and uses Supabase for authentication and persistent marketplace operations when connected.

## Objectives

### General Objective

To design and develop a secure, responsive online marketplace that supports customer shopping, seller management, administrator supervision, and structured order processing.

### Specific Objectives

1. Provide customers with product search and category filtering, a shopping bag, checkout, eligible pre-orders, and order-status tracking.
2. Allow sellers to apply for approval and, after approval, create, edit, and remove listings, manage stock and images, and update order fulfillment.
3. Enable administrators to approve or reject seller applications and manage products, orders, and account roles.
4. Protect accounts and marketplace data using authentication, role-based access, row-level security, and database transaction rules.
5. Provide a preview mode that demonstrates the interface and core browsing experience without requiring a Supabase account.

## Features of the System

### Customer

- Search and category-filter active products.
- Add regular products or eligible pre-orders to a shopping bag.
- Adjust cart quantities and place an order.
- View order details and fulfillment status.

### Seller

- Submit a seller application.
- View pending or approved application status.
- Manage product listings, prices, stock, descriptions, categories, and images.
- View orders containing the seller's products and update fulfillment status.

### Administrator

- Approve or reject seller applications.
- Create, edit, remove, and review marketplace products.
- View all orders and update order status.
- View marketplace accounts and change account roles.

### System Services

- Supabase authentication and role-based account profiles.
- PostgreSQL storage for profiles, products, carts, orders, and order items.
- Row-level security for user, seller, and administrator permissions.
- A transactional `place_order` database function that validates availability and stock, records current prices, updates inventory, and clears the customer's cart.
- Product-image upload and public access through Supabase Storage.
- Responsive storefront and dashboards for desktop and mobile viewing.

## Tools and Technologies

| Area | Tool / Technology | Purpose |
|---|---|---|
| Frontend structure | HTML5 | Application layout and forms |
| Styling | CSS3 and Bootstrap 5 | Responsive design and reusable interface components |
| Application logic | JavaScript (ES modules) | Rendering, event handling, state, validation, and API calls |
| Build tool | Vite 7 | Development server and production build |
| Backend and authentication | Supabase Auth | Registration, sign-in, sessions, and account identity |
| Database | PostgreSQL through Supabase | Profiles, products, carts, orders, and inventory |
| Security | Row-Level Security (RLS) and database functions | Role permissions and transactional checkout |
| Storage | Supabase Storage | Product-image upload and public image URLs |
| Deployment | GitHub Actions and GitHub Pages | Automated build and public deployment |

## Class Presentation Plan

1. Introduce the marketplace problem and present the customer, seller, and administrator roles.
2. Demonstrate the storefront: responsive interface, search, category filtering, pre-order labels, shopping bag, and order tracking.
3. Show the seller workflow: application status, product creation, inventory updates, and image upload.
4. Show the administrator workflow: seller approval, product management, order management, and account controls.
5. Explain the architecture: HTML, CSS, JavaScript, Vite, Bootstrap, Supabase Auth, PostgreSQL, RLS, Storage, and the `place_order` transaction.
6. Emphasize the preview-mode and live-Supabase configurations, the system's security boundaries, and future work such as payment integration and automated tests.
