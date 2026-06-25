# Abhi Photo Studio – FREE Live Deployment Guide

Aapki website 100% FREE live ho sakti hai. Backend bhi browser me simulated hai (localStorage), to koi server/database ka paisa nahi lagega.

Admin login hamesha: **ADMIN / SHIVAM**

---

## METHOD 1: NETLIFY Drag & Drop – 60 seconds, No account needed initially
Sabse easy. Bilkul free.

1. Aapke project me `dist/index.html` already build hua hai
2. Go to: https://app.netlify.com/drop
3. Apna pura `dist` folder drag & drop kar do
4. Bas! Live link mil jayega: `https://random-name-123.netlify.app`
5. Site Name change kar sakte ho: Site Settings → Change site name → `abhi-photo-studio`

Update karna ho to: same drag-drop, naya dist folder.

---

## METHOD 2: VERCEL – Free, Custom domain, Auto-deploy
1. https://vercel.com → Sign up free (GitHub se)
2. New Project → Upload / Import repo
3. Build Command: `npm run build`
   Output Directory: `dist`
4. Deploy → Live in 40 sec

`vercel.json` already included hai project me.

---

## METHOD 3: GITHUB PAGES – 100% Free forever
1. GitHub pe naya repo banao: `abhi-photo-studio`
2. Project upload karo
3. GitHub Repo → Settings → Pages
   Source: `GitHub Actions`
4. Build automatically ho jayega
   Live URL: `https://yourusername.github.io/abhi-photo-studio/`

---

## METHOD 4: CLOUDFLARE PAGES – Super fast, free
1. https://pages.cloudflare.com
2. Upload `dist` folder directly
3. Instant live link

---

## CLIENT KO KAISE DELIVER KARU? (FREE)

**Option A – Live Link bhejo:**
```
Hi [Client Name],

Your Abhi Photo Studio website is live:
🌐 https://abhi-photo-studio.netlify.app

Admin Panel:
https://abhi-photo-studio.netlify.app/#admin
Username: ADMIN
Password: SHIVAM

Admin me aap:
✓ Website text/images/colour edit kar sakte ho
✓ Gallery photos upload/delete
✓ Reviews approve/reject
✓ Bookings confirm/cancel
✓ Password change

Sab kuch bina coding ke Website Editor tab se hota hai.

Regards
```

**Option B – ZIP file:**
Pure project folder ko zip karke bhej do. `dist/index.html` ko double-click karte hi website open ho jati hai – internet bhi nahi chahiye photos ke alawa.

**Option C – GitHub:**
Private repo banao, client ko collaborator banao. Professional lagta hai.

---

## FULL-STACK FREE (Optional – agar real database chahiye)

Frontend: Vercel / Netlify – FREE
Backend:  Render.com – FREE (750 hrs/month)
Database: MongoDB Atlas – FREE 512 MB

Total cost: ₹0

`server/` folder ready hai, bas .env me ye daalna hai:
```
MONGO_URI=mongodb+srv://...   (Atlas free)
JWT_SECRET=any-random-string
ADMIN_USERNAME=ADMIN
ADMIN_PASSWORD=SHIVAM
```

---

## QUICK REBUILD

Kuch change kiya ho to:
```
npm run build
```
Fir naya `dist/index.html` upload kar do. Bas.

---

**Recommendation:** Netlify Drag & Drop use karo. 60 second me live. Client ko link bhej do. Baad me custom domain connect kar sakte ho – wo bhi free.
