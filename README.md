# Rentellor React Frontend — Full Project Documentation

## 1. Purpose

This document explains the uploaded Rentellor React frontend in beginner-friendly language.

**Source analyzed:** `frontend rentellor react(1).zip`

The project is a large rental/property marketplace frontend with public user flows, property discovery, authentication, owner/broker management, leads, wallet/plans/payment features, maps/media, and an admin application.

> **Important:** This document describes the frontend code found in the uploaded ZIP. Backend/database internals are not included unless exposed through frontend API calls.

---

# 2. Project in One Picture

```text
                    RENTELLOR
                        |
          +-------------+-------------+
          |                           |
       USER APP                    ADMIN APP
          |                           |
    +-----+------+             +------+------+
    |     |      |             |      |      |
 Search Property Auth        Users Properties Leads
    |     |      |             |      |      |
    +-----+------+             +------+------+
          |                           |
          +-------------+-------------+
                        |
                  API SERVICES
                        |
                      AXIOS
                        |
                   BACKEND API
                        |
                    DATABASE
```

The most important idea is:

**React UI → state → API service → backend → response → UI**

---

# 3. Technology Stack

The project uses:

- **React** — UI framework
- **React DOM** — renders React in browser
- **React Router** — routes/pages
- **Axios** — API requests
- **Zustand** — global client state
- **TanStack React Query** — server-state/cache
- **Google Maps React integration** — maps/location
- **Recharts** — charts
- **Browser image compression** — image upload optimization
- **FFmpeg** — media/video processing where used
- **Tailwind/CSS** — styling

## Package scripts

```json
{
  "dev": "vite",
  "build": "vite build",
  "lint": "eslint .",
  "preview": "vite preview"
}
```

## Main dependencies

```text
- @ffmpeg/ffmpeg: ^0.12.15
- @ffmpeg/util: ^0.12.2
- @react-google-maps/api: ^2.20.8
- @tanstack/react-query: ^5.101.1
- @tanstack/react-query-devtools: ^5.101.1
- axios: ^1.17.0
- bootstrap: ^5.3.8
- browser-image-compression: ^2.0.2
- csv-writer: ^1.6.0
- lucide-react: ^1.17.0
- pg: ^8.22.0
- react: ^19.2.6
- react-dom: ^19.2.6
- react-hot-toast: ^2.6.0
- react-icons: ^5.6.0
- react-idle-timer: ^5.7.3
- react-router-dom: ^7.16.0
- recharts: ^2.15.4
- sweetalert2: ^11.26.25
- xlsx: ^0.18.5
- zustand: ^5.0.14
```

## Dev dependencies

```text
- @eslint/js: ^10.0.1
- @ffmpeg/core: ^0.12.6
- @ffmpeg/core-mt: ^0.12.6
- @types/react: ^19.2.14
- @types/react-dom: ^19.2.3
- @vitejs/plugin-react: ^6.0.1
- autoprefixer: ^10.5.0
- eslint: ^10.3.0
- eslint-plugin-react-hooks: ^7.1.1
- eslint-plugin-react-refresh: ^0.5.2
- globals: ^17.6.0
- postcss: ^8.5.15
- tailwindcss: ^3.4.19
- vite: ^8.0.12
```

---

# 4. Source Structure

The source tree is:

