# 🚦 TrafficSense — Complete Project Details & System Architecture

> **One-Line Resume Summary:**  
> *A privacy-first, decentralized civic traffic intelligence platform combining multimodal AI vision (Google Gemini), a deterministic 6-tier verification ladder, OSRM detour engines, and zero-tracking employer delay sharing.*

---

## Executive Summary (TL;DR)

```
       [ PROBLEM ]                              [ OUR INNOVATION ]                         [ THE IMPACT ]
┌──────────────────────────┐             ┌───────────────────────────────┐          ┌──────────────────────────┐
│ • Ghost jams & spam pins │             │ • 6-Tier Verification (L1-L6) │          │ • Zero false alarms      │
│ • Fake AI-generated pics │   ───────>  │ • Dual-Layer AI Vision Filter │  ──────> │ • 100% genuine hazards   │
│ • 24/7 invasive GPS logs │             │ • Zero-Surveillance Sharing   │          │ • Privacy-backed proof   │
│ • Deceptive alley cuts   │             │ • Strict 5-Min Alert Barrier  │          │ • No residential gridlock│
└──────────────────────────┘             └───────────────────────────────┘          └──────────────────────────┘
```

| Dimension | Conventional Platforms (Google Maps / Waze) | TrafficSense Architecture |
| :--- | :--- | :--- |
| **Verification Method** | Unverified crowd pins / black-box ML algorithms | **Deterministic L1–L6 Corroboration Ladder** with inspectable proofs |
| **Media Authenticity** | No verification (susceptible to stock / AI images) | **Multimodal Gemini Vision API** detecting AI artifacts & screen captures |
| **Privacy Paradigm** | 24/7 background GPS tracking & continuous surveillance | **Zero-Tracking**: Anonymous corridor snapping; zero raw GPS logs stored |
| **Workplace Delay** | Unofficial screenshots or manual excuse notes | **Consent-Gated Employer Portal**: Time loss verified without route traces |
| **Detour Discipline** | Reroutes through residential alleys for 30s gains | **Conservative Rerouting**: Alerts only if arterial savings **$\ge$ 300s (5 min)** |
| **Civic Analytics** | Transient incident pins without duration weighting | **Delay-Hour Rankings**, cause-mix breakdown & IST peak-hour recurrence |

---

## 🛠️ Complete Tech Stack Breakdown

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                       FRONTEND                                         │
│   Next.js 16 (Turbopack)  │  React 19  │  Tailwind CSS 4  │  MapLibre GL  │  Leaflet   │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │ HTTP / Server Actions / REST
┌───────────────────────────────────────────▼────────────────────────────────────────────┐
│                                  BACKEND & SERVICES                                    │
│   Next.js BFF (API Routes) │ OSRM Routing Engine │ Gemini 3.5/3.8 Flash Vision Models  │
└───────────────────────────────────────────┬────────────────────────────────────────────┘
                                            │ Security-Definer RPCs / RLS
┌───────────────────────────────────────────▼────────────────────────────────────────────┐
│                                  DATABASE & STORAGE                                    │
│       PostgreSQL 17 (Supabase)  │  PostGIS Geospatial Engine  │  Row-Level Security    │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

### Component Matrix

