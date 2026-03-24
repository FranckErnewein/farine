# Cybake Online - Audit Report for Farine B.V.

**Date:** 2026-03-24
**Account:** info@bakery-farine.com
**Company:** Farine B.V.
**Application URL:** https://application.cybakeonline.co.uk

---

## What is Cybake?

Cybake is a **cloud-based bakery management SaaS** developed by a UK-based company (York, England). It is specifically designed for artisan and wholesale bakeries. The platform covers the entire production-to-delivery workflow: orders, customers, products, recipes, pricing, delivery routes, invoicing, and reporting.

The application is built with AngularJS and runs entirely in the browser. Support is handled via Zendesk (support@cybake.zendesk.com) with offices in the UK (+44 1904 622888), USA (+1 720 588 2580), and Australia (+61 2 7912 1959).

Cybake offers several modules/products:
- **Cybake Online** -- the main web app (what Farine uses)
- **Cybake InStore (ISB)** -- point-of-sale for bakery retail shops
- **Cybake Factory** -- production planning and execution

---

## Overview of Farine B.V.'s Usage

### Company Profile
- **Company name:** Farine B.V.
- **Currency:** EUR (Euro)
- **Location:** Amsterdam area (Netherlands), based on customer postcodes (1055EC, 1055RB, 1077DD)
- **Business type:** Artisan bakery with wholesale (B2B) and retail (B2C) operations

### Customers (17 total)

| Code | Name | Price List | Type |
|------|------|-----------|------|
| 001 | Farine B2B Customer | Default (Shop) | Internal / wholesale |
| 002 | Farine B2C Customer | Default (Shop) | Internal / retail |
| 003 | Farine Sandwiches | Farine Sandwich | Internal product line |
| 1001 | Stretch & Fold B.V | STRETCH | Wholesale |
| 1002 | Zenchef | ZENCHEF | Wholesale (platform) |
| 1003 | No Man's Art Gallery | No Mans Art Gallery | Wholesale |
| 1004 | Urban Beans B.V | MINERS | Wholesale |
| 1005 | MatchWornShirt B.V. | MWS | Wholesale |
| 1006 | Bouldermuur B.V. | BEEST | Wholesale |
| 1007 | Arbeit ist Spass B.V. | HORECA 2025 | Wholesale |
| 1008 | Lupe Mex-Mex | HORECA 2025 | Wholesale |
| 1009 | Five Ways East B.V. | Five Ways | Wholesale |
| 1010 | Farine Shop West | Shop | Own retail shop |
| 1011 | Hannahs | Hannahs | Wholesale |
| 1012 | Bouldehal Luchthaven | Luchthaven | Wholesale |
| 1013 | Gorgo's | Gorgos | Wholesale |

The customer base is predominantly **HORECA** (hotels, restaurants, cafes) in Amsterdam, with a few internal accounts for their own shops and sandwich line.

### Products (50 total)

The product catalog includes ~50 items, mixing finished products, ingredients, and mixes:

**Finished products (examples):** Cheese Croissant, Seeded Small
**Ingredients (ING prefix):** T45 Flour, Panettone flour type 00, Whole Grain Rye Flour, UHT Milk, Egg White, Honey, Lemon juice, Rolled oats, Hazelnuts, Raisins, Baking Soda, Caputo Flour, Levain...
**Mixes (MIX prefix):** Starter Winter (+4%), Rye Dough

Product categories are organized under a "Cybake Shop" group with:
1. Fresh Bread
2. Frozen Bread
3. Pastries

### Delivery Routes (5 active)

| Route | Sequence |
|-------|----------|
| ROADS | 1 |
| MINERS | 2 |
| BEEST | 3 |
| PICK UP | 4 |
| Hannahs | 5 |

Routes are organized daily with customer stops. Example for 24/03/2026, "Delivery 1":
- ROADS route: Farine Shop West, Lupe Mex-Mex, Arbeit ist Spass, No Man's Art Gallery, Farine B2B, Farine B2C, Farine Sandwiches
- Hannahs route: dedicated route for Hannahs

### Delivery Groups
Three delivery charge tiers: **Full Charge**, **Half Charge**, **No Charge**

---

## Features Actively Used by Farine

### 1. Orders (heavily used)

The Orders module is the core of daily operations. Available views:

- **Ordering Overview** -- search orders by date range, filter by status/customer/product. Columns: customer code, name, phone, order status, wave, delivery date, value.
- **Daily Order** -- manage a single customer's order for a given day. Includes delivery address, discounts, estimated invoice, proof of delivery (signatures + photos), delivery charges.
- **Weekly Orders** -- 7-day view per customer, can add products to specific days.
- **Weekly Orders By Product** -- 7-day view per product across all customers.
- **Adjustments** -- post-delivery adjustments (shorts, returns).
- **Credit Notes** -- manage credit notes linked to invoices.
- **Special Orders** -- one-off orders outside standing orders.

Key features in use:
- **Standing Order Templates** -- recurring orders applied to multiple customers
- **Waves** -- delivery wave profiles with day-specific timings
- **Picking** -- standard picking instructions per product/customer

![Daily Order](screenshots/03_orders_daily.png)

### 2. Customers (actively used)

![Customers](screenshots/04_customers.png)


- **Customer management** -- 17 active customers with codes, names, contact info
- **Category Groups** -- organize customers into categories
- **Delivery Groups** -- assign delivery charge tiers (Full/Half/No Charge)
- **Routes** -- weekly route setup with standard and temporary routes
- **Daily route view** -- daily route management with drag-and-drop ordering