```text
└── frontend rentellor react
    └── rentellor-react
        ├── node_modules
        │   ├── @babel
        │   │   └── core
        │   │       └── src
        │   │           ├── config
        │   │           │   ├── files
        │   │           │   │   ├── index-browser.ts
        │   │           │   │   └── index.ts
        │   │           │   ├── resolve-targets-browser.ts
        │   │           │   └── resolve-targets.ts
        │   │           ├── transform-file-browser.ts
        │   │           ├── transform-file.ts
        │   │           └── transformation
        │   │               ├── read-input-source-map-file-browser.ts
        │   │               └── read-input-source-map-file.ts
        │   ├── @eslint
        │   │   └── js
        │   │       └── src
        │   │           ├── configs
        │   │           │   ├── eslint-all.js
        │   │           │   └── eslint-recommended.js
        │   │           └── index.js
        │   ├── @googlemaps
        │   │   └── js-api-loader
        │   │       └── src
        │   │           ├── index.test.ts
        │   │           └── index.ts
        │   ├── @humanfs
        │   │   ├── core
        │   │   │   └── src
        │   │   │       ├── errors.js
        │   │   │       ├── hfs.js
        │   │   │       ├── index.js
        │   │   │       └── path.js
        │   │   ├── node
        │   │   │   └── src
        │   │   │       ├── index.js
        │   │   │       └── node-hfs.js
        │   │   └── types
        │   │       └── src
        │   │           └── hfs-types.ts
        │   ├── @humanwhocodes
        │   │   └── module-importer
        │   │       └── src
        │   │           ├── module-importer.cjs
        │   │           └── module-importer.js
        │   ├── @jridgewell
        │   │   ├── gen-mapping
        │   │   │   └── src
        │   │   │       ├── gen-mapping.ts
        │   │   │       ├── set-array.ts
        │   │   │       ├── sourcemap-segment.ts
        │   │   │       └── types.ts
        │   │   ├── remapping
        │   │   │   └── src
        │   │   │       ├── build-source-map-tree.ts
        │   │   │       ├── remapping.ts
        │   │   │       ├── source-map-tree.ts
        │   │   │       ├── source-map.ts
        │   │   │       └── types.ts
        │   │   ├── sourcemap-codec
        │   │   │   └── src
        │   │   │       ├── scopes.ts
        │   │   │       ├── sourcemap-codec.ts
        │   │   │       ├── strings.ts
        │   │   │       └── vlq.ts
        │   │   └── trace-mapping
        │   │       └── src
        │   │           ├── binary-search.ts
        │   │           ├── by-source.ts
        │   │           ├── flatten-map.ts
        │   │           ├── resolve.ts
        │   │           ├── sort.ts
        │   │           ├── sourcemap-segment.ts
        │   │           ├── strip-filename.ts
        │   │           ├── trace-mapping.ts
        │   │           └── types.ts
        │   ├── @react-google-maps
        │   │   ├── api
        │   │   │   └── src
        │   │   │       ├── components
        │   │   │       │   ├── addons
        │   │   │       │   │   ├── GoogleMarkerClusterer.stories.tsx
        │   │   │       │   │   ├── GoogleMarkerClusterer.tsx
        │   │   │       │   │   ├── InfoBox.md
        │   │   │       │   │   ├── InfoBox.tsx
        │   │   │       │   │   ├── MarkerClusterer.md
        │   │   │       │   │   ├── MarkerClusterer.stories.tsx
        │   │   │       │   │   ├── MarkerClusterer.tsx
        │   │   │       │   │   └── MarkerClustererF.stories.tsx
        │   │   │       │   ├── directions
        │   │   │       │   │   ├── DirectionsRenderer.md
        │   │   │       │   │   ├── DirectionsRenderer.tsx
        │   │   │       │   │   └── DirectionsService.tsx
        │   │   │       │   ├── distance-matrix
        │   │   │       │   │   └── DistanceMatrixService.tsx
        │   │   │       │   ├── dom
        │   │   │       │   │   ├── dom-helper.ts
        │   │   │       │   │   ├── Overlay.tsx
        │   │   │       │   │   ├── OverlayView.md
        │   │   │       │   │   ├── OverlayView.stories.tsx
        │   │   │       │   │   └── OverlayView.tsx
        │   │   │       │   ├── drawing
        │   │   │       │   │   ├── Circle.md
        │   │   │       │   │   ├── Circle.tsx
        │   │   │       │   │   ├── Data.md
        │   │   │       │   │   ├── Data.tsx
        │   │   │       │   │   ├── DrawingManager.md
        │   │   │       │   │   ├── DrawingManager.tsx
        │   │   │       │   │   ├── InfoWindow.md
        │   │   │       │   │   ├── InfoWindow.tsx
        │   │   │       │   │   ├── Marker.md
        │   │   │       │   │   ├── Marker.tsx
        │   │   │       │   │   ├── Polygon.md
        │   │   │       │   │   ├── Polygon.tsx
        │   │   │       │   │   ├── Polyline.md
        │   │   │       │   │   ├── Polyline.tsx
        │   │   │       │   │   ├── Rectangle.md
        │   │   │       │   │   └── Rectangle.tsx
        │   │   │       │   ├── heatmap
        │   │   │       │   │   ├── HeatmapLayer.md
        │   │   │       │   │   └── HeatmapLayer.tsx
        │   │   │       │   ├── kml
        │   │   │       │   │   ├── KmlLayer.md
        │   │   │       │   │   └── KmlLayer.tsx
        │   │   │       │   ├── maps
        │   │   │       │   │   ├── BicyclingLayer.md
        │   │   │       │   │   ├── BicyclingLayer.tsx
        │   │   │       │   │   ├── TrafficLayer.md
        │   │   │       │   │   ├── TrafficLayer.tsx
        │   │   │       │   │   ├── TransitLayer.md
        │   │   │       │   │   └── TransitLayer.tsx
        │   │   │       │   ├── overlays
        │   │   │       │   │   ├── GroundOverlay.md
        │   │   │       │   │   └── GroundOverlay.tsx
        │   │   │       │   ├── places
        │   │   │       │   │   ├── Autocomplete.md
        │   │   │       │   │   ├── Autocomplete.tsx
        │   │   │       │   │   ├── StandaloneSearchBox.md
        │   │   │       │   │   └── StandaloneSearchBox.tsx
        │   │   │       │   └── streetview
        │   │   │       │       ├── StreetViewPanorama.md
        │   │   │       │       ├── StreetViewPanorama.tsx
        │   │   │       │       ├── StreetViewService.md
        │   │   │       │       └── StreetViewService.tsx
        │   │   │       ├── docs
        │   │   │       │   ├── docs-api-key.ts
        │   │   │       │   ├── DocsApiKeyInput.tsx
        │   │   │       │   ├── favicon.ico
        │   │   │       │   ├── getting-started.md
        │   │   │       │   ├── introduction.md
        │   │   │       │   └── ScriptLoaded.tsx
        │   │   │       ├── GoogleMap.md
        │   │   │       ├── GoogleMap.stories.tsx
        │   │   │       ├── GoogleMap.tsx
        │   │   │       ├── index.ts
        │   │   │       ├── LoadScript.tsx
        │   │   │       ├── LoadScriptNext.md
        │   │   │       ├── LoadScriptNext.tsx
        │   │   │       ├── map-context.ts
        │   │   │       ├── setup-tests.js
        │   │   │       ├── types.tsx
        │   │   │       ├── useGoogleMap.md
        │   │   │       ├── useJsApiLoader.md
        │   │   │       ├── useJsApiLoader.tsx
        │   │   │       ├── useLoadScript.md
        │   │   │       ├── useLoadScript.tsx
        │   │   │       ├── utils
        │   │   │       │   ├── foreach.ts
        │   │   │       │   ├── helper.ts
        │   │   │       │   ├── injectscript.ts
        │   │   │       │   ├── isbrowser.ts
        │   │   │       │   ├── make-load-script-url.ts
        │   │   │       │   ├── noop.ts
        │   │   │       │   ├── prevent-google-fonts.ts
        │   │   │       │   └── reduce.ts
        │   │   │       └── __tests__
        │   │   │           ├── components
        │   │   │           │   └── circle.test.tsx
        │   │   │           └── utils
        │   │   │               ├── helper.test.ts
        │   │   │               └── injectscript.test.ts
        │   │   ├── infobox
        │   │   │   └── src
        │   │   │       ├── index.ts
        │   │   │       ├── InfoBox.tsx
        │   │   │       └── types.tsx
        │   │   └── marker-clusterer
        │   │       └── src
        │   │           ├── Cluster.tsx
        │   │           ├── Clusterer.tsx
        │   │           ├── ClusterIcon.tsx
        │   │           ├── index.ts
        │   │           ├── types.tsx
        │   │           └── __tests__
        │   │               └── clusterer.test.ts
        │   ├── @tanstack
        │   │   ├── query-core
        │   │   │   └── src
        │   │   │       ├── environmentManager.ts
        │   │   │       ├── focusManager.ts
        │   │   │       ├── hydration.ts
        │   │   │       ├── index.ts
        │   │   │       ├── infiniteQueryBehavior.ts
        │   │   │       ├── infiniteQueryObserver.ts
        │   │   │       ├── mutation.ts
        │   │   │       ├── mutationCache.ts
        │   │   │       ├── mutationObserver.ts
        │   │   │       ├── notifyManager.ts
        │   │   │       ├── onlineManager.ts
        │   │   │       ├── queriesObserver.ts
        │   │   │       ├── query.ts
        │   │   │       ├── queryCache.ts
        │   │   │       ├── queryClient.ts
        │   │   │       ├── queryObserver.ts
        │   │   │       ├── removable.ts
        │   │   │       ├── retryer.ts
        │   │   │       ├── streamedQuery.ts
        │   │   │       ├── subscribable.ts
        │   │   │       ├── thenable.ts
        │   │   │       ├── timeoutManager.ts
        │   │   │       ├── types.ts
        │   │   │       └── utils.ts
        │   │   ├── query-devtools
        │   │   │   └── src
        │   │   │       ├── constants.ts
        │   │   │       ├── contexts
        │   │   │       │   ├── index.ts
        │   │   │       │   ├── PiPContext.tsx
        │   │   │       │   ├── QueryDevtoolsContext.ts
        │   │   │       │   └── ThemeContext.ts
        │   │   │       ├── Devtools.tsx
        │   │   │       ├── DevtoolsComponent.tsx
        │   │   │       ├── DevtoolsPanelComponent.tsx
        │   │   │       ├── Explorer.tsx
        │   │   │       ├── icons
        │   │   │       │   └── index.tsx
        │   │   │       ├── index.ts
        │   │   │       ├── TanstackQueryDevtools.tsx
        │   │   │       ├── TanstackQueryDevtoolsPanel.tsx
        │   │   │       ├── theme.ts
        │   │   │       └── utils.tsx
        │   │   ├── react-query
        │   │   │   ├── build
        │   │   │   │   └── codemods
        │   │   │   │       └── src
        │   │   │   │           ├── utils
        │   │   │   │           │   ├── index.cjs
        │   │   │   │           │   └── transformers
        │   │   │   │           │       ├── query-cache-transformer.cjs
        │   │   │   │           │       ├── query-client-transformer.cjs
        │   │   │   │           │       └── use-query-like-transformer.cjs
        │   │   │   │           ├── v4
        │   │   │   │           │   ├── key-transformation.cjs
        │   │   │   │           │   ├── replace-import-specifier.cjs
        │   │   │   │           │   └── utils
        │   │   │   │           │       └── replacers
        │   │   │   │           │           └── key-replacer.cjs
        │   │   │   │           └── v5
        │   │   │   │               ├── is-loading
        │   │   │   │               │   └── is-loading.cjs
        │   │   │   │               ├── keep-previous-data
        │   │   │   │               │   ├── keep-previous-data.cjs
        │   │   │   │               │   ├── README.md
        │   │   │   │               │   └── utils
        │   │   │   │               │       └── already-has-placeholder-data-property.cjs
        │   │   │   │               ├── remove-overloads
        │   │   │   │               │   ├── remove-overloads.cjs
        │   │   │   │               │   ├── transformers
        │   │   │   │               │   │   ├── filter-aware-usage-transformer.cjs
        │   │   │   │               │   │   └── query-fn-aware-usage-transformer.cjs
        │   │   │   │               │   └── utils
        │   │   │   │               │       ├── index.cjs
        │   │   │   │               │       └── unknown-usage-error.cjs
        │   │   │   │               ├── rename-hydrate
        │   │   │   │               │   └── rename-hydrate.cjs
        │   │   │   │               └── rename-properties
        │   │   │   │                   └── rename-properties.cjs
        │   │   │   └── src
        │   │   │       ├── errorBoundaryUtils.ts
        │   │   │       ├── HydrationBoundary.tsx
        │   │   │       ├── index.ts
        │   │   │       ├── infiniteQueryOptions.ts
        │   │   │       ├── IsRestoringProvider.ts
        │   │   │       ├── mutationOptions.ts
        │   │   │       ├── QueryClientProvider.tsx
        │   │   │       ├── QueryErrorResetBoundary.tsx
        │   │   │       ├── queryOptions.ts
        │   │   │       ├── suspense.ts
        │   │   │       ├── types.ts
        │   │   │       ├── useBaseQuery.ts
        │   │   │       ├── useInfiniteQuery.ts
        │   │   │       ├── useIsFetching.ts
        │   │   │       ├── useMutation.ts
        │   │   │       ├── useMutationState.ts
        │   │   │       ├── usePrefetchInfiniteQuery.tsx
        │   │   │       ├── usePrefetchQuery.tsx
        │   │   │       ├── useQueries.ts
        │   │   │       ├── useQuery.ts
        │   │   │       ├── useSuspenseInfiniteQuery.ts
        │   │   │       ├── useSuspenseQueries.ts
        │   │   │       └── useSuspenseQuery.ts
        │   │   └── react-query-devtools
        │   │       └── src
        │   │           ├── index.ts
        │   │           ├── production.ts
        │   │           ├── ReactQueryDevtools.tsx
        │   │           └── ReactQueryDevtoolsPanel.tsx
        │   ├── agent-base
        │   │   ├── dist
        │   │   │   └── src
        │   │   │       ├── index.d.ts
        │   │   │       ├── index.js
        │   │   │       ├── index.js.map
        │   │   │       ├── promisify.d.ts
        │   │   │       ├── promisify.js
        │   │   │       └── promisify.js.map
        │   │   └── src
        │   │       ├── index.ts
        │   │       └── promisify.ts
        │   ├── bootstrap
        │   │   └── js
        │   │       └── src
        │   │           ├── alert.js
        │   │           ├── base-component.js
        │   │           ├── button.js
        │   │           ├── carousel.js
        │   │           ├── collapse.js
        │   │           ├── dom
        │   │           │   ├── data.js
        │   │           │   ├── event-handler.js
        │   │           │   ├── manipulator.js
        │   │           │   └── selector-engine.js
        │   │           ├── dropdown.js
        │   │           ├── modal.js
        │   │           ├── offcanvas.js
        │   │           ├── popover.js
        │   │           ├── scrollspy.js
        │   │           ├── tab.js
        │   │           ├── toast.js
        │   │           ├── tooltip.js
        │   │           └── util
        │   │               ├── backdrop.js
        │   │               ├── component-functions.js
        │   │               ├── config.js
        │   │               ├── focustrap.js
        │   │               ├── index.js
        │   │               ├── sanitizer.js
```

