# Multi-Domain Support for Rider App (FastBuka + Choppaddi)

This guide explains how to add **multi-domain support** to the Rider app so that **one build** can serve both **FastBuka** (e.g. rider.fastbuka.com) and **Choppaddi** (e.g. rider.choppaddi.com) with the correct branding, API URLs, and app name.

The approach is based on what was implemented in **www.fastbuka.com** for the marketing/customer site. A developer can replicate the same pattern in the Rider (Vite) app.

---

## 1. Overview

- **Goal:** One deployment/build, two domains. When the user opens the app on `*.choppaddi.com` → show Choppaddi branding and use Choppaddi-specific env/API; when on `*.fastbuka.com` → show FastBuka.
- **Detection:** Use `window.location.hostname` (client) to decide which brand to show. No backend changes required for detection.
- **Reference implementation:** `www.fastbuka.com` — see `src/lib/app-urls.ts` and usage in layout, Footer, NavBar, contexts.

---

## 2. Reference: What Was Done in www.fastbuka.com

### 2.1 Central config module (`src/lib/app-urls.ts`)

- **Domain check (client):**  
  `isChoppaddi()` returns `true` when `window.location.hostname.includes("choppaddi.com")`, else FastBuka.
- **Domain check (server/SSR):**  
  `isChoppaddiHost(host)` takes the request host (e.g. from `headers().get('host')`) and returns true when it includes `"choppaddi.com"`.
- **Getters that switch by domain:**
  - URLs: `getSiteUrl()`, `getVendorUrl()`, `getSiteUrlForHost(host)`
  - Brand name: `getBrandName()` (client), `getBrandNameForHost(host)` (server)
  - Logo: `getLogoPath()`, `getLogoPathForHost(host)` — different paths for Choppaddi vs FastBuka
  - Support email: `getSupportEmail()`
  - Meta: `getMetaTitleForHost(host)`, `getMetaDescriptionForHost(host)`, `getOgImageUrlForHost(...)`, `getFaviconUrlForHost(...)`

All getters use the same pattern: **if Choppaddi → use `*_CHOPPADDI` env vars (or defaults), else use FastBuka env vars.**

### 2.2 Env vars (www)

- **FastBuka (default):**  
  `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_VENDOR_URL`, `NEXT_PUBLIC_SUPPORT_EMAIL`, `NEXT_PUBLIC_META_TITLE`, etc.
- **Choppaddi (optional overrides):**  
  `NEXT_PUBLIC_SITE_URL_CHOPPADDI`, `NEXT_PUBLIC_VENDOR_URL_CHOPPADDI`, `NEXT_PUBLIC_SUPPORT_EMAIL_CHOPPADDI`, `NEXT_PUBLIC_META_TITLE_CHOPPADDI`, `NEXT_PUBLIC_FAVICON_URL_CHOPPADDI`, etc.

### 2.3 Usage in the app

- **Layout / SSR:** Pass request `host` into `getLogoPathForHost(host)`, `getBrandNameForHost(host)` for initial render and metadata.
- **Client components:** Use `getBrandName()`, `getLogoPath()`, `getSiteUrl()`, `getVendorUrl()`, `getSupportEmail()` so links and copy update by domain.
- **Context:** `BrandNameContext` and `LogoPathContext` expose brand name and logo path so any component can show the right branding without prop drilling.

---

## 3. Applying the Same Pattern to the Rider App

The Rider app is Vite-based and uses `VITE_*` env vars. There is no SSR, so **only client-side hostname** is needed.

### 3.1 Create a central config module (e.g. `src/config/app-urls.ts` or `src/lib/app-urls.ts`)

Implement:

1. **Domain detection**
   - `isChoppaddi(): boolean`  
     - `return typeof window !== "undefined" && window.location.hostname.includes("choppaddi.com")`

2. **Env helper**
   - `getEnv(key: string): string`  
     - Read `import.meta.env[key]` (Vite), trim, return `""` if missing.

3. **API / backend**
   - `getApiBaseUrl(): string`  
     - If Choppaddi → `getEnv("VITE_API_BASE_URL_CHOPPADDI")` or `getEnv("VITE_BACKEND_URL_CHOPPADDI")`, else → `getEnv("VITE_API_BASE_URL")` or `getEnv("VITE_BACKEND_URL")`.
   - Same idea for any other backend/storage URL the app uses.

4. **App name / brand**
   - `getAppName(): string`  
     - If Choppaddi → `getEnv("VITE_APP_NAME_CHOPPADDI") || "Choppaddi Rider"`, else → `getEnv("VITE_APP_NAME") || "FastBuka Rider App"`.
   - `getBrandName(): string`  
     - If Choppaddi → `"Choppaddi"`, else → `"FastBuka"`.

5. **Optional: logo / assets**
   - If the Rider app shows a logo or brand asset, add `getLogoPath()` or `getLogoUrl()` that returns a different path/URL for Choppaddi vs FastBuka (e.g. from env or static paths).

6. **Bucket / storage**
   - If you have `VITE_BUCKET_URL` / `VITE_STORAGE_URL`, add getters that use `VITE_BUCKET_URL_CHOPPADDI` / `VITE_STORAGE_URL_CHOPPADDI` when Choppaddi.

Use the **same pattern as www**: one function per “concept” (API URL, app name, brand name, logo, storage), and inside each function branch on `isChoppaddi()` and return the Choppaddi or FastBuka value.

### 3.2 Wire the app to use the getters

- **API client / axios/fetch base URL:**  
  Use `getApiBaseUrl()` (or equivalent) instead of a hardcoded `import.meta.env.VITE_API_BASE_URL`. Same for any other backend URL.
