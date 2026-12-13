# Zombie Percussion – Step Sequencer

A simple, crisp browser-based 16-step drum machine using your zombie percussion samples.

- 4 tracks (Kick, Snare, Hi-hat, Perc)
- 20 sample variants per track
- Per-track volume + mute
- Master volume + swing
- Precise Web Audio look-ahead scheduling

## Run locally

```bash
# From this folder
python3 -m http.server 8000
```

Open **http://localhost:8000**

> Important: Do **not** open `index.html` directly via `file://` — browsers block loading the audio files that way.

---

## Make it available online (easiest options)

The whole project is static (just HTML + WAV files). Any free static host works.

### Option 1 – Netlify Drop (fastest, no account needed for quick test)

1. Go to [https://app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the **entire project folder** onto the page
3. Netlify instantly gives you a public URL (e.g. `https://random-name.netlify.app`)

You can later claim the site and add a custom domain.

### Option 2 – GitHub Pages (free + permanent)

1. Create a new GitHub repository (public)
2. Upload all files in this folder (`index.html` + `sounds/` folder + this README)
3. In the repository go to **Settings → Pages**
4. Under “Source” choose **Deploy from a branch** → branch `main` → folder `/ (root)`
5. After a minute your site will be live at:  
   `https://YOUR_USERNAME.github.io/REPO_NAME/`

### Option 3 – Cloudflare Pages

1. Go to [https://pages.cloudflare.com](https://pages.cloudflare.com)
2. Connect a GitHub repo **or** upload the folder directly
3. Build settings: leave empty (no build command needed)
4. Deploy → instant public URL

### Option 4 – Vercel

1. Install Vercel CLI or use the web dashboard
2. Import the folder / repo
3. No build settings required
4. Deploy

---

## Project structure

```
.
├── index.html          ← the whole app
├── sounds/
│   ├── kick/           ← kick_01.wav … kick_20.wav
│   ├── snare/
│   ├── hihat/
│   └── perc/
└── README.md
```

## Notes

- Total size ≈ 210 KB (very light)
- Works on desktop and mobile browsers
- All audio processing happens in the browser (Web Audio API)
- No backend or API keys required

Enjoy the zombie beats.