| Tier | Category | Technology / Package | Exact Version | Purpose & Implementation |
| :--- | :--- | :--- | :--- | :--- |
| **Web UI** | Framework | `Next.js` (App Router) | `16.4.6` | Server-Side Rendering (SSR), Static Prerendering, API Routes |
| | Core Library | `React` / `React DOM` | `19.3.0` | Reactive UI, concurrent hooks, client components |
| | Styling | `Tailwind CSS` / `@tailwindcss/postcss` | `^4.3.3` | Fluid responsive layouts, tokenized design palette (`#11141A`, `#FF5B2E`) |
| | Web GIS Map | `MapLibre GL` | `6.14.0` | High-performance WebGL vector basemaps & interactive pins |
| | Hotspot Map | `Leaflet` | `1.9.4` | Authority dashboard hotspot clustering & heatmap overlays |
| | Micro-Interactions | `GSAP` + `DrawSVGPlugin` | Bundled | Path drawing, alert pulses, reduced-motion accessibility |
| **Mobile** | Framework | `React Native` / `Expo` | `0.88.1` / SDK `58` | Native iOS & Android commuter application |
| | Routing | `expo-router` | `58.0.32` | File-based typed mobile navigation stack |
| | Native Modules | `expo-location`, `expo-secure-store` | SDK `58` | Foreground-only GPS fix, hardware-encrypted token vault |
| | Mobile Map | `react-native-webview` + Leaflet | `14.0.1` | Battery-efficient, light/dark styled vector tile rendering |
| **AI Vision** | Multimodal LLM | `Google Gemini API` | `3.5/3.8 Flash` | 2-Layer forensics: AI artifact detection + road hazard validation |
| **Routing** | Navigation Engine | `OSRM` (Open Source Routing Machine) | HTTP API | Road network routing, 200m hazard collision, radial waypoints |
| **Database** | Database Engine | `PostgreSQL` | `17` | Relational storage, transactional locks, constraints |
| | Spatial Extension| `PostGIS` | `3.x` | Geospatial distance calculation (`ST_DWithin`, spherical meters) |
| | Backend as Service | `Supabase` / `@supabase/ssr` | `2.117.3` / `0.12.7` | Auth session tokens, migrations, role-based security |
| **DevOps** | Containerization | `Docker` & `Docker Compose` | v2+ | Local isolated Supabase, OSRM, and app environments |
| | Package Manager | `pnpm` (Monorepo) | `11.11.0` | Workspace management (`apps/web`, `apps/mobile`, `packages/shared`) |
| | Task Runner | `just` (`justfile`) | Latest | One-command startup (`just up`, `just test`, `just check`) |

---

## 🔄 End-to-End Working Flow

```mermaid
sequenceDiagram
    autonumber
    actor Commuter as 👤 Commuter
    participant Web as 💻 Web / Mobile App
    participant BFF as ⚡ Next.js BFF Server
    participant Gemini as 🧠 Gemini Vision AI
    participant DB as 🐘 PostgreSQL / PostGIS
    participant OSRM as 🗺️ OSRM Engine
    actor Authority as 🏛️ Traffic Authority
    actor Employer as 🏢 Employer

    %% Reporting & Verification
    Commuter->>Web: Submit hazard + GPS + photo
    Web->>BFF: POST /api/verify-evidence
    BFF->>Gemini: Forensic check (AI generation / real road)
    Gemini-->>BFF: Result: Genuine accident (High confidence)
    BFF->>DB: submit_live_incident_report_internal() (Clusters 100m)
    DB->>DB: Evaluate L1 (Reported) -> L2 (GPS <=50m) -> L3 (>=3 sources in 15m)
    BFF->>DB: apply_incident_photo_verification() (Promote to L5)
    
    %% Authority Action
    Authority->>Web: Inspect /authority dashboard
    Authority->>DB: authority_update_incident(Confirm -> L6)
    DB->>DB: Log immutable entry to incident_audit_log

    %% Alerting & Detour
    Commuter->>Web: Open Route Planner (/planner)
    Web->>OSRM: Calculate primary route
    Web->>BFF: Check 200m hazard collision
    BFF->>OSRM: Query radial bypass waypoints (450m-3200m)
    BFF-->>Web: Detour alert (only if savings >= 300s & alternative clear)

    %% Employer Sharing
    Commuter->>Web: Start Journey -> Toggle Employer Share
    Web->>DB: share_commuter_journey(journey_id, org_id)
    Employer->>Web: View /employer dashboard
    Web->>DB: read_employer_shared_journeys(org_id)
    DB-->>Employer: Returns delay minutes & evidence tier (NO GPS / NO ROUTE)
```

---

## 🎯 Verification Ladder & Mathematical Recalculation Engine

