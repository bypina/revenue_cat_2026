# Clarity — Technical Documentation

This document describes the **tech stack**, **architecture**, and **RevenueCat implementation** for Clarity. RevenueCat is the centerpiece of our subscription and entitlement model.

---

## 1. Tech Stack

| Layer | Technology |
|-------|------------|
| **Framework** | React Native (Expo ~54, dev client) |
| **Language** | JavaScript (React 19) |
| **Navigation** | React Navigation 6 (native stack + bottom tabs) |
| **Backend / Auth** | Firebase (Auth, Firestore) |
| **Subscriptions & entitlements** | **RevenueCat** (`react-native-purchases` ^9.3) |
| **Local storage** | AsyncStorage (free tier, single device) |
| **Notifications** | Expo Notifications |
| **Location** | Expo Location (for location-based reminders) |
| **Maps** | Google Maps (Places-style autocomplete for custom locations) |
| **UI** | Custom components, Ionicons, LinearGradient, gesture handlers |

**Platforms:** iOS and Android (Expo Go for development; native builds for store and IAP).

---

## 2. High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           CLARITY APP (React Native)                      │
├─────────────────────────────────────────────────────────────────────────┤
│  Screens: Inbox (Ideas) │ Upcoming (Reminders) │ Profile (Account / Pro)  │
│  Navigation: Tabs (Upcoming, Ideas, Profile) + Stack + Modal (Auth)      │
├─────────────────────────────────────────────────────────────────────────┤
│  AuthContext (deviceId, firebaseUser, isPro, getUserId, updateProStatus) │
│       │                    │                      │                      │
│       │                    │                      └──────────────────────┼──► RevenueCat
│       │                    │                         (source of truth   │    (entitlements,
│       │                    │                          for isPro)        │     offerings,
│       │                    ▼                                             │     purchase/restore)
│       │             Firebase Auth (optional sign-in for Pro users)       │
│       ▼                                                                  │
│  dataService (unified API: reminders, ideas)                             │
│       │                                                                  │
│       ├── isPro + userId ──► Firebase (Firestore) for Pro, signed-in     │
│       └── !isPro or !signed-in ──► Local storage (AsyncStorage)         │
└─────────────────────────────────────────────────────────────────────────┘
```

**Design principle:** **RevenueCat is the single source of truth for Pro status.** Firebase stores a mirrored `isPro` flag for backend logic (e.g. which user doc to update), but the app never derives “is this user Pro?” from Firebase alone—only from RevenueCat entitlements.

---

## 3. RevenueCat as the Centerpiece

RevenueCat drives **what the user can do** (Pro vs free) and **how we present paywall and restore**. The flow is illustrated below.

### 3.1 Where RevenueCat Fits

```mermaid
flowchart LR
  subgraph App
    A[App.js] --> B[AuthContext]
    B --> C[revenueCatService]
    B --> D[ProfileScreen]
    D --> C
  end
  subgraph RevenueCat
    C --> E[Configure SDK]
    C --> F[getOfferings]
    C --> G[purchasePackage / restorePurchases]
    C --> H[getCustomerInfo / checkProStatus]
  end
  subgraph Stores
    E --> I[Apple App Store]
    G --> I
    E --> J[Google Play]
    G --> J
  end
  H --> B
  B --> K[isPro]
  K --> L[dataService: Firebase vs Local]