For a beginner, focus mainly on:

```text
src/
├── components/   → reusable UI
├── pages/        → full screens
├── services/     → backend/API calls
├── stores/       → global state
├── context/      → shared state/context
├── hooks/        → reusable logic
├── utils/        → helper functions
└── admin/        → admin application
```

Ignore `node_modules` initially.

---

# 5. `main.jsx` — Starting Point

Think of `main.jsx` as:

> **The ON button of the React website.**

It normally:

1. Finds the HTML root.
2. Creates the React root.
3. Loads the application.
4. Loads global styles/providers.

Mental model:

```text
index.html
   ↓
main.jsx
   ↓
React application
```

---

# 6. `App.jsx` — Traffic Controller

`App.jsx` is where the main application routing/layout logic is organized.

Think:

> **URL decides which page React should display.**

Example:

```text
/                    → Home
/properties          → Property listing
/property/:id        → Property details
/profile             → User profile
/manage/...           → Owner/management area
/admin/...            → Admin area
```

Important React Router concepts:

- `BrowserRouter`
- `Routes`
- `Route`
- `Link`
- `Navigate`
- `useNavigate`
- `useParams`
- `Outlet`

---

# 7. Pages vs Components

This is one of the most important concepts.

### Page

A complete screen.

Example:

```text
Properties.jsx
```

