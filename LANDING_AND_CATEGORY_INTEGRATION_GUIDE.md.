# Landing Page & Category Products Integration Guide

Guide for integrating the public landing-page and category-browse APIs:

1. Top selling products
2. Top selling vendors
3. Category → products (not vendors)

These endpoints are **public** (no auth required).

---

## Table of Contents

- [Overview](#overview)
- [Base URL](#base-url)
- [Recommended Client Flows](#recommended-client-flows)
- [1. List Categories](#1-list-categories)
- [2. Top Selling Products](#2-top-selling-products)
- [3. Top Selling Vendors](#3-top-selling-vendors)
- [4. Products by Category](#4-products-by-category)
- [Response Field Notes](#response-field-notes)
- [Error Handling](#error-handling)
- [Optional: Vendors by Category](#optional-vendors-by-category)
- [Example Client Helpers](#example-client-helpers)
- [QA Checklist](#qa-checklist)

---

## Overview

| Need | Endpoint | Notes |
|------|----------|--------|
| Landing: top products | `GET /product/public/top-selling` | Ranked by sold quantity |
| Landing: top vendors | `GET /vendor/public/top-selling` | Ranked by successful order count |
| Category chips | `GET /category` | Existing metadata list |
| Category click → products | `GET /category/:uuidOrName/products` | **Products only** |

### What changed vs old behavior

Previously, clicking a category (e.g. “Drinks”) typically called:

```http
GET /vendor/public/approved?q=Drinks
```

That returned **vendors** tagged with the category.

Use the new products endpoint instead:

```http
GET /category/Drinks/products
```

or:

```http
GET /category/{category.uuid}/products
```

---

## Base URL

```
Production:  https://mainnet.choppaddi.com/api/v1
Development: http://localhost:3000/api/v1
```

All paths below are relative to `/api/v1`.

---

## Recommended Client Flows

### Landing page

```text
1. GET /category                         → category chips
2. GET /product/public/top-selling       → “Top products” section
3. GET /vendor/public/top-selling        → “Top vendors” section
4. (existing) carousel / handpicked / nearby as needed
```

Pass `city` / `country` when the user location is known so rankings are local.

### Category browse

```text
1. User taps category chip (uuid + name from GET /category)
2. GET /category/{uuid}/products?city=...&country=...
3. Render `data.products` (paginated)
4. Product tap → existing product/vendor detail routes
```

Do **not** treat this endpoint as a vendor list. Vendor context is embedded on each product (`vendor_slug`, `vendor_name`, etc.).

---

## 1. List Categories

Existing public endpoint for chips / filters.

### Request

```http
GET /category
```

### Response (shape)

```json
{
  "status": 200,
  "success": true,
  "message": "Found",
  "data": {
    "categories": [
      {
        "uuid": "cat-uuid-drinks",
        "name": "Drinks",
        "image": "https://cdn.example.com/drinks.png",
        "pinned": true
      }
    ]
  }
}
```

Use `uuid` (preferred) or `name` when calling products-by-category.

---

## 2. Top Selling Products

### Request

```http
GET /product/public/top-selling
```

### Query params

| Param | Type | Default | Constraints | Description |
|-------|------|---------|-------------|-------------|
| `limit` | number | `10` | 1–50 | Max products returned |
| `days` | number | `30` | 1–365 | Lookback window |
| `city` | string | — | optional | Filter via vendor city |
| `country` | string | — | optional | Filter via vendor country |

### Example

```http
GET /product/public/top-selling?limit=8&days=30&city=Lagos&country=Nigeria
```

### Ranking rules

- Only orders with `payment_status = SUCCESSFUL` in the lookback window
- Ranked by total sold **quantity** (descending)
- Only in-stock products from **APPROVED** vendors
- Excludes `Custom Order` and products tagged `Testing`

### Success response

```json
{
  "status": 200,
  "success": true,
  "message": "Successfully retrieved top selling products",
  "data": {
    "products": [
      {
        "uuid": "prod-a",
        "name": "Chapman",
        "price": 1500,
        "image": "https://cdn.example.com/chapman.png",
        "categories": ["Drinks"],
        "stock": true,
        "has_pack": true,
        "pack_price": 100,
        "vendor_uuid": "vendor-a",
        "vendor_name": "Juice Bar",
        "vendor_slug": "juice-bar",
        "vendor_city": "Lagos",
        "vendor_country": "Nigeria",
        "vendor_ratings": 4.9,
        "total_quantity": 40,
        "order_count": 12
      }
    ],
    "meta": {
      "limit": 8,
      "days": 30,
      "city": "Lagos",
      "country": "Nigeria"
    }
  }
}
```

### Empty state

If nothing sold in the window, `data.products` is `[]` with `success: true`.

### UI tips

- Show `total_quantity` or `order_count` as a “popular” badge if desired
- Link product cards with `vendor_slug` + product `uuid` using existing product detail routes

---

## 3. Top Selling Vendors

### Request

```http
GET /vendor/public/top-selling
```

### Query params

| Param | Type | Default | Constraints | Description |
|-------|------|---------|-------------|-------------|
| `limit` | number | `10` | 1–50 | Max vendors returned |
| `days` | number | `30` | 1–365 | Lookback window |
| `city` | string | — | optional | Filter vendor location |
| `country` | string | — | optional | Filter vendor location |

### Example

```http
GET /vendor/public/top-selling?limit=10&days=30&city=Lagos&country=Nigeria
```

### Ranking rules

- Successful payments in the lookback window
- Ranked by **order count** (descending)
- Only **APPROVED** vendors included in the final list
- `rank` is 1-based in the returned array

### Success response

```json
{
  "status": 200,
  "success": true,
  "message": "Successfully retrieved top selling vendors",
  "data": {
    "vendors": [
      {
        "rank": 1,
        "uuid": "vendor-1",
        "slug": "top-spot",
        "name": "Top Spot",
        "description": "Best meals",
        "categories": ["Food", "Drinks"],
        "profile": null,
        "cover": null,
        "city": "Lagos",
        "country": "Nigeria",
        "ratings": 4.9,
        "featured": 5,
        "is_online": true,
        "address": "Ikeja",
        "preparation_time": 15,
        "total_orders": 20,
        "total_revenue": 50000
      }
    ],
    "meta": {
      "limit": 10,
      "days": 30,
      "city": "Lagos",
      "country": "Nigeria"
    }
  }
}
```

### UI tips

- Prefer showing `rank`, `ratings`, `total_orders` — avoid showing `total_revenue` to customers unless product requires it
- Navigate with `slug` via existing vendor profile routes

---

## 4. Products by Category

### Request

```http
GET /category/:uuidOrName/products
```

`:uuidOrName` accepts either:

- Category UUID from `GET /category`, or
- Exact category name (case-insensitive match), e.g. `Drinks`

### Query params

| Param | Type | Default | Constraints | Description |
|-------|------|---------|-------------|-------------|
| `page` | number | `1` | ≥ 1 | Page number |
| `perPage` | number | `20` | 1–100 | Page size |
| `city` | string | — | optional | Filter via vendor city |
| `country` | string | — | optional | Filter via vendor country |

### Examples

```http
GET /category/cat-uuid-drinks/products?page=1&perPage=20&city=Lagos&country=Nigeria
GET /category/Drinks/products?page=1&perPage=20
```

### Matching rules

- Returns **products only** (no `vendors` array)
- Matches products where `product.categories` contains the category **name**
- Only `stock: true` products from **APPROVED** vendors
- Sorted by `featured` ↓, then `ratings` ↓, then `updated_at` ↓ (best first)

### Success response

```json
{
  "status": 200,
  "success": true,
  "message": "Successfully retrieved category products",
  "data": {
    "category": {
      "uuid": "cat-uuid-drinks",
      "name": "Drinks",
      "image": "https://cdn.example.com/drinks.png"
    },
    "products": [
      {
        "uuid": "prod-1",
        "name": "Chapman",
        "description": "Classic drink",
        "categories": ["Drinks"],
        "image": "https://cdn.example.com/chapman.png",
        "price": 1500,
        "ratings": 4.5,
        "featured": 2,
        "stock": true,
        "has_pack": true,
        "pack_price": 100,
        "vendor_uuid": "vendor-1",
        "vendor_name": "Juice Bar",
        "vendor_slug": "juice-bar",
        "vendor_city": "Lagos",
        "vendor_country": "Nigeria",
        "vendor_ratings": 4.8,
        "vendor_profile": "https://cdn.example.com/juice-bar.png"
      }
    ],
    "pagination": {
      "totalCount": 45,
      "totalPages": 3,
      "nextPage": 2,
      "previousPage": null,
      "page": 1,
      "perPage": 20
    }
  }
}
```

### 404 — category not found

```json
{
  "status": 404,
  "success": false,
  "message": "Category not found"
}
```

### Important product-data caveat

This endpoint matches **product** category tags (`product.categories`), not vendor business categories.

If a global category chip is `"Drinks"` but products are only tagged as menu sections like `"Soft Drinks"` / `"Cocktails"`, results may be empty until product tags align with the global category name (or vendors tag products with that same name).

---

## Response Field Notes

Common product enrichment fields:

| Field | Meaning |
|-------|---------|
| `pack_price` | Vendor pack fee when `has_pack` is true; otherwise `0` |
| `vendor_slug` | Use for vendor/product navigation |
| `total_quantity` | Top-selling products only — units sold in window |
| `order_count` | Top-selling products only — order lines counting that product |
| `rank` | Top-selling vendors only — 1-based position |

---

## Error Handling

| Case | Behavior |
|------|----------|
| No sales / no products | `200` + empty arrays |
| Invalid category id/name | `404` on category products |
| Unexpected server/db error | Usually `success: false` with empty `products`/`vendors` (safe fallback) |

Client pattern:

```ts
if (!res.success) {
  // show toast / retry
  return;
}
const items = res.data.products ?? res.data.vendors ?? [];
```

---

## Optional: Vendors by Category

If you still need a vendor list for a category (secondary UI), use the existing approved-vendor search:

```http
GET /vendor/public/approved?q=Drinks&city=Lagos&country=Nigeria
```

This is separate from `/category/:id/products` and should not replace the products listing.

---

## Example Client Helpers

### TypeScript fetch helpers

```ts
const API_BASE = process.env.NEXT_PUBLIC_API_BASE_URL + '/api/v1';

type LocationQuery = { city?: string; country?: string };

export async function getTopSellingProducts(
  opts: LocationQuery & { limit?: number; days?: number } = {},
) {
  const params = new URLSearchParams();
  if (opts.limit) params.set('limit', String(opts.limit));
  if (opts.days) params.set('days', String(opts.days));
  if (opts.city) params.set('city', opts.city);
  if (opts.country) params.set('country', opts.country);

  const res = await fetch(`${API_BASE}/product/public/top-selling?${params}`);
  return res.json();
}

export async function getTopSellingVendors(
  opts: LocationQuery & { limit?: number; days?: number } = {},
) {
  const params = new URLSearchParams();
  if (opts.limit) params.set('limit', String(opts.limit));
  if (opts.days) params.set('days', String(opts.days));
  if (opts.city) params.set('city', opts.city);
  if (opts.country) params.set('country', opts.country);

  const res = await fetch(`${API_BASE}/vendor/public/top-selling?${params}`);
  return res.json();
}

export async function getCategoryProducts(
  uuidOrName: string,
  opts: LocationQuery & { page?: number; perPage?: number } = {},
) {
  const params = new URLSearchParams();
  params.set('page', String(opts.page ?? 1));
  params.set('perPage', String(opts.perPage ?? 20));
  if (opts.city) params.set('city', opts.city);
  if (opts.country) params.set('country', opts.country);

  const res = await fetch(
    `${API_BASE}/category/${encodeURIComponent(uuidOrName)}/products?${params}`,
  );
  return res.json();
}
```

### Landing page parallel load

```ts
const location = { city: userCity, country: userCountry };

const [categories, topProducts, topVendors] = await Promise.all([
  fetch(`${API_BASE}/category`).then((r) => r.json()),
  getTopSellingProducts({ ...location, limit: 8, days: 30 }),
  getTopSellingVendors({ ...location, limit: 8, days: 30 }),
]);
```

### Category page load-more

```ts
async function loadCategoryPage(categoryUuid: string, page: number) {
  const res = await getCategoryProducts(categoryUuid, {
    page,
    perPage: 20,
    city: userCity,
    country: userCountry,
  });

  if (!res.success) throw new Error(res.message);

  return {
    category: res.data.category,
    products: res.data.products,
    hasMore: Boolean(res.data.pagination.nextPage),
    nextPage: res.data.pagination.nextPage,
  };
}
```

---

## QA Checklist

- [ ] Landing shows top products from `/product/public/top-selling`
- [ ] Landing shows top vendors from `/vendor/public/top-selling`
- [ ] Location filters (`city`/`country`) applied when available
- [ ] Category chip uses `/category/:uuid/products` (not vendor `q=` search)
- [ ] Category page renders **products**, not a vendor grid
- [ ] Empty category shows empty state (not an error)
- [ ] Unknown category shows 404 / not-found UI
- [ ] Pagination works (`nextPage` / `previousPage`)
- [ ] Product card opens correct vendor/product using `vendor_slug` + product `uuid`
- [ ] Pack fee uses `pack_price` only when product `has_pack` is true

### Automated tests (API repo)

```bash
npx jest --testPathPattern="(category\\.(service|controller)\\.products|product\\.(service|controller)\\.top-selling|vendor\\.(service|controller)\\.top-selling)" --no-coverage
```

---

## Summary

| Screen | Call |
|--------|------|
| Landing top products | `GET /api/v1/product/public/top-selling` |
| Landing top vendors | `GET /api/v1/vendor/public/top-selling` |
| Category chips | `GET /api/v1/category` |
| Category products | `GET /api/v1/category/:uuidOrName/products` |
