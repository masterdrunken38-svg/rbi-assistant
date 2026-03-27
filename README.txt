# RBI Grade B Assistant — Deployment Guide
## Your AI study assistant, live 24/7

---

## STEP 1 — Create a Netlify account
Go to https://netlify.com and sign up free.

---

## STEP 2 — Upload this folder to Netlify

Option A (Easiest — drag & drop):
1. Go to https://app.netlify.com
2. Click "Add new site" → "Deploy manually"
3. Drag the entire `rbi-deploy` FOLDER onto the page
4. Wait ~30 seconds — you get a live URL!

Option B (GitHub — recommended for updates):
1. Create a free GitHub account at github.com
2. Create a new repository called "rbi-assistant"
3. Upload all files from this folder
4. In Netlify: "Add new site" → "Import from Git" → connect GitHub → select repo
5. Deploy!

---

## STEP 3 — Add your Gemini API Key (MOST IMPORTANT)

This is what makes the AI actually work.

1. In Netlify dashboard, go to your site
2. Click: Site configuration → Environment variables
3. Click "Add a variable"
4. Key:   GEMINI_API_KEY
   Value: (paste your Google Gemini API key here)
5. Click Save
6. Go to Deploys → click "Trigger deploy" → "Deploy site"

⚠️  NEVER put your API key inside the HTML or JS files.
⚠️  NEVER share your API key with anyone.
✅  Netlify environment variables are private and secure.

---

## STEP 4 — Open your live URL

Your assistant is now live 24/7 at your Netlify URL.
Example: https://your-rbi-assistant.netlify.app

Bookmark it. Add it to your phone home screen as an app:
- Android: Open in Chrome → 3 dots menu → "Add to Home Screen"
- iPhone: Open in Safari → Share button → "Add to Home Screen"

---

## FILE STRUCTURE (do not change)

rbi-deploy/
├── index.html                  ← Your full assistant
├── netlify.toml                ← Netlify config (do not edit)
├── netlify/
│   └── functions/
│       └── chat.js             ← Secure API backend (do not edit)
└── README.txt                  ← This file

---

## COSTS

Google Gemini API free tier: generous free quota daily.
For study use (a few hours/day): likely FREE or under ₹5/day.
Monitor usage at: https://aistudio.google.com

---

## UPDATING THE ASSISTANT

If you want to update the HTML later:
- Netlify drag & drop: just drag the new folder again
- GitHub: push updated files → auto-deploys

---

## TROUBLESHOOTING

"Connection failed" error:
→ Check that GEMINI_API_KEY is set in Netlify environment variables
→ Make sure you triggered a redeploy after adding the key

"Function not found" error:
→ Make sure you uploaded the FOLDER not just index.html
→ The netlify/functions/chat.js file must be included

Page loads but AI doesn't respond:
→ Open browser console (F12) → look for error messages
→ Make sure your Gemini API key is valid and active

---

Good luck with your RBI Grade B preparation! 🏦