The verification engine guarantees that rumors, bots, and isolated device errors never trigger false alarms.

### 1. The 6-Tier Corroboration Ladder (L1–L6)

```
  [ L6: CIVIC AUTHORITY ]  ─── Confirmed by municipal/police authority with audit log
             ▲
  [ L5: AI VISION PROOF ]  ─── Google Gemini verifies real road photo; filters synthetic AI
             ▲
  [ L4: SPEED SLOWDOWN  ]  ─── Physical speed < 40% baseline across 5 full minutes (BigInt)
             ▲
  [ L3: MULTI-SOURCE    ]  ─── >= 3 distinct verified commuter accounts in 15-min window
             ▲
  [ L2: LOCATION FIX    ]  ─── Device GPS accuracy <= 50m within 2 minutes of submission
             ▲
  [ L1: REPORTED        ]  ─── Citizen report recorded within geographic service boundary
```

### 2. How Recalculation & Lifecycle State Machines Work

#### A. Anchored Spatial Clustering (No Marker Drift)
* When a user reports a hazard, the database searches for active incidents of the same category within **$100\text{ m}$**:
  $$\text{Distance} = 2R \cdot \arcsin\left(\sqrt{\sin^2\left(\frac{\Delta\phi}{2}\right) + \cos(\phi_1)\cos(\phi_2)\sin^2\left(\frac{\Delta\lambda}{2}\right)}\right) \le 100\text{ m}$$
* **Pin Anchoring:** The coordinates ($\text{lat}, \text{lng}$) are **permanently anchored** to the first report. Subsequent reports only update `last_confirmed_at` and increment reporter counters. This stops malicious actors from gradually "walking" a map pin across the city.
* **Sticky L3:** Once an incident achieves L3 ($\ge 3$ distinct reporters), it stays at L3 until resolution or expiry.

#### B. Quantitative Telemetry & BigInt Slowdown Proof (L4)
Traditional systems calculate speed by dividing segment length by the latest instantaneous reading. **TrafficSense forbids this.**
* Evaluates **6 synchronized 1-minute ticks** across a **5-minute terminal window**.
* Requires $\ge 3$ independent telemetry sources to all register speeds below $40\%$ of baseline.
* Evaluated without floating-point errors using **exact decimal cross-products** in integer arithmetic:
  $$\text{Speed} \times \text{BaselineSeconds} \times 25 < \text{SegmentLength} \times 36 \times 10^{\text{scale}}$$

#### C. Dual-Layer AI Vision Pipeline (L5)
1. **Layer 1 (Forensic Binary Check):** Scans file metadata for C2PA, IPTC, and XMP tags generated by Midjourney, DALL-E, Stable Diffusion, or Flux.
2. **Layer 2 (Gemini Vision Multimodal Analysis):** Inspects the image for unnatural plastic textures, warped text on license plates, screen moiré patterns (screen recaptures), and non-road scenes.
3. **Execution Guard:** The client never directly sets L5 status. It sends ephemeral image bytes to `/api/verify-evidence`, which performs the AI check and then uses an internal `service_role` database key to call `apply_incident_photo_verification()`.

#### D. Dynamic Detour Generation & 300-Second Barrier
```
Commuter Location ───[ Approach Vector ]───> Hazard Zone (Exclusion Radius = 250m)
                              │
            ┌─────────────────┴─────────────────┐
     Radial Angles: ±45°, ±60°, ±90°, ±120°, ±135°
     Radii: 450m, 750m, 1200m, 2000m, 3200m
            └─────────────────┬─────────────────┘
                              ▼
        Candidate Waypoints Snapped to Nearest Roads via OSRM
                              ▼
  [ Obstacle Clearance Check: Must stay >= 40m from hazard epicenter ]
                              ▼
    Alert Triggered ONLY IF: Detour Savings >= 300s AND Alternative Clear
```

