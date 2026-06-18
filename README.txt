# Pastimes Noir - Pastimes Web Application Variant

Premium dark marketplace edition

## Overview
This is a reworked PHP/MySQL second-hand clothing marketplace for the WEDE6021/W Pastimes brief. It supports buyer, seller, and administrator flows with a polished responsive interface.

## Main Features
- Buyer and seller registration
- Buyer verification by admin, where required for the rubric
- Seller approval before selling
- Seller dashboard with product upload
- Image upload handling for seller products
- Product approval by admin before buyer visibility
- Product browsing, search, and filtering
- Product detail pages
- Product-based buyer/seller messaging
- Seller replies to buyer enquiries
- Shopping cart add/update/remove
- Checkout with delivery details
- Admin dashboard for users, sellers, products, and orders
- Seeded database with demo users and products

## Technologies
- PHP
- MySQL
- HTML5
- CSS3
- JavaScript
- XAMPP / phpMyAdmin

## Setup
1. Copy the `webdevpro_peak` folder into `C:/xampp/htdocs/`.
2. Start Apache and MySQL in XAMPP.
3. Run:
   `http://localhost/webdevpro_peak/loadClothingStore.php`
4. Open:
   `http://localhost/webdevpro_peak/index.php`

## Demo Accounts
- Admin: `admin` / `admin1234`
- Buyer: `buyer` / `buyer123`
- Seller: `seller` / `seller123`

## Recommended Test Flow
1. Run `loadClothingStore.php`.
2. Register a buyer and verify the buyer as admin.
3. Register a seller and approve the seller as admin.
4. Login as seller and upload a product.
5. Login as admin and approve the product.
6. Login as buyer, view the product, message seller, add item to cart, and checkout.
7. Login as seller and reply to the message.
8. Login as admin and view the order and delivery details.