### Component

A reusable piece of a screen.

Example:

```text
PropertyCard.jsx
```

Think:

```text
Page
 ├── Header
 ├── Search
 ├── PropertyCard
 ├── PropertyCard
 └── Footer
```

The same `PropertyCard` can display 100 properties.

---

# 8. Home Page

The Home page is the entry point.

Typical responsibilities:

- Main search
- City/locality discovery
- Property discovery
- Navigation
- Promotional sections
- Calls to action

Do not try to understand every homepage component first.

Start with:

```text
Home
 ↓
Search
 ↓
Property cards
```

---

# 9. Property Search

Search is one of the most important systems.

The architecture is approximately:

```text
User types
   ↓
Search component
   ↓
SearchContext/state
   ↓
Filter/keyword processing
   ↓
Search API
   ↓
Backend
   ↓
Property results
```

The search system can deal with concepts such as:

- City
- Locality
- BHK
- Property type
- Commercial property
- PG/hostel
- Other filters

A useful learning order is:

```text
SearchBar
   ↓
SearchContext
   ↓
search.api
   ↓
Properties page
```

---

# 10. Property Cards

A property card is a reusable UI component.

It can show:

- Image
- Property type
- Location
- Rent
- Furnishing
- Amenities
- Wishlist
- Quick actions
- Link to details

Conceptually:

```text
API property object
       ↓
PropertyCard
       ↓
Visual card
```

If rent is wrong, trace:

```text
PropertyCard
 ↓
property prop
 ↓
API response
 ↓
backend data
```

---

# 11. Property Details

Property details are split into multiple pieces rather than one giant file.

Typical structure:

```text
PropertyDetails
 ├── Header
 ├── Gallery/media
 ├── Basic information
 ├── Amenities
 ├── Nearby locations
 ├── Tabs
 ├── Sidebar
 ├── Similar properties
 └── Owner/contact actions
```