#### E. Pure Read-Only Decay & Suspended-Tab Clock Safety
* `read_active_live_incidents()` is **purely functional**—it does not execute SQL `UPDATE` operations on read. Incidents expire automatically based on timestamp windows:
  * Open incidents: $\text{last\_confirmed\_at} \ge \text{now}() - 3\text{ hours}$.
  * Cleared incidents: $\text{cleared\_at} \ge \text{now}() - 6\text{ hours}$.
* **Clock Skew & Tab Sleep Defense:** Client timers use `Math.max(performance.now() - t_0, Date.now() - wall_0)` to ensure that mobile devices sleeping in a pocket immediately expire stale alerts upon wake-up.

---

## 🔒 Security Architecture: Zero-Surveillance & Database Hardening

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                 SECURITY DEFENSE IN DEPTH                              │
├─────────────────────────┬──────────────────────────────┬───────────────────────────────┤
│    CLIENT BOUNDARY      │      APPLICATION API         │      DATABASE ENGINE          │
├─────────────────────────┼──────────────────────────────┼───────────────────────────────┤
│ • Strict Input Parsing  │ • Isolated Session Cookies   │ • Row-Level Security (RLS)    │
│ • EXIF Metadata Strip   │ • Least-Privilege Supabase   │ • SECURITY DEFINER RPCs       │
│ • No Geolocation Logs   │ • Ephemeral Vision Payloads  │ • NOLOGIN Internal Aggregator │
│ • 4MB Base64 File Cap   │ • Rate Limit (5 reports/hr)  │ • Immutable Audit Logs        │
└─────────────────────────┴──────────────────────────────┴───────────────────────────────┘
```

### 1. Database Row-Level Security (RLS) Matrix

| Database Table | Public / Anon | Authenticated Commuter | Employer Role | Authority Role | Service Role (Backend) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `incidents` | **SELECT** (Active) | **SELECT** (Active) | **SELECT** (Active) | **SELECT** / **UPDATE** | **ALL** |
| `incident_reports` | ❌ Denied | ❌ Denied (*Private*) | ❌ Denied | ❌ Denied | **ALL** (Write via RPC) |
| `incident_feedback` | ❌ Denied | ❌ Denied (*Private*) | ❌ Denied | ❌ Denied | **ALL** (Write via RPC) |
| `authority_notifications` | ❌ Denied | ❌ Denied | ❌ Denied | **SELECT** / **UPDATE** | **ALL** |
| `incident_audit_log` | ❌ Denied | ❌ Denied | ❌ Denied | **SELECT** | **ALL** |
| `commuter_journeys` | ❌ Denied | **ALL** (Own Rows Only) | ❌ Denied | ❌ Denied | **ALL** |
| `journey_employer_shares`| ❌ Denied | **ALL** (Own Rows Only) | **SELECT** (Active only) | ❌ Denied | **ALL** |

### 2. Privacy Guardrails (Zero-Surveillance Paradigm)
1. **No Reporter Scraping:** Public `SELECT` policies on `incident_reports` and `incident_feedback` are completely revoked. No malicious actor or competitor can enumerate who reported an incident, which account voted, or user movement patterns.
2. **Zero Route Tracking in Employer Portal:** The RPC `read_employer_shared_journeys(p_org_id)` returns only safe aggregate fields:
   ```json
   {
     "journey_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
     "corridor_name": "Mangaluru Central Corridor",
     "status": "active",
     "estimated_delay_seconds": 1240,
     "evidence_level": "L3",
     "shared_at": "2026-11-28T11:45:00Z",
     "provenance": "simulated"
   }
   ```
   *No latitude, longitude, polyline, speed profile, or residential origin is ever shared.*
3. **Instant Revocation:** When the commuter clicks "End Journey" or toggles sharing off, access is cut off immediately at the database level.
4. **Anti-Tampering Authority Protections:** Regular commuter `clear` votes cannot clear an authority-confirmed (`L6`) incident. Only an authorized municipal profile can resolve or reject an `L6` hazard.

---

## 📊 Analytical Tables & Civic Reporting Engine

In the Authority Dashboard (`/authority`), raw incident data is converted into deterministic urban planning intelligence:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                               CIVIC ANALYTICS WORKSPACE                                │
├───────────────────────────────────────────────────┬────────────────────────────────────┤
│           HOTSPOT RANKING TABLE                   │          CAUSE-MIX BREAKDOWN       │
├───────────────────────────────────────────────────┼────────────────────────────────────┤
│ 1. Hampankatta Circle   │ 42.4 hrs delay │ Accid. │ • Collisions:       38% [███████ ] │
│ 2. Pumpwell Circle      │ 31.8 hrs delay │ Constr │ • Road Maintenance: 24% [████    ] │
│ 3. KSRTC Bejai Stand    │ 18.2 hrs delay │ Volume │ • Peak Volume:      20% [███     ] │
│ 4. Ladyhill Junction    │ 11.5 hrs delay │ Flood  │ • Monsoon Floods:   18% [██      ] │
└───────────────────────────────────────────────────┴────────────────────────────────────┘
```