- **App title / header / splash:**  
  Use `getAppName()` or `getBrandName()` wherever the app displays its name.
- **Logos / images:**  
  Use `getLogoPath()` / `getLogoUrl()` if you added them.
- **Storage / bucket URLs:**  
  Use the new getters for bucket/storage so Choppaddi can point to a different bucket if needed.

Avoid reading `import.meta.env.VITE_*` directly in components for values that should switch by domain; centralize in the config module and use the getters.

### 3.3 Optional: React context (if using React)

- Provide `BrandNameContext` and/or `AppConfigContext` that expose `brandName`, `appName`, `apiBaseUrl`, `logoPath` from the getters so any screen can consume them without prop drilling (same idea as www).

---

## 4. Suggested Env Vars for Rider App

Current (FastBuka) vars you have:

```env
NIXPACKS_NODE_VERSION=22
VITE_API_BASE_URL=https://mainnet.fastbuka.com
VITE_API_PUBLIC=c75f8310-d320-4233-9c94-d4f47cdaad32
VITE_API_SECRET=c75f8310-d320-4233-9c94-d4f47cdaad32
VITE_APP_NAME=FastBuka Rider App
VITE_APP_VERSION=1.0.0
VITE_BACKEND_URL=https://mainnet.fastbuka.com
VITE_BUCKET_URL=http://fastbukadelivery.s3-website.af-south-1.amazonaws.com
VITE_STORAGE_ENV=mainnet
VITE_STORAGE_URL=https://storage.fastbuka.com
```

**Add Choppaddi overrides (only when hosting on Choppaddi domain):**

| Env var (Choppaddi) | Purpose | Example |
|---------------------|--------|--------|
| `VITE_API_BASE_URL_CHOPPADDI` | API base for Choppaddi | `https://mainnet.choppaddi.com` or same API if shared |
| `VITE_BACKEND_URL_CHOPPADDI` | Backend base for Choppaddi | Same as above if one backend serves both |
| `VITE_APP_NAME_CHOPPADDI` | App name in header/splash | `Choppaddi Rider App` |
| `VITE_BUCKET_URL_CHOPPADDI` | Optional different bucket | Choppaddi S3/bucket URL if needed |
| `VITE_STORAGE_URL_CHOPPADDI` | Optional different storage | e.g. `https://storage.choppaddi.com` if needed |

**Note:** If FastBuka and Choppaddi share the same API and storage, you can leave `VITE_API_BASE_URL_CHOPPADDI` / `VITE_BACKEND_URL_CHOPPADDI` unset and in code fall back to the same `VITE_API_BASE_URL` / `VITE_BACKEND_URL` when Choppaddi is detected but the _CHOPPADDI variant is missing. That way one build still works with a single backend.

**API keys:** If the same API serves both brands, you may keep using the same `VITE_API_PUBLIC` / `VITE_API_SECRET`. If Choppaddi ever has its own API keys, add `VITE_API_PUBLIC_CHOPPADDI` and `VITE_API_SECRET_CHOPPADDI` and select them in the config module when `isChoppaddi()` is true.

---

## 5. Code Pattern Summary (Rider)

- **One module:** e.g. `src/config/app-urls.ts` (or `src/lib/app-urls.ts`).
- **One detector:** `isChoppaddi()` using `window.location.hostname.includes("choppaddi.com")`.
- **Getters for every value that can differ by brand:** API URL, app name, brand name, storage URL, bucket URL, logo; each getter uses `isChoppaddi()` and returns Choppaddi env or FastBuka env (with sensible defaults).
- **Rest of app:** Uses only these getters (and optionally context), not raw env for brand-specific behaviour.

This matches the www.fastbuka.com approach and keeps multi-domain logic in one place.

---

## 6. Checklist for the Developer

- [ ] Add `src/config/app-urls.ts` (or equivalent) with `isChoppaddi()` and `getEnv()`.
- [ ] Implement getters: `getApiBaseUrl()`, `getBackendUrl()`, `getAppName()`, `getBrandName()`, and optionally `getBucketUrl()`, `getStorageUrl()`, `getLogoPath()` / `getLogoUrl()`.
- [ ] Replace direct use of `import.meta.env.VITE_API_BASE_URL` / `VITE_BACKEND_URL` with `getApiBaseUrl()` / `getBackendUrl()` (or single getter if they are the same).
- [ ] Replace app name / title usage with `getAppName()` or `getBrandName()`.
- [ ] Add Choppaddi env vars to deployment (e.g. `VITE_APP_NAME_CHOPPADDI`, and optionally API/storage overrides).
- [ ] (Optional) Add React context for brand/app name and API base URL so screens don’t need to import the config everywhere.
- [ ] Test by opening the app on a FastBuka domain and a Choppaddi domain (or by temporarily mocking `window.location.hostname`) and confirm branding and API base URL switch correctly.

---

## 7. Reference File (www.fastbuka.com)

For full reference, see in **www.fastbuka.com**:

- **`src/lib/app-urls.ts`** — domain detection, getters, and env handling.
- **`src/app/layout.tsx`** — use of `getLogoPathForHost(host)`, `getBrandNameForHost(host)` for SSR.
- **`src/components/Footer.tsx`** — use of `getSiteUrl()`, `getVendorUrl()`, `getSupportEmail()`, and brand name.
- **`src/contexts/BrandNameContext.tsx`** and **`src/contexts/LogoPathContext.tsx`** — client-side brand and logo.

The Rider app only needs the **client-side** parts (no `*ForHost(host)` unless you add SSR later).
