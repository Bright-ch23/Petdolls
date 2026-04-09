<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width,initial-scale=1.0"/>
<title>PawMarket – Setup Guide</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@700;800&family=JetBrains+Mono:wght@400;500&family=DM+Sans:wght@400;500&display=swap" rel="stylesheet"/>
<style>
:root{--or:#f97316;--bl:#3b82f6;--gr:#22c55e;--dark:#0d1117;--dk2:#161b22;--dk3:#21262d;--border:rgba(255,255,255,.08);--text:#e6edf3;--muted:#7d8590;--mono:'JetBrains Mono',monospace}
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:'DM Sans',sans-serif;background:var(--dark);color:var(--text);line-height:1.7}
.wrap{max-width:820px;margin:0 auto;padding:3rem 1.5rem 6rem}
h1{font-family:'Syne',sans-serif;font-size:2rem;font-weight:800;margin-bottom:.4rem}
h1 span{color:var(--or)}
.subtitle{color:var(--muted);margin-bottom:3rem}
h2{font-family:'Syne',sans-serif;font-size:1.25rem;font-weight:700;margin:2.5rem 0 1rem;display:flex;align-items:center;gap:.6rem}
h3{font-size:1rem;font-weight:600;margin:1.2rem 0 .5rem;color:var(--text)}
p{color:var(--muted);margin-bottom:.75rem;font-size:.93rem}
pre{background:var(--dk2);border:1px solid var(--border);border-radius:10px;padding:1.1rem 1.25rem;overflow-x:auto;font-family:var(--mono);font-size:.82rem;line-height:1.65;margin:1rem 0;color:#a5d6ff}
code{font-family:var(--mono);font-size:.82rem;background:var(--dk3);padding:.1rem .35rem;border-radius:4px;color:var(--or)}
.step{background:var(--dk2);border:1px solid var(--border);border-radius:12px;padding:1.5rem;margin-bottom:1.1rem;position:relative}
.step-num{position:absolute;top:1.2rem;right:1.2rem;width:28px;height:28px;background:var(--or);color:#fff;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:.78rem;font-weight:700}
.step h3{margin-top:0}
.tip{background:rgba(249,115,22,.07);border:1px solid rgba(249,115,22,.2);border-radius:8px;padding:.85rem 1rem;font-size:.85rem;margin:1rem 0;color:#fb923c}
.info{background:rgba(59,130,246,.07);border:1px solid rgba(59,130,246,.2);border-radius:8px;padding:.85rem 1rem;font-size:.85rem;margin:1rem 0;color:#93c5fd}
.check-list{list-style:none;display:flex;flex-direction:column;gap:.45rem;margin:.75rem 0}
.check-list li{display:flex;align-items:flex-start;gap:.6rem;font-size:.88rem;color:var(--muted)}
.check-list li::before{content:'✅';flex-shrink:0}
.arch-grid{display:grid;grid-template-columns:1fr 1fr 1fr;gap:1rem;margin:1rem 0}
.arch-box{background:var(--dk2);border:1px solid var(--border);border-radius:10px;padding:1rem;text-align:center}
.arch-box .icon{font-size:1.8rem;margin-bottom:.5rem}
.arch-box .label{font-weight:600;font-size:.9rem;margin-bottom:.25rem}
.arch-box .detail{font-size:.78rem;color:var(--muted)}
.arrow{display:flex;align-items:center;justify-content:center;font-size:1.5rem;color:var(--muted)}
.file-tree{background:var(--dk2);border:1px solid var(--border);border-radius:10px;padding:1.1rem 1.25rem;font-family:var(--mono);font-size:.82rem;line-height:1.9;margin:1rem 0}
.ft-dir{color:var(--bl)}
.ft-file{color:var(--text)}
.ft-comment{color:var(--muted)}
</style>
</head>
<body>
<div class="wrap">

<h1>🐾 Paw<span>Market</span> — Complete Setup Guide</h1>
<p class="subtitle">Step 4: Connect frontend ↔ backend ↔ database. Everything you need to run the full stack.</p>

<!-- ARCHITECTURE -->
<h2>🏗️ Architecture Overview</h2>
<div class="arch-grid">
  <div class="arch-box"><div class="icon">🌐</div><div class="label">Frontend</div><div class="detail">app.html<br/>Vanilla JS SPA<br/>Talks to REST API</div></div>
  <div class="arch-box" style="border-color:rgba(249,115,22,.3)"><div class="icon">⚡</div><div class="label">Backend</div><div class="detail">Node.js + Express<br/>JWT Auth<br/>Port 3001</div></div>
  <div class="arch-box" style="border-color:rgba(59,130,246,.3)"><div class="icon">🗄️</div><div class="label">Database</div><div class="detail">PostgreSQL<br/>Prisma ORM<br/>10 tables</div></div>
</div>

<!-- FILE STRUCTURE -->
<h2>📁 Project File Structure</h2>
<div class="file-tree">
<span class="ft-dir">pawmarket/</span>
├── <span class="ft-file">app.html</span>              <span class="ft-comment">← Step 4: Connected SPA frontend</span>
├── <span class="ft-file">index.html</span>            <span class="ft-comment">← Step 1: Static prototype</span>
├── <span class="ft-file">api-docs.html</span>         <span class="ft-comment">← Interactive API reference</span>
├── <span class="ft-file">db-diagram.html</span>       <span class="ft-comment">← Database ER diagram</span>
├── <span class="ft-file">package.json</span>
├── <span class="ft-file">.env.example</span>          <span class="ft-comment">← Copy to .env and fill in</span>
├── <span class="ft-dir">prisma/</span>
│   ├── <span class="ft-file">schema.prisma</span>      <span class="ft-comment">← Database models</span>
│   ├── <span class="ft-file">migration.sql</span>      <span class="ft-comment">← Run this on your PostgreSQL DB</span>
│   └── <span class="ft-file">seed.js</span>            <span class="ft-comment">← Populate with sample data</span>
└── <span class="ft-dir">src/</span>
    ├── <span class="ft-file">index.js</span>           <span class="ft-comment">← Express app entry point</span>
    ├── <span class="ft-dir">lib/</span>               <span class="ft-comment">← prisma.js, jwt.js, cloudinary.js</span>
    ├── <span class="ft-dir">middleware/</span>        <span class="ft-comment">← auth, error handlers</span>
    ├── <span class="ft-dir">validators/</span>        <span class="ft-comment">← Zod schemas</span>
    ├── <span class="ft-dir">controllers/</span>       <span class="ft-comment">← Business logic</span>
    └── <span class="ft-dir">routes/</span>            <span class="ft-comment">← API route definitions</span>
</div>

<!-- STEP 1: POSTGRES -->
<h2>🗄️ Step 1 — Set Up PostgreSQL</h2>

<div class="step">
  <div class="step-num">1</div>
  <h3>Install PostgreSQL (if you haven't)</h3>
  <pre># macOS (Homebrew)
brew install postgresql@16
brew services start postgresql@16

# Ubuntu / Debian
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql

# Windows — download from: https://www.postgresql.org/download/windows/</pre>
</div>

<div class="step">
  <div class="step-num">2</div>
  <h3>Create the database and user</h3>
  <pre>psql postgres

CREATE USER pawmarket_user WITH PASSWORD 'yourpassword';
CREATE DATABASE pawmarket_db OWNER pawmarket_user;
GRANT ALL PRIVILEGES ON DATABASE pawmarket_db TO pawmarket_user;
\q</pre>
</div>

<div class="step">
  <div class="step-num">3</div>
  <h3>Run the migration (creates all tables)</h3>
  <pre>psql -U pawmarket_user -d pawmarket_db -f prisma/migration.sql</pre>
</div>

<div class="step">
  <div class="step-num">4</div>
  <h3>Seed sample data</h3>
  <pre>node prisma/seed.js

# Output:
# ✅ 12 breeds seeded
# ✅ 4 users seeded
# ✅ 5 listings seeded
# ✅ 1 favorite seeded</pre>
</div>

<!-- STEP 2: ENV -->
<h2>🔐 Step 2 — Configure Environment</h2>

<div class="step">
  <div class="step-num">5</div>
  <h3>Create your .env file</h3>
  <pre>cp .env.example .env</pre>
  <p>Then edit <code>.env</code> with your values:</p>
  <pre>DATABASE_URL="postgresql://pawmarket_user:yourpassword@localhost:5432/pawmarket_db"
JWT_SECRET="generate-a-long-random-string-here-min-32-chars"
JWT_EXPIRES_IN="7d"
PORT=3001
NODE_ENV=development
CLIENT_URL="http://localhost:3000"

# Cloudinary (for image uploads — free tier works fine)
CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="your-api-key"
CLOUDINARY_API_SECRET="your-api-secret"</pre>

  <div class="tip">💡 Generate a strong JWT secret: <code>node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"</code></div>
</div>

<!-- STEP 3: BACKEND -->
<h2>⚡ Step 3 — Start the Backend</h2>

<div class="step">
  <div class="step-num">6</div>
  <h3>Install dependencies and start</h3>
  <pre>npm install
npm run dev

# Output:
# 🐾 PawMarket API running on http://localhost:3001</pre>
</div>

<div class="step">
  <div class="step-num">7</div>
  <h3>Verify the API is working</h3>
  <pre># Health check
curl http://localhost:3001/health

# Get breeds
curl http://localhost:3001/api/breeds

# Get listings
curl http://localhost:3001/api/listings</pre>
</div>

<!-- STEP 4: FRONTEND -->
<h2>🌐 Step 4 — Open the Frontend</h2>

<div class="step">
  <div class="step-num">8</div>
  <h3>Open app.html in your browser</h3>
  <p>The frontend is a standalone HTML file. Simply open it directly:</p>
  <pre># Option A: Open directly
open app.html    # macOS
start app.html   # Windows

# Option B: Serve with a local server (avoids CORS issues)
npx serve .
# Then open: http://localhost:3000/app.html</pre>

  <div class="info">ℹ️ The frontend includes a <strong>demo fallback mode</strong>. If the backend isn't running, it loads 8 sample listings so you can still see the UI working.</div>
</div>

<div class="step">
  <div class="step-num">9</div>
  <h3>Test the full flow</h3>
  <ul class="check-list">
    <li>Browse listings — they load from your PostgreSQL database</li>
    <li>Click a listing to open the detail modal</li>
    <li>Register a new account (or use demo: <code>buyer@example.ie / Password123!</code>)</li>
    <li>Save a dog to favorites — persists in the database</li>
    <li>Send a message to a seller — appears in their inbox</li>
    <li>Sign in as a SELLER and post a new listing</li>
    <li>Check notifications bell when you receive a message</li>
    <li>Open the dashboard to manage your listings</li>
  </ul>
</div>

<!-- CLOUDINARY -->
<h2>🖼️ Step 5 — Image Uploads (Cloudinary)</h2>

<div class="step">
  <div class="step-num">10</div>
  <h3>Set up free Cloudinary account</h3>
  <p>1. Go to <strong>cloudinary.com</strong> and create a free account<br/>
  2. Copy your <strong>Cloud Name</strong>, <strong>API Key</strong>, and <strong>API Secret</strong> from the dashboard<br/>
  3. Paste them into your <code>.env</code> file<br/>
  4. Image uploads in the post-listing form will now work automatically</p>
  <div class="tip">💡 Free tier gives you 25GB storage and 25GB bandwidth/month — more than enough to start.</div>
</div>

<!-- PRODUCTION -->
<h2>🚀 Step 6 — Deploy to Production</h2>

<div class="step">
  <div class="step-num">11</div>
  <h3>Recommended stack</h3>
  <pre># Backend (Express API)
# → Railway.app, Render.com, or Fly.io (all have free tiers)
# → Set all .env variables in the platform's dashboard

# Database (PostgreSQL)
# → Supabase (free 500MB), Neon.tech (free), or Railway Postgres

# Frontend (app.html)
# → Vercel, Netlify, or GitHub Pages
# → Update API const in app.html to your deployed backend URL:
#   const API = 'https://your-api.railway.app/api';</pre>
</div>

<div class="step">
  <div class="step-num">12</div>
  <h3>Update CORS for production</h3>
  <pre># In .env on your server:
CLIENT_URL="https://your-frontend-domain.vercel.app"
NODE_ENV="production"</pre>
</div>

<!-- WHAT'S NEXT -->
<h2>🔮 What's Next (Recommended Additions)</h2>
<ul class="check-list">
  <li>Email verification on registration (Resend or Nodemailer)</li>
  <li>Google Maps integration for location-based search</li>
  <li>Real-time messaging with Socket.io</li>
  <li>Admin panel to approve/reject listings</li>
  <li>Stripe payments for featured/boosted listings</li>
  <li>PWA (Progressive Web App) for mobile installation</li>
  <li>SEO-friendly pages with Next.js (replace the SPA)</li>
  <li>Push notifications via Web Push API</li>
</ul>

<div class="info" style="margin-top:2rem">
  🎉 <strong>Congratulations!</strong> You now have a fully working dog marketplace with a connected database, REST API, and interactive frontend. The same architecture powers real-world platforms like dogs.ie.
</div>

</div>
</body>
</html>