Your screenshot's:

```text
1BHK Draft Property
Knowledge Park / Greater Noida
₹9,089/month
Amenities
Nearby
Owner
```

belongs to this product area.

---

# 12. Monthly Living Cost Calculator

### Important finding

The exact calculator UI from the screenshot — including the full expense selector such as:

- Electricity
- Water
- Internet
- Food
- Transport
- Maintenance
- Gas
- Maid

was **not found as a clearly matching implementation in the uploaded source scan**.

Therefore, do not assume that screenshot is already integrated into this ZIP.

If you want to add it, a clean architecture would be:

```text
PropertyDetails
      ↓
"Estimate your total monthly living cost"
      ↓
LivingCostModal
      ↓
Lifestyle + expenses
      ↓
Calculation/API
      ↓
Cost breakdown
      ↓
Monthly total
```

Suggested future components:

```text
components/livingCost/
├── LivingCostModal.jsx
├── LifestyleSelector.jsx
├── ExpenseCard.jsx
├── CostBreakdown.jsx
└── CostSummary.jsx
```

---

# 13. Authentication

The project contains a complete authentication flow.

Typical flow:

```text
Phone number
    ↓
Send OTP
    ↓
OTP modal
    ↓
Verify OTP
    ↓
Backend
    ↓
Access token / user
    ↓
Auth store
    ↓
Logged-in UI
```

Important areas include:

- Auth modal
- OTP modal
- Auth API
- Auth store
- Protected routes
- Axios authentication

---

# 14. Auth Store

The auth store is global state for login/user information.

Think:

```text
authStore
 ├── user
 ├── token/session
 ├── loading
 ├── login
 ├── logout
 └── authentication checks
```

Beginner translation:

> **authStore = app ka login register**

---

# 15. Protected Routes

Protected route means:

```text
Is user authenticated?
       |
   +---+---+
   |       |
  YES      NO
   |       |
 Page     Login
```

Used for private areas such as:

- Profile
- Owner dashboard
- Property management
- Leads
- Wallet
- Plans
- Admin

---

# 16. Access Token and Refresh Token

The frontend uses authentication information when making protected requests.

Concept:

```text
Login
 ↓
Access token
 ↓
API request
 ↓
Authorization header
```

If the access token expires, the API layer may use the refresh token to obtain a new token and retry the request.

This is why you may see Axios interceptors.

---

# 17. Zustand

Zustand is global client-side state.

Examples:

```text
Authentication
Wishlist
User information
Shared UI state
```

Think:

> **Zustand = browser/app ka shared memory**

Without it, data may have to be passed through many components.

---

# 18. Context API

Context allows multiple components to share data.

Search is a major example.

Concept:

```text
SearchProvider
    |
    +-- SearchBar
    +-- Filters
    +-- Results
    +-- Other components
```

---

# 19. Zustand vs React Query

Very important distinction:

### Zustand

For client/browser state:

```text
login state
wishlist state
UI preferences
```

### React Query

For server/API data:

```text
properties
leads
plans
notifications
```

Easy memory trick:

```text
Zustand = app state
React Query = server state
```

---

# 20. API Services

The project separates backend communication into API modules.

Common business areas include:

```text
Auth
Properties
Search
Locations
Leads
Payments
Wallet
Plans
Wishlist
Notifications
Listings
```

Architecture:

```text
Button / page
    ↓
API service function
    ↓
Axios
    ↓
Backend
    ↓
Response
```

This is good because API code does not need to be duplicated in every UI component.

---

# 21. Axios

Axios is the HTTP client.

Think:

> **Axios = React se backend ko request bhejne wali gaadi**

Example concepts:

```text
GET     → data lena
POST    → new data banana
PUT/PATCH → update
DELETE  → remove
```

---

# 22. API Response

A request generally looks like:

```text
React
 ↓
GET /properties
 ↓
Backend
 ↓
JSON response
 ↓
setState / React Query
 ↓
UI updates
```

When debugging API problems, check browser:

```text
F12
 → Network
```

---

# 23. Environment Variables

Vite frontend variables normally use:

```text
VITE_
```

prefix.

Examples can include:

```text
VITE_API_BASE_URL
VITE_GOOGLE_MAPS_API_KEY
```

Important:

> Anything exposed to frontend code is not a secret.

Never put database passwords or private server credentials in frontend `.env`.

---

# 24. Owner / Broker Portal

The project has a separate owner/management product area.

Business areas include:

```text
Dashboard
Properties
Pending properties
Post Property
Drafts
Leads
Reports
Wallet
Plans
Listing management
```

Typical owner workflow:

```text
Owner
 ↓
Create property
 ↓
Save draft
 ↓
Add media
 ↓
Preview
 ↓
Submit
 ↓
Review/approval
 ↓
Published
 ↓
Tenant enquiry
 ↓
Lead
```

---

# 25. Post Property

Post-property is a large workflow.

Conceptually:

```text
Property type
 ↓
Location
 ↓
Basic details
 ↓
Property details
 ↓
Rent/pricing
 ↓
Amenities
 ↓
Images/videos
 ↓
Preview
 ↓
Draft / Submit
```

The project contains separate components for form workspace, progress/sidebar, property/rent details, preview, and drafts.

---

# 26. Draft System

A draft allows the owner to leave the form and continue later.

Think:

```text
Owner starts
 ↓
Save draft
 ↓
Leave page
 ↓
Come back
 ↓
Continue draft
```

The frontend uses browser storage/state for draft-related information where implemented.