### 3. Products (actively used)

- **Product catalog** -- 50 products (finished goods + ingredients + mixes)
- **Product Categories** -- organized into Fresh Bread, Frozen Bread, Pastries
- **Screen Layouts & Templates** -- for InStore POS display

### 4. Recipes (actively used)

Detailed recipe management with:
- **Yield and scaling** -- recipe weight, waste %, bake loss %, finished weight, single weight
- **Costings** -- net cost, packaging cost, labour cost, overhead cost, gross cost, cost per kg, default price, margin %
- **Technical info** -- hydration %, prefermented %, technical notes
- **Production** -- lead time, batch weight (optimum/minimum), batch splitting
- **Used In** -- traceability (where each ingredient/product is used)
- **Methods** -- production method steps
- **Measures** -- supports singles, kgs, gr, metres, cms, litres, ml

**Labour & Overheads (5 defined):**

| Name | Type | Rate |
|------|------|------|
| Bread Hourly | Time Based (hours) | EUR 25.00 |
| Cost of labour per loaf | Unit Based | EUR 1.07 |
| Labour cost per pastry unit | Unit Based | EUR 0.54 |
| Middle section hourly | Time Based (hours) | EUR 18.00 |
| Pastry Hourly | Time Based (hours) | EUR 35.00 |

### 5. Pricing (heavily used)

14 distinct price lists, mostly **one per customer**:

1. Shop
2. HORECA 2025
3. HORECA 2026
4. ZENCHEF
5. BEEST
6. MWS
7. STRETCH
8. MINERS
9. Hannahs
10. No Mans Art Gallery
11. Five Ways
12. Gorgos
13. Luchthaven
14. Farine Sandwich

Price lists are date-bound and can be adjusted by percentage or fixed amount. Each customer is assigned to a price list.

![Customer Price Lists](screenshots/11_pricing_customers.png)

### 6. Outputs / Reporting (actively used)

**End of Day reports** actively configured (5 reports set up):
- Preparation Sheet V2 (Recipe Sheet)
- Picking List (Daily Delivery overview)
- Production Summary (Industrial Customer Picking)
- Order Summary (Scaling and production summary)
- 7 Day Order Summary (Farine weekly assessments)

These are generated on specific dates and output as PDF/CSV/email.

**54 report types available** in total, including:
- 7 Day Order Summary/Position
- Allergens By Customer Order / Allergens Matrix
- Bake Plan
- Delivery Summary / Delivery Note
- Ingredient Requirements
- Order Array / Order Backup / Order Summary
- Picking List
- Preparation Sheet (V1 & V2)
- Production Summary
- Recipe / Recipe Methods / Recipe Specification
- Route Weights
- Stock Balance / Stock Take Sheet
- Supplier Costs

**Delivery Notes:**
- Generated per delivery route, filterable by category and route
- Options: Standard / Special notes, by route (ROADS, MINERS, BEEST, PICK UP, Hannahs)

**Invoicing:**
- Supports Daily, Weekly, and Single invoice frequencies
- Per-customer invoice generation with email capabilities

**Management Reports:**
- Basket Report, Cash Collected, Customer Contacts/Details/List
- Invoice Sales, Product List And Margins, Product Sales Analysis
- Sales Values, Stock Take Valuation, Weekly Invoice Totals

### 7. Integrations

- **QuickBooks** integration is available/configured
- Xero and Sage also mentioned as available export options

### 8. Admin

- **Users** management with password reset
- **Screen Locking** -- lock specific screens at scheduled times
- **Override Locking** -- one-off overrides
- **Search Index** -- search infrastructure management
- **Data Management** -- import/sync capabilities
- **API** -- Cybake Online exposes an API for external integrations

---

## Features Available but NOT Actively Used (or lightly used)

| Feature | Status | Notes |
|---------|--------|-------|
| Product Groups | Empty | "No groups found" -- products not organized into groups |
| Product Ranging | Not used | For limiting products to specific stores/dates |
| Oven Settings | Not used | Oven temperature/time per product |
| Basket Management | Not used | Physical basket/tray tracking |
| Output Grouping | Not used | "No groups found" -- reports not grouped |
| Suppliers management | Available | Menu present but not explored in depth |
| InStore (POS) | Partially | Screen Layouts/Templates exist but unclear if actively used |
| Cybake Factory | Not used | Production planning module (separate product) |
| BakePlan | Not used | Advanced bake planning (separate module) |

---

## Summary

Farine B.V. uses Cybake Online as their **central operations platform**, covering the full order-to-invoice workflow:

```
Products & Recipes --> Orders --> Routes & Delivery --> Delivery Notes --> Invoicing --> QuickBooks
```

**Core daily workflow:**
1. **Orders** come in (standing orders + daily additions)
2. **End of Day reports** generate prep sheets, picking lists, and production summaries
3. **Routes** are organized for the next day's deliveries
4. **Delivery notes** are generated per route
5. **Invoices** are generated (daily/weekly frequency)
6. Transactions **export to QuickBooks** for accounting

**Key metrics:**
- 17 customers (primarily Amsterdam HORECA)
- 50 products (breads, pastries, ingredients, mixes)
- 14 price lists (mostly per-customer pricing)
- 5 delivery routes
- 5 labour/overhead cost lines
- EUR currency
- 5 End-of-Day report templates actively configured
