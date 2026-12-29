# MarketMinds Studio

**Live Demo:** [https://marketminds.baxa.in](https://marketminds.baxa.in)

An all-in-one, security-hardened **5-in-1 Brand Visibility & Growth Suite** for startups and small businesses — built with **React, Vite, Three.js, Chart.js, Flask, and MongoDB**.

## Core Modules
1. **Smart Visibility Optimizer**: Keyword difficulty/intent scoring, competitor angle intelligence, Google SERP meta snippet generator, tiered hashtags, and scroll-stopping hooks.
2. **Logo Co-Pilot & Custom 3D Sculptor**: Drag-and-drop custom shape canvas + true WebGL extruded 3D logos (`Polished Metal`, `Iridescent Glass`, `Cyber Neon`, `Velvet Ceramic`) with `.OBJ`, `.SVG`, `.PNG`, and `.PDF` exports.
3. **Storefront Studio (10 Industry Niches)**: Live split-screen website builder (Beauty & Salon, Fashion, Cafe & Food, Fitness, SaaS, D2C, Healthcare, EdTech, Agency, Real Estate) with embedded vector SVG logo, responsive device previews, inline Visual Edit, live Leads CRM capture, and 1-click Netlify deploy.
4. **Growth Engine — ROI & Unit Economics Lab**: Real CAC, LTV, LTV:CAC ratio, ROAS, break-even volume, channel-by-channel budget split, What-If conversion lift simulator, and `6M / 12M / 24M` projections.
5. **Campaign Organizer + CRM & Security Center**: Platform-tailored post ideas, monthly content calendar with status tracking, Customer Leads CRM drawer, Weekly Brand Missions, and Multi-Brand Workspace sync.

## Security Hardening
- **Generated Storefront Hardening**: HTML/XSS output escaping (`escapeHtml` / `html.escape`), Content-Security-Policy (`CSP`) & strict referrer meta tags, anti-spam honeypot fields, and privacy consent gates.
- **Flask API Protection**: Environment-based secrets (`.env`), security response headers (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`, `Cache-Control: no-store`), sliding-window rate limiting on auth/OTP routes, 5-attempt OTP lockout, `bcrypt` hashing, and JWT route guards.
- **In-App Security & Trust Center**: 4-digit Session Lock PIN, live Security Audit Trail, and one-click JSON privacy export / cache purge.

## Run Locally (VS Code)

### 1. Frontend
```bash
npm install
npm run dev
```

### 2. Optional Backend (`http://127.0.0.1:5000`)
```bash
cd marketminds-backend
pip install -r requirements.txt
cp .env.example .env   # fill in your keys
python app.py
```