---

# 27. Media System

Media features include concepts such as:

- Image selection
- Image compression
- Video processing
- Preview
- Gallery
- Lightbox
- Media editing

Why compress?

```text
5 MB phone image
 ↓
compress
 ↓
smaller upload
 ↓
faster website
```

---

# 28. Google Maps

Maps support location-based functionality.

Possible uses:

- Property location
- Map picker
- Nearby places
- Map preview
- Location selection

Flow:

```text
User selects location
 ↓
Map component
 ↓
coordinates/address
 ↓
property form/API
```

---

# 29. Wishlist

Wishlist is the property save system.

Flow:

```text
Heart click
 ↓
Wishlist state
 ↓
Wishlist API
 ↓
Backend
```

UI:

```text
♡ = not saved
♥ = saved
```

---

# 30. Leads

A lead means:

> Someone is interested in a property.

Example:

```text
Tenant
 ↓
Contact Owner
 ↓
Lead created
 ↓
Owner receives lead
 ↓
Owner contacts tenant
 ↓
Status changes
```

Possible statuses include:

```text
OPEN
CONTACTED
CLOSED
```

---

# 31. Lead Management

Owner lead management can contain:

- Inbox
- Search
- Filters
- Date filters
- Details
- Status
- Export

This is basically a lightweight CRM.

---

# 32. Wallet / Coins

The project contains wallet/coin functionality.

Possible data:

```text
Available coins
Granted coins
Used coins
Transactions
Contact unlocks
Approval holds
```

Business model example:

```text
Owner gets coins
 ↓
Owner unlocks a lead
 ↓
Coins deducted
 ↓
Transaction recorded
```

Exact business pricing should always be verified with backend/business rules before modifying it.

---

# 33. Plans

Plan-related functionality supports monetization.

Potential areas:

- Listing plans
- Owner plans
- Broker plans
- Lead packs
- Coin purchases
- Listing boosts

Generic flow:

```text
Select plan
 ↓
Create payment order
 ↓
Payment gateway
 ↓
Verify payment
 ↓
Activate plan/coins
```

---

# 34. Payments

Payment code should be understood as:

```text
Frontend
 ↓
Create order
 ↓
Payment gateway
 ↓
Success
 ↓
Backend verification
 ↓
Database/business update
```

Important:

> Never trust the frontend alone as proof of payment. Payment must be verified server-side.

---

# 35. Notifications

Notification functionality can communicate:

- New leads
- Property status
- Payments
- Plans
- Admin messages
- System messages

Concept:

```text
Backend event
 ↓
Notification API
 ↓
Frontend
 ↓
Notification UI
```

---

# 36. Location System

A rental marketplace depends heavily on structured location data.

Possible levels:

```text
City
 ↓
Region
 ↓
Locality
 ↓
Society
 ↓
Landmark
```

These support:

- Search
- Filters
- Property classification
- Maps
- Nearby places
- SEO

---

# 37. Admin Application

The admin application is a separate management surface.

Major areas found in the project include concepts for:

```text
Dashboard
Users
Brokers
Properties
Pending properties
Draft properties
Bulk upload
Leads
Payments
Reports
Notifications
Cities
Regions
Societies
Landmarks
Plans
Audit logs
Settings
System status
```

Admin is the last area a beginner should study.

---

# 38. Admin Property Approval

Typical marketplace workflow:

```text
Owner submits property
        ↓
Pending
        ↓
Admin review
        ↓
Approve / Reject
        ↓
Published / Returned
```

This is important because marketplace content needs moderation.

---

# 39. Bulk Upload

Bulk upload usually means:

```text
CSV/file
 ↓
Upload
 ↓
Validate
 ↓
Preview/errors
 ↓
Import
```

Do not import production data without validation and backup procedures.

---

# 40. Reports

Reports summarize business/operational information.

Possible areas:

- Properties
- Users
- Leads
- Payments
- Performance
- Activity

The exact business definitions must be taken from the corresponding admin page/API.

---

# 41. Audit Logs

Audit logs answer:

> Who changed what and when?

Example:

```text
Admin
 ↓
Changed property status
 ↓
Approved
 ↓
Timestamp
```

Useful for security, debugging, and accountability.

---

# 42. CSS / UI

The project contains both utility-style and traditional CSS approaches.

When changing UI:

```text
Find page
 ↓
Find component
 ↓
Find className
 ↓
Find CSS/Tailwind rule
 ↓
Change
 ↓
Test desktop
 ↓
Test mobile
```

Do not rewrite all CSS just to fix one component.

---

# 43. Public Assets

`public/` contains static assets.

Possible contents:

- Images
- Logos
- Icons
- CSS
- JavaScript
- JSON
- Other static files

Remember:

```text
src/
= React source

public/
= directly served static assets
```

---

# 44. Legacy Code

The project contains older/non-React assets alongside the React application.

This means the project has likely evolved over time.

Do not delete old files just because they look unused.

Before deletion:

1. Search references.
2. Confirm unused.
3. Test.
4. Remove only after verification.

---

# 45. HTTP Status Codes

Know these:

| Code | Meaning |
|---|---|
| 200 | Success |
| 201 | Created |
| 400 | Bad request |
| 401 | Not authenticated |
| 403 | Not allowed |
| 404 | Not found |
| 409 | Conflict |
| 422 | Validation/business error |
| 500 | Server error |

---

# 46. Debugging a Bug

Always follow:

```text
1. Reproduce
2. F12
3. Console
4. Network
5. Find component
6. Find API
7. Check request
8. Check response
9. Fix smallest area
10. Retest
```

