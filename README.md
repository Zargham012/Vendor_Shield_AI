# VendorShield AI
## Live Vendor Vulnerability Intelligence — Web Data UNLOCKED Hackathon

**Track:** Security & Compliance  
**Elevator pitch:** "Every company is one unpatched vendor away from a breach. VendorShield gives security teams a 60-second live vulnerability scan of their entire tech stack — powered by Bright Data + Claude AI."

---

## The Real Problem (Why This Has Market Value)

Every security team faces the same painful loop:

1. A new CVE drops (e.g. Log4Shell, MOVEit, Okta breach)
2. Someone asks: "Are we exposed?"
3. A security analyst spends 2–4 hours manually checking NVD, each vendor's advisory page, CISA KEV list, and internal asset inventories
4. By the time they finish, the patch window may have closed

**Scale of the problem:**
- The average enterprise has 1,000+ vendors and software dependencies
- In 2024, there were 29,000+ new CVEs published — 80/day
- Cost of a data breach in 2024: $4.88M average (IBM report)
- The market for vulnerability management software: $18B by 2028

**What existing tools miss:**
- Tenable, Qualys, Rapid7 — expensive, agent-based, scan your own infra only
- They don't monitor VENDOR advisories and third-party risk in real time
- They require lengthy deployment, not a 5-minute setup

**VendorShield fills the gap:** Instant, agent-free, live web intelligence about your vendor exposure — no installation required.

---

## How It Works

```
User inputs vendor list
        │
        ▼
Bright Data SERP API ──► Live Google/Bing search for "[vendor] CVE 2024 2025"
        │
Bright Data Web Unlocker ──► Fetches NVD (nvd.nist.gov) live data
        │                     Fetches vendor advisory pages
        ▼
Raw web intelligence bundle (bypasses bot detection, geo-blocks)
        │
        ▼
Claude Sonnet 4 (security analyst persona)
        │   - Extracts CVE IDs, CVSS scores, exploit status
        │   - Assigns severity: Critical / High / Medium / Low / Safe
        │   - Generates patch guidance
        │   - Writes CISO-level executive brief
        ▼
Structured JSON risk report
        │
        ▼
VendorShield UI
        ├── CISO executive brief
        ├── Per-vendor risk cards (expandable)
        ├── CVE list with CVSS scores
        ├── Patch guidance
        └── Export: JSON, CSV, Markdown for SIEM/ticketing
```

---

## Hackathon Alignment

| Requirement | How It's Met |
|---|---|
| **Bright Data tool** | Web Unlocker (NVD + advisory pages) + SERP API (live CVE search) |
| **Track** | Security & Compliance ✅ |
| **Real enterprise problem** | $4.88M average breach cost; vendor risk is #1 concern for CISOs |
| **Free resources only** | Bright Data promo `unlocked` + Anthropic free tier |
| **Buildable in 4–5 hrs** | Single HTML file, zero dependencies |

---

## Setup (10 minutes total)

### Step 1: Bright Data — Free $250 Credits
1. Sign up at [brightdata.com](https://brightdata.com)
2. Go to **Billing → Overview → Apply promo code**
3. Enter: `unlocked` → $250 free credit applied
4. Go to **Proxies & Scraping → Web Unlocker** → create a zone named `web_unlocker1`
5. Go to **Account Settings → API Token** → copy your token

### Step 2: Anthropic API Key — Free Tier
1. Sign up at [console.anthropic.com](https://console.anthropic.com)
2. **API Keys → Create Key** → copy `sk-ant-...`
3. Free tier includes ~millions of tokens — more than enough

### Step 3: Run
```bash
open index.html
# or
python3 -m http.server 8080
# then open http://localhost:8080
```

No npm. No pip. No Docker. Just open the file.

---

## Demo Script (for your 2-minute video)

1. Open the app — show the clean interface
2. Enter 5 vendors: `nginx 1.24`, `OpenSSL 3.1`, `Log4j 2.17`, `Okta`, `Jenkins 2.401`
3. Click Scan — show the status bar progressing through live data fetching
4. Point to the CISO brief — "This is what a security analyst would spend 4 hours producing"
5. Expand a Critical vendor card — show the CVE IDs, CVSS scores, patch guidance
6. Export CSV — "Ready to import into Jira or your SIEM"
7. Say: "Every security team needs this. It's free to set up and runs in 60 seconds."

---

## Business Model (Post-Hackathon)

| Tier | Price | Target |
|---|---|---|
| Free | $0 | Individual developers, startups |
| Team | $99/mo | 10-person security teams, up to 100 vendors |
| Enterprise | $999/mo | Continuous monitoring, SIEM integration, API access |

**Comparable products:** UpGuard ($2,000/yr), SecurityScorecard ($3,500/yr) — VendorShield could undercut both with a leaner, AI-first architecture.

**Revenue path:** Land with the hackathon demo → pilot with 3 companies → productize the continuous monitoring angle → $5K MRR within 6 months.

---

## Partner Prize Opportunities

On top of the main Security & Compliance prize, this project also qualifies for:

- **Cognee** — Add persistent vendor memory: "last time we scanned nginx, it was clean. New CVE detected since then." Store scan history with Cognee's memory layer.
- **TriggerWare.ai** — Automatically fire a Slack alert or create a Jira ticket when a Critical CVE is detected. Connect VendorShield to your incident response workflow.
- **Kiro** — Used to scaffold the initial project structure faster (eligible for Best Use of Kiro prize).

---

## 4–5 Hour Build Timeline

| Time | Task |
|---|---|
| 0:00–0:20 | Set up Bright Data account + promo code + get API token |
| 0:20–0:30 | Get Anthropic API key |
| 0:30–1:30 | Test app with real vendors, tune Claude prompt for accuracy |
| 1:30–2:30 | Run 3 real scans, screenshot results, verify CVE data looks real |
| 2:30–3:15 | Record 2-minute Loom demo video |
| 3:15–3:45 | Push to GitHub (public repo) |
| 3:45–4:30 | Submit on lablab.ai with description, video, and repo link |

---

## Submission Checklist

- [ ] Project name: **VendorShield AI**
- [ ] Short description: "Real-time vendor vulnerability scanner powered by Bright Data live web scraping and Claude AI"
- [ ] Track: Security & Compliance
- [ ] GitHub repo: public, contains `index.html` + `README.md`
- [ ] Demo video: 2-min Loom showing a live scan with real vendors
- [ ] Bright Data integration: clearly mentioned (SERP API + Web Unlocker)
- [ ] Partner integrations: mention Cognee / TriggerWare if added

---

Built for the **Web Data UNLOCKED Hackathon** by Bright Data × lablab.ai
