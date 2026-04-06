# 📘 DOCUMENTATION
## CourierAudit Pro — Technical Documentation
**Version 1.0 | Courier Service Audit Dashboard**

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [File Structure](#file-structure)
4. [Authentication System](#authentication-system)
5. [Dashboard Sections & Questions](#dashboard-sections--questions)
6. [Chart System](#chart-system)
7. [KPI Calculation Logic](#kpi-calculation-logic)
8. [Data Format Reference](#data-format-reference)
9. [Customization Guide](#customization-guide)
10. [Browser Compatibility](#browser-compatibility)
11. [Known Limitations](#known-limitations)

---

## 1. Overview

CourierAudit Pro is a single-package, browser-based audit visualization dashboard built with:

- **HTML5** — Semantic structure across 3 pages
- **CSS3** — Custom properties, flexbox/grid, animations
- **Vanilla JavaScript** — No frameworks, no dependencies (except Chart.js)
- **Chart.js 4.4.1** — Loaded via CDN for all chart rendering
- **Google Fonts** — Syne (headings) + DM Sans (body), loaded via CDN

The tool follows a 3-page flow: Login → About → Dashboard.

---

## 2. Architecture

```
User Opens 1_login.html
        │
        ▼
  Credentials Check
  (admin / courier@2025)
        │
        ▼
  sessionStorage.setItem('ca_auth', '1')
        │
        ▼
  Redirect → 2_about.html
        │
        ▼
  User clicks "Enter Dashboard"
        │
        ▼
  3_dashboard.html (auth guard checks sessionStorage)
        │
        ▼
  Data Entry Modal → collectData() → renderCharts()
        │
        ▼
  30 Charts + 4 KPI Cards rendered
```

Each page has an **auth guard** at the bottom of its `<script>` block.
If `sessionStorage.getItem('ca_auth')` is falsy, the page redirects to `1_login.html`.

---

## 3. File Structure

```
courier_audit/
├── 1_login.html        ← Entry point. Authentication page.
├── 2_about.html        ← About page with project info & how-to.
├── 3_dashboard.html    ← Main dashboard. Charts & data entry.
├── README.md           ← Quick-start guide.
└── DOCUMENTATION.md    ← This file.
```

All files must remain in the same folder. Inter-page navigation uses relative paths (`href="2_about.html"`).

---

## 4. Authentication System

**Type:** Client-side session authentication (not production-secure)
**Storage:** `sessionStorage` (cleared when tab/browser is closed)

### Login Flow
```javascript
// Check in 1_login.html
if (username === 'admin' && password === 'courier@2025') {
  sessionStorage.setItem('ca_auth', '1');
  sessionStorage.setItem('ca_user', username);
  window.location.href = '2_about.html';
}
```

### Auth Guard (on 2_about.html and 3_dashboard.html)
```javascript
if (!sessionStorage.getItem('ca_auth')) {
  window.location.href = '1_login.html';
}
```

### Logout
```javascript
function doLogout() {
  sessionStorage.clear();
  window.location.href = '1_login.html';
}
```

**To change credentials:** Edit the `doLogin()` function in `1_login.html`:
```javascript
if(u === 'YOUR_USERNAME' && p === 'YOUR_PASSWORD') { ... }
```

---

## 5. Dashboard Sections & Questions

### Section 1 — Shipment Tracking & Operations
| Question | Options |
|---|---|
| Shipment Tracking Method | Manual, Excel, Software, None |
| Tracking Update Frequency | Real-time, Daily, Weekly, Manual |
| Tracking Accuracy | High, Medium, Low |
| Customer Tracking Availability | Available, Not Available, Partial |
| Unique Tracking ID System | Yes, No, Partial |

### Section 2 — Data Security & System Control
| Question | Options |
|---|---|
| System Access Control | Role-based, Password Only, No Control |
| Password Management | Strong, Basic, None |
| Data Encryption Level | End-to-End, Partial, None |
| Data Access Permissions | Strict, Moderate, Open |
| Backup System Availability | Daily, Weekly, No Backup |

### Section 3 — Delivery Performance
| Question | Options |
|---|---|
| On-Time Delivery Rate | >90%, 70-90%, 50-70%, <50% |
| Delay Recording System | Digital, Manual, None |
| Causes of Delay | Traffic, Weather, Manpower, System Failure |
| Route Optimization | GPS/AI, Manual, None |
| Performance Review Frequency | Monthly, Quarterly, Annually, Never |

### Section 4 — Billing & Payment System
| Question | Options |
|---|---|
| Billing Method | Manual, Automated, Mixed |
| Invoice Generation | Instant, Delayed, No System |
| Billing Error Frequency | Rare, Occasional, Frequent |
| Payment Method | Online, Cash, Mixed |
| Payment Tracking System | Automated, Manual, None |

### Section 5 — Records & Documentation
| Question | Options |
|---|---|
| Record Storage Method | Cloud, Local Server, Paper |
| Record Update Frequency | Real-time, Daily, Weekly |
| Record Verification | Automated, Manual, None |
| Data Duplication Issues | Rare, Frequent |
| Record Archiving | Yes, No, Partial |

### Section 6 — Risk & Issue Management
| Question | Options |
|---|---|
| Lost Shipment Handling | Quick Resolution, Delayed Resolution, No Process |
| Damage Reporting System | Digital System, Manual Form, No System |
| Complaint Tracking | CRM Tool, Spreadsheet, None |
| Fraud Monitoring | Active, Passive, None |
| Risk Management System | Formal, Informal, None |

---

## 6. Chart System

### Chart Registry
All charts are stored in a global `chartRegistry` object keyed by canvas ID.
When regenerated, existing charts are destroyed first to prevent memory leaks:
```javascript
if (chartRegistry[id]) { chartRegistry[id].destroy(); }
```

### Chart Types Used
- **Pie charts** — for categorical distribution (e.g., tracking method split)
- **Bar charts** — for ordered/frequency data (e.g., update frequency, performance)

### Color Palette
```javascript
const PALETTE = ['#2563eb','#10b981','#f59e0b','#ef4444','#8b5cf6','#06b6d4','#f97316','#ec4899'];
```

### The `kv()` Helper
```javascript
function kv(obj) {
  return [Object.keys(obj), Object.values(obj)];
}
// Used as: buildChart('c_tracking_method', 'pie', ...kv(d.tracking_method));
```

### `buildChart()` Signature
```javascript
buildChart(id, type, labels, values, extraOpts = {})
```
| Parameter | Type | Description |
|---|---|---|
| `id` | string | Canvas element ID |
| `type` | 'pie' or 'bar' | Chart type |
| `labels` | string[] | X-axis labels or pie segment names |
| `values` | number[] | Data values |
| `extraOpts` | object | Optional overrides |

---

## 7. KPI Calculation Logic

### Total Responses
Sum of all values in `tracking_method`:
```javascript
const total = Object.values(d.tracking_method).reduce((a,b) => a+b, 0);
```

### Delivery Efficiency Score
Percentage of respondents reporting >90% or 70-90% on-time delivery:
```javascript
const eff = Math.round(((ot['>90%'] + ot['70-90%']) / otTotal) * 100);
```

### Billing Accuracy Rate
Percentage reporting "Rare" billing errors:
```javascript
const acc = Math.round((be.Rare / beTotal) * 100);
```

### Risk Level
Calculated from proportion of "None" responses across 3 risk-related questions:
```javascript
const riskPct = Math.round((riskFactors.reduce((a,b)=>a+b,0) / riskTotal) * 100);
const label = riskPct < 20 ? 'Low' : riskPct < 50 ? 'Medium' : 'High';
```

---

## 8. Data Format Reference

The `collectData()` function returns a structured object. Example:

```json
{
  "tracking_method": {
    "Manual": 3,
    "Excel": 4,
    "Software": 4,
    "None": 1
  },
  "tracking_frequency": {
    "Real-time": 3,
    "Daily": 5,
    "Weekly": 3,
    "Manual": 1
  },
  "ontime": {
    ">90%": 4,
    "70-90%": 5,
    "50-70%": 2,
    "<50%": 1
  },
  "billing_method": {
    "Manual": 4,
    "Automated": 5,
    "Mixed": 3
  }
}
```

This object is stored in `window._lastData` and used by `Export JSON`.

---

## 9. Customization Guide

### Change Company Name / Branding
- Edit `<title>`, `.sidebar-logo h2`, and footer text in all 3 HTML files
- Replace the `📦` emoji with your logo or an `<img>` tag

### Change Login Credentials
In `1_login.html`, find `doLogin()`:
```javascript
if(u === 'admin' && p === 'courier@2025') {
```
Change `'admin'` and `'courier@2025'` to your preferred values.

### Change Default Auto-Loaded Data
In `3_dashboard.html`, find `TWELVE_MEMBER_DATA` and edit the values.
All values in a metric group should sum to your total respondent count.

### Add More Chart Sections
1. Add a new `<div class="audit-section">` block in the HTML
2. Add corresponding form fields in the data entry modal
3. Add the new fields to `collectData()` return object
4. Add `buildChart()` calls in `renderCharts()`

### Change Color Theme
Edit CSS variables in `:root`:
```css
--blue: #2563eb;    /* Primary accent */
--green: #10b981;   /* Positive / success */
--yellow: #f59e0b;  /* Warning */
--red: #ef4444;     /* Danger / critical */
```

---

## 10. Browser Compatibility

| Browser | Support |
|---|---|
| Chrome 90+ | ✅ Full support |
| Edge 90+ | ✅ Full support |
| Firefox 88+ | ✅ Full support |
| Safari 14+ | ✅ Full support |
| Opera 76+ | ✅ Full support |
| Internet Explorer | ❌ Not supported |

**Required:** JavaScript enabled, Internet access for CDN assets.

---

## 11. Known Limitations

- **No persistent storage** — data resets on page refresh. Use Export JSON to save.
- **Client-side auth only** — not suitable for production multi-user environments.
- **CDN dependency** — Chart.js and Google Fonts require internet connection.
- **Single user** — designed for one auditor at a time per session.
- **No CSV import** — data must be entered manually via the modal form.

---

© 2025 CourierAudit Pro. All rights reserved.