---

# 47. Example: Wrong Rent

Trace:

```text
PropertyCard
 ↓
property object
 ↓
API response
 ↓
rent field
```

Question:

> Is backend sending wrong rent, or is React displaying it incorrectly?

Do not randomly edit multiple files.

---

# 48. Example: Login Bug

Trace:

```text
Login modal
 ↓
send OTP API
 ↓
OTP modal
 ↓
verify OTP API
 ↓
authStore
 ↓
ProtectedRoute
```

Use Network tab to inspect each request.

---

# 49. How to Add a New Feature

Use this sequence:

```text
1. Design UI
2. Create component
3. Add state
4. Create API service if needed
5. Connect API
6. Loading state
7. Error state
8. Add route if needed
9. Test
```

---

# 50. How to Add Living Cost to Your Property Page

Recommended future structure:

```text
src/components/livingCost/
├── LivingCostModal.jsx
├── LifestyleSelector.jsx
├── ExpenseCard.jsx
├── CostBreakdown.jsx
└── CostSummary.jsx

src/services/api/
└── livingCost.api.js
```

Integration:

```text
PropertyDetails
 ↓
Estimate total monthly living cost
 ↓
LivingCostModal
 ↓
City + lifestyle + selected expenses
 ↓
Calculation/API
 ↓
Total monthly cost
```

---

# 51. React Concepts You Must Learn

Before modifying this project confidently, learn:

### JavaScript

- `let`
- `const`
- Functions
- Arrays
- Objects
- `map`
- `filter`
- `find`
- Destructuring
- Spread operator
- Modules
- Promises
- `async/await`
- `try/catch`

### React

- Components
- JSX
- Props
- State
- `useState`
- `useEffect`
- Events
- Forms
- Conditional rendering
- Lists
- Hooks

### Routing

- Routes
- Dynamic routes
- `useParams`
- `useNavigate`
- Protected routes

### API

- HTTP
- REST
- GET
- POST
- PUT/PATCH
- DELETE
- Axios
- JSON
- Request/response
- Status codes

### Authentication

- JWT
- Access token
- Refresh token
- localStorage
- OTP
- Protected routes

### State

- Context
- Zustand
- React Query

---

# 52. Best File Learning Order

For **zero knowledge**, do NOT open hundreds of files randomly.

Study this order:

## Level 1

```text
package.json
main.jsx
App.jsx
```

## Level 2

```text
Home.jsx
Properties.jsx
PropertyCard.jsx
```

## Level 3

```text
SearchBar
SearchContext
search.api
```

## Level 4

```text
AuthModal
OtpModal
auth.api
authStore
ProtectedRoute
```

## Level 5

```text
PropertyDetails
PropertyHeader
PropertyTabs
Sidebar
```

## Level 6

```text
PostProperty
ManageProperties
ManageLeads
OwnerDashboard
```

## Level 7

```text
Wallet
Plans
Payments
```

## Level 8

```text
AdminApp
AdminLayout
Admin pages
```

---

# 53. What NOT to Learn First

Ignore initially:

```text
node_modules
package-lock.json
generated files
minified vendor files
FFmpeg internals
legacy scripts
unused assets
advanced admin reports
optimization internals
```

First understand the business flow.

---

# 54. The 7 Questions to Ask for Every File

Whenever you open a file, ask:

```text
1. What is this file?
2. Who imports it?
3. What does it render?
4. What data does it receive?
5. What state does it maintain?
6. Which API does it call?
7. What happens after the response?
```

If you can answer these seven questions, you understand that file.

---

# 55. The 5 Questions for Every API

Whenever you see an API function, ask:

```text
1. What URL?
2. GET/POST/PUT/DELETE?
3. What parameters/body?
4. What response?
5. Who uses the response?
```

---

# 56. `useState` in Simple Hindi

When you see:

```js
const [value, setValue] = useState(...)
```

think:

```text
value     = current value
setValue  = value change karne ka function
```

Example:

```text
isModalOpen
```

means:

> Modal open hai ya nahi.

`setIsModalOpen(true)`:

> Modal kholo.

---

# 57. `useEffect` in Simple Hindi

When you see:

```js
useEffect(() => Ellipsis, [something])
```

ask:

> **"Ye kaam page load ya kisi value ke change hone par automatically kyun ho raha hai?"**

Typical example:

```text
Page opens
 ↓
useEffect
 ↓
API call
 ↓
Properties loaded
 ↓
UI updates
```

---

# 58. Props in Simple Hindi

If parent does:

```jsx
<PropertyCard property=<class 'property'> />
```

then:

```text
property
```

is a prop.

Think:

> Parent component child ko information de raha hai.

---

# 59. Complete Project Flow

Remember this:

```text
                         RENTELLOR
                            |
              +-------------+-------------+
              |                           |
           USER APP                    ADMIN APP
              |                           |
       +------+------+              +-----+-----+
       |      |      |              |     |     |
    Search Property Auth          Users Properties Leads
       |      |      |              |     |     |
       +------+------+              +-----+-----+
              |                           |
              +-------------+-------------+
                            |
                      API SERVICES
                            |
                          AXIOS
                            |
                       BACKEND API
                            |
                         DATABASE
```

---

# 60. Feature Map

