# Bible Studies by P.D.V. Prasad

🌐 **Live site:** https://prasadbiblestudy.com  
☁️ **Also available at:** https://bible-studies.pages.dev

A personal study of the Parables and Miracles of Jesus Christ by **Palukurty Deva Vara Prasad**, Visakhapatnam, India. Available in **English and Telugu**.

## 📖 Contents
- **28 Parables** taught by Jesus Christ (from the four Gospels)
- **34 Miracles & Healings** performed by Jesus Christ
- **Thematic Lessons** drawn from the miracles (19 in English, 18 in Telugu)

## ☁️ Hosting & Deployment
The site is hosted on **Cloudflare Pages**, connected to the GitHub repository [`sarat911/bible-studies`](https://github.com/sarat911/bible-studies). There is no build step — the files in this folder are served as-is.

Every push to `main` deploys automatically to `prasadbiblestudy.com` within about a minute:
```bash
git add -A
git commit -m "Describe your changes"
git push origin main
```

## ✏️ Updating Content
1. Edit the JSON in `data/` (`parables.json`, `parables_te.json`, `miracles.json`, `miracles_te.json`).
2. Re-bundle `js/data.js` (the site reads content from this file, not the JSON) — see the script in [MAINTENANCE_GUIDE.md](MAINTENANCE_GUIDE.md).
3. If you changed CSS or JS, bump the `?v=` version in `index.html` so browsers fetch the new files.
4. Commit and push (above).

## 🛠 Running Locally
Open `index.html` directly in a browser, or serve it:
```bash
python3 -m http.server 8181
# Then open http://localhost:8181
```

## 📁 File Structure
```
website/
├── index.html          # Main HTML (SPA shell)
├── css/
│   └── style.css       # Design system (light/dark themes, Telugu fonts)
├── js/
│   ├── app.js          # SPA router, theme & language switching
│   ├── render.js       # View renderers & English/Telugu UI text
│   └── data.js         # Generated bundle of all JSON content
└── data/
    ├── parables.json       # English parables
    ├── parables_te.json    # Telugu parables
    ├── miracles.json       # English miracles + thematic lessons
    └── miracles_te.json    # Telugu miracles + thematic lessons
```

See [DOCUMENTATION.md](DOCUMENTATION.md) for the data schema and content rules, and [MAINTENANCE_GUIDE.md](MAINTENANCE_GUIDE.md) for the full update workflow.