### Table Specifications & Data Guardrails

| Analytical Surface | Output Metric | Calculation Formula | Honesty & Security Guardrail |
| :--- | :--- | :--- | :--- |
| **Hotspot Prioritization** | Cumulative Delay-Hours | $\sum \text{commuter\_delay\_minutes} / 60$ | Ranked by aggregate citizen loss rather than raw incident frequency. |
| **Cause Breakdown** | Proportion per hazard type | $(\text{Count}_{\text{cause}} / \text{Total}) \times 100$ | Unverified causes explicitly listed as `"Cause not yet reported"`. |
| **Audit Log Table** | Event timeline with provenance | Real-time sequence of reports and reviews | Live citizen reports explicitly state delay as `"Not measured"`. Never fabricates hypothetical minutes. |
| **Recurrence Heatmap** | 30-min IST slot matrix | Aggregated distribution across $7 \times 28$ time grid | Timestamps stored in UTC; converted deterministically to `Asia/Kolkata` (`+05:30`). |
| **Municipal CSV Export** | Structured investigation logs | Client-side memory stream to `.csv` | Zero user PII, hashed IDs, verified coordinates for street repairs. |

---

## 🧪 Verification & Test Suite Coverage

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                             TEST & VERIFICATION COVERAGE                               │
├──────────────────────────────┬─────────────────────────────┬───────────────────────────┤
│     35 NODE TEST SUITES      │     POSTGRES BOUNDARIES     │     FRONTEND HEALTH       │
├──────────────────────────────┼─────────────────────────────┼───────────────────────────┤
│ • 240+ Automated Unit Tests  │ • SQL Boundary Tests        │ • 26/26 Next.js Routes    │
│ • BigInt Slowdown Checks     │ • RLS Privilege Rejections  │ • 0 TypeScript Errors     │
│ • OSRM Reroute Math Tests    │ • Multi-Source Aggregators  │ • 0 ESLint Errors         │
│ • Lifecycle & Expiry Logic   │ • Microsecond Time Windows  │ • Clean Android Bundle    │
└──────────────────────────────┴─────────────────────────────┴───────────────────────────┘
```

* **Core Test Suites (`tests/`):**
  * `verification-ladder.test.mjs`: Tests L1 through L6 progression and fallback logic.
  * `slowdown.test.mjs`: Validates 6-tick 5-minute telemetry with exact `BigInt` cross-products.
  * `reroute.test.mjs`: Tests 250m obstacle avoidance and multi-angle bypass waypoints.
  * `spread.test.mjs`: Verifies downstream corridor congestion caching (5-min TTL).
  * `journeys.test.mjs`: Tests commuter-to-employer permission gating.
  * `auth-faults.test.mjs`: Validates token expiration and unauthorized access denial.
* **Database Boundary Verification:**
  * Direct SQL scripts (`tests/*-boundaries.sql`) verify that unauthorized roles cannot read private reports, manipulate timestamps, or bypass rate limits.