| Feature | Main purpose |
|---|---|
| Home | Entry/discovery |
| Search | Find properties |
| Properties | Browse results |
| Property Details | Full property information |
| Wishlist | Save properties |
| Auth | Login/OTP |
| Profile | User account |
| Post Property | Owner creates listing |
| Drafts | Continue later |
| Media | Photos/videos |
| Maps | Location |
| Leads | Customer enquiries |
| Owner Dashboard | Manage business |
| Wallet | Coins/credits |
| Plans | Monetization |
| Payments | Transactions |
| Notifications | User/system alerts |
| Admin | Marketplace management |
| Reports | Business data |
| Audit Logs | Change tracking |
| Locations | City/locality data |

---

# 61. Role-Based Understanding

Think about the system by role.

### Tenant/User

```text
Search
 ↓
View property
 ↓
Save
 ↓
Contact owner
 ↓
Lead
```

### Owner/Broker

```text
Create listing
 ↓
Manage listing
 ↓
Receive leads
 ↓
Unlock/manage contacts
 ↓
Plans/wallet
```

### Admin

```text
Manage users
 ↓
Review properties
 ↓
Manage leads/payments
 ↓
Manage locations/plans
 ↓
Reports/audit
```

---

# 62. Testing Matrix

Whenever you change a feature, test the relevant role.

| Feature | User | Owner | Broker | Admin |
|---|---:|---:|---:|---:|
| Search | ✅ | ✅ | ✅ | — |
| Property view | ✅ | ✅ | ✅ | Admin version |
| Wishlist | ✅ | depends | depends | — |
| Post property | — | ✅ | ✅ | Admin |
| Leads | Create | Manage | Manage | Monitor |
| Wallet | depends | ✅ | ✅ | Manage |
| Plans | depends | ✅ | ✅ | Manage |
| Approval | — | — | — | ✅ |

Actual permissions are ultimately controlled by backend authorization.

---

# 63. Development Workflow

Use:

```text
Get latest code
 ↓
Install dependencies
 ↓
Set environment variables
 ↓
Run dev server
 ↓
Make ONE small change
 ↓
Test
 ↓
Check Console
 ↓
Check Network
 ↓
Commit
```

Do not change ten unrelated things at once.

---

# 64. Production Safety

Before deployment:

- [ ] App starts successfully
- [ ] No unexpected console errors
- [ ] API calls work
- [ ] Login works
- [ ] Logout works
- [ ] Protected routes work
- [ ] Search works
- [ ] Property details work
- [ ] Images load
- [ ] Desktop checked
- [ ] Mobile checked
- [ ] Owner flow checked if affected
- [ ] Admin flow checked if affected
- [ ] Payment flow checked if affected
- [ ] Environment variables verified
- [ ] No private secrets committed

---

# 65. Beginner Learning Plan

## Phase 1 — JavaScript

Learn:

```text
variables
functions
arrays
objects
map
filter
find
destructuring
spread
import/export
async/await
try/catch
```

## Phase 2 — React

Learn:

```text
JSX
components
props
state
useState
useEffect
events
forms
lists
conditional rendering
```

## Phase 3 — Routing

Learn:

```text
Route
Link
Navigate
useNavigate
useParams
Protected routes
```

## Phase 4 — API

Learn:

```text
HTTP
REST
GET
POST
PUT
PATCH
DELETE
Axios
JSON
status codes
```

## Phase 5 — Auth

Learn:

```text
JWT
Access token
Refresh token
OTP
localStorage
Protected routes
```

## Phase 6 — State

Learn:

```text
Context
Zustand
React Query
```

## Phase 7 — Rentellor

Then study:

```text
Home
 ↓
Search
 ↓
Properties
 ↓
Property Details
 ↓
Auth
 ↓
Owner
 ↓
Leads
 ↓
Wallet/Plans
 ↓
Admin
```

---

# 66. Final Simple Explanation

If you are completely new to coding, remember:

### React

> Website ka UI banata hai.

### Component

> Reusable UI piece.

### Page

> Complete screen.

### Props

> Parent se child ko data.

### State

> Changing data.

### Context

> Shared data.

### Zustand

> App ka shared browser state.

### React Query

> Server/API data management.

### Axios

> Backend ko request bhejne ka tool.

### API

> Frontend aur backend ke beech communication.

### Token

> Login proof.

### Protected Route

> Private page protection.

### Service

> API calls ko organized rakhta hai.

### Owner Portal

> Owner/broker ka workspace.

### Lead

> Property enquiry/customer interest.

### Wallet

> Coins/credits.

### Plan

> Paid package/monetization.

### Admin

> Platform management.

---

# 67. Your Best Starting Point

Do not try to understand the entire codebase in one day.

Use this exact path:

```text
JavaScript
   ↓
React basics
   ↓
main.jsx
   ↓
App.jsx
   ↓
Home
   ↓
PropertyCard
   ↓
Search
   ↓
API
   ↓
Login
   ↓
Property Details
   ↓
Owner
   ↓
Admin
```

The target is not memorization.

The target is being able to answer:

> **"Where does this data come from, which component receives it, how is it displayed, which API changes it, and what happens after the response?"**

Once you can answer that, you are genuinely understanding the Rentellor codebase.

---

## 68. Project Complexity

| Area | Complexity |
|---|---|
| Basic React | 🟢 Medium |
| Routing | 🟢 Medium |
| Search | 🟡 High |
| Authentication | 🟡 High |
| Property details | 🟡 High |
| Owner portal | 🔴 High |
| Leads | 🟡 High |
| Wallet/payment | 🔴 High |
| Maps | 🟡 High |
| Media | 🔴 High |
| Admin | 🔴 Very High |
| Whole project | 🔴 Large production-style application |

**Bottom line:** This is not a beginner toy project. You do not need to understand all files before working on it. Learn one feature flow at a time.