```

- **App.js** initializes RevenueCat on startup (`initRevenueCat()`).
- **AuthContext** holds `isPro`, calls `checkProStatus()` and `updateProStatus()`, and subscribes to RevenueCat’s `addCustomerInfoUpdateListener` so that purchase/restore/expiry updates flow into the UI immediately.
- **ProfileScreen** loads offerings via `getOfferings()`, and calls `purchasePackage()` / `restorePurchases()` for Subscribe and Restore. Pro status is refreshed with `updateProStatus()` after each action.
- **dataService** (and the rest of the app) uses `isPro` from AuthContext to choose Firebase vs local storage; they do not talk to RevenueCat directly.

### 3.2 RevenueCat Flow (Lifecycle)

```mermaid
sequenceDiagram
  participant App
  participant AuthContext
  participant revenueCatService
  participant RevenueCat
  participant Store

  App->>revenueCatService: initRevenueCat()
  revenueCatService->>RevenueCat: Purchases.configure(apiKey)
  RevenueCat->>Store: (SDK ready for IAP)

  App->>AuthContext: mount
  AuthContext->>revenueCatService: initRevenueCat() then addCustomerInfoUpdateListener
  AuthContext->>revenueCatService: updateProStatus() → checkProStatus()
  revenueCatService->>RevenueCat: getCustomerInfo()
  RevenueCat-->>revenueCatService: customerInfo.entitlements.active
  revenueCatService-->>AuthContext: hasPro (boolean)
  AuthContext->>AuthContext: setIsPro(hasPro)

  Note over ProfileScreen: User taps "Upgrade to Pro"
  ProfileScreen->>revenueCatService: getOfferings()
  revenueCatService->>RevenueCat: getOfferings()
  RevenueCat-->>ProfileScreen: current.availablePackages
  ProfileScreen->>revenueCatService: purchasePackage(firstPkg)
  revenueCatService->>RevenueCat: purchasePackage(pkg)
  RevenueCat->>Store: purchase flow
  Store-->>RevenueCat: receipt / token
  RevenueCat-->>revenueCatService: customerInfo (with active entitlement)
  RevenueCat->>AuthContext: customerInfoUpdateListener callback
  AuthContext->>revenueCatService: updateProStatus()
  AuthContext->>AuthContext: setIsPro(true)
  AuthContext->>Firebase: updateUser(uid, { isPro: true })
```

So: **init → listener → check Pro status → UI shows Pro/Free**. On purchase or restore, the listener fires, we call `updateProStatus()`, and we optionally mirror `isPro` to Firebase for the signed-in user.

### 3.3 RevenueCat Implementation Details

| Concern | Implementation |
|--------|-----------------|
| **SDK** | `react-native-purchases` (RevenueCat). Configured once per platform (iOS/Android API keys). |
| **Initialization** | `initRevenueCat()` in `App.js` on startup; also in AuthContext before setting up the listener. Skipped in Expo Go (no store). |
| **Pro check** | `checkProStatus()` uses `Purchases.getCustomerInfo()` and returns `true` if `entitlements.active` has any key. |
| **Offerings** | `getOfferings()` used in ProfileScreen to show current packages; first available package is used for “Subscribe”. |
| **Purchase** | `purchasePackage(rcPackage)`; after success, ProfileScreen calls `updateProStatus()` and the listener also runs. |
| **Restore** | `restorePurchases()` in ProfileScreen; then `updateProStatus()` so UI and Firebase stay in sync. |
| **Listener** | `Purchases.addCustomerInfoUpdateListener` in AuthContext: on any entitlement change, we run `updateProStatus()` (or set `isPro` false on expiry). |
| **Firebase mirror** | When `isPro` changes and user is signed in, we call `updateUser(uid, { isPro })` so backend/analytics can use it; we do **not** derive Pro from Firebase. |

### 3.4 Illustration: Pro vs Free Data Path

```mermaid
flowchart TB
  subgraph User
    U[User action: add idea / reminder]
  end
  U --> dataService
  dataService --> branch{isPro?}
  branch -->|Yes| Firebase[(Firestore)]
  branch -->|No| Local[(AsyncStorage)]
  isPro[isPro from AuthContext] --> branch
  AuthContext[AuthContext] --> isPro
  RevenueCat[RevenueCat entitlements] --> AuthContext
```

**Takeaway:** Every feature that depends on “Pro or not?” (e.g. cloud sync, real-time) gets `isPro` from AuthContext, which gets it from RevenueCat. No feature branch is driven by Firebase subscription state alone.

---

## 4. Architecture Summary

- **Single source of truth for subscriptions:** RevenueCat (entitlements + offerings + purchase/restore).
- **Auth:** Firebase Auth for optional email sign-in; used for Pro users who want cloud sync. Device ID used for anonymous/free usage.
- **Data:** Unified `dataService` that switches between Firebase and local storage based on `isPro` and signed-in user.
- **Pro propagation:** App startup and purchase/restore/expiry events → RevenueCat → AuthContext `isPro` → UI and data layer. Firebase `isPro` is a mirror for backend use only.

This keeps subscription logic in one place (RevenueCat), avoids duplicate state, and makes it easy to add new Pro-only features by gating on `isPro` from AuthContext.
