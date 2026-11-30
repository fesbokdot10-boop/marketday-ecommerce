# Class Presentation Guide

## Suggested Duration

About 5–7 minutes.

## Opening

"Our project is Marketday, a web-based marketplace for customers, independent sellers, and administrators. It centralizes product discovery, shopping, seller approval, inventory, and order fulfillment."

## Demonstration Flow

1. **Storefront**
   - Open the application and point out the responsive navigation and hero section.
   - Search for a product and use a category filter.
   - Explain that one card has a pre-order label and another has regular stock.

2. **Preview account**
   - In preview mode, click **Try a demo account**.
   - Open a customer demo account, add a product to the bag, and show the bag interface.
   - Explain that preview data is browser-local and is not a live transaction.

3. **Seller**
   - Open the seller demo or live seller workspace.
   - Show the application state or product-management controls.
   - Demonstrate a product edit or image upload workflow.

4. **Administrator**
   - Open the admin demo or live admin workspace.
   - Show seller applications, all products, all orders, and marketplace accounts.
   - Explain that the database restricts these views to the administrator role.

5. **Technology explanation**
   - HTML provides structure, CSS and Bootstrap provide responsive UI, and JavaScript controls rendering and API interactions.
   - Vite serves and builds the application.
   - Supabase provides authentication, PostgreSQL storage, RLS, and product-image Storage.
   - The `place_order` function validates the order and updates inventory in a transaction.

## Closing

"Marketday provides the essential workflows for a three-role marketplace while keeping permissions and checkout rules inside the database. Future work includes payments, notifications, analytics, and automated end-to-end testing."
