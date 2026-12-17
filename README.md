# 💌 "For You" — Cute Interactive Surprise Web Page

A romantic, aesthetic single-page website designed to surprise your girlfriend, boyfriend, crush, or best friend!  
When they open the link, they see a sealed **love letter envelope** — tapping it opens the letter, starts your **background song**, reveals **6 floating polaroid photos**, **twinkling stars & golden bokeh**, **synced lyrics**, and a **custom heart-burst surprise popup** at the end.

---

## ✨ Features

- **Interactive Envelope Gate**: Tap-to-open wax-seal letter animation (with optional fullscreen).
- **6 Floating Polaroid Photos**: Gently bobbing photo frames arranged around the lyrics on both desktop and mobile.
- **Background Music Player**: Plays `your-song.mp3` automatically when the envelope opens, with a floating play/pause (`▶` / `❚❚`) button.
- **Synced Lyrics Display**: Smooth fade-in/fade-out (or optional typewriter mode) for your custom song lines.
- **Custom Surprise Popup + Heart Burst**: Ends with a sweet message, a floating heart burst animation, a custom glassmorphic popup, and a **Replay ↻** button.
- **One-Place Customization**: Edit all names, photos, lyrics, and messages in the `CONFIG` section inside `index.html`.

---

## 📁 Project Files

| File | Purpose |
| :--- | :--- |
| `index.html` | Main webpage (HTML, CSS, and JavaScript all in one file). |
| `background.jpg` | Full-screen background image behind the stars and photos. |
| `envelope.png` | Envelope image shown on the opening screen. |
| `your-song.mp3` | Background music file that plays when the envelope is opened. |

---

## 🖼️ How to Add Your Own Images, Song & Text

### 1. Add Your Own Photos (6 Floating Polaroids)
1. Pick **6 photos** you want to show (square or portrait photos work best).
2. Copy them into the **same folder** as `index.html` and name them simply, for example:
   - `photo1.jpg`
   - `photo2.jpg`
   - `photo3.jpg`
   - `photo4.jpg`
   - `photo5.jpg`
   - `photo6.jpg`
   *(Tip: avoid spaces or special characters in filenames, and keep each photo under 1–2 MB so the page loads fast on mobile.)*
3. Open `index.html` in Notepad, VS Code, or any text editor.
4. Scroll near the bottom to the `CONFIG` section and update the `photos` list:
   ```js
   photos: [
       { src: "photo1.jpg", accent: "" },
       { src: "photo2.jpg", accent: "💍" },
       { src: "photo3.jpg", accent: "" },
       { src: "photo4.jpg", accent: "💍" },
       { src: "photo5.jpg", accent: "" },
       { src: "photo6.jpg", accent: "" }
   ],
   ```
   *(You can also paste direct image URLs instead of local filenames, or change `accent` to any emoji like `"💖"`, `"✨"`, `"🌸"`, or `""` for none.)*

### 2. Change the Background Image & Envelope (Optional)
- Replace `background.jpg` in the folder with your own background photo (keep the exact filename `background.jpg`).
- Replace `envelope.png` if you want a different envelope graphic (keep the exact filename `envelope.png`).

### 3. Change the Song
- Put your `.mp3` song in the same folder and rename it to `your-song.mp3` (replacing the existing file).

### 4. Customize Names, Lyrics & Surprise Message
In `index.html`, inside the same `CONFIG` block, you can edit:
- `pageTitle`: Browser tab title (e.g. `"For You"`).
- `brandText`: Top header text (e.g. `"JUST FOR U 💍"`).
- `navText`: Subtitle under the header.
- `envelopeText`: Text inside the letter before it opens.
- `songTitle`: Title shown above the lyrics.
- `lyrics`: List of lyric lines (or personal messages!) shown one by one.
- `surprise`: The final message, button label, and popup title/message.
- `typewriterMode`: Set to `true` for typing effect, or `false` for smooth fade.

---

## 🌐 How to Generate a Free Live Link with InfinityFree

Follow these steps to host your page online for free using **[InfinityFree](https://dash.infinityfree.com/)** and get a shareable link:

### Step 1: Create an Account
1. Go to **https://dash.infinityfree.com/**.
2. Sign up for a free account (or log in if you already have one) and verify your email.

### Step 2: Create a Free Hosting Account & Subdomain
1. On your InfinityFree dashboard, click **Create Account**.
2. Choose **Free** plan.
3. Under **Subdomain**, type a cute custom name (for example: `justforu` or `ourstory2026`) and pick a free domain extension (like `.infinityfreeapp.com` or `.epizy.com`).
4. Click **Search Domain**, then **Create Account**.
5. Wait a few seconds/minutes until the account status says **Active**.

### Step 3: Upload Your Files to `htdocs`
1. In your InfinityFree dashboard, click on your new account and click **File Manager** (this opens the online file manager).
2. Open the **`htdocs`** folder (double-click it).
   > **Important:** All website files MUST go inside `htdocs/`, not outside it!
3. Delete any default placeholder file inside `htdocs` if present (such as `index2.html`).
4. Click the **Upload** button (bottom-left or top toolbar) and upload **all** of these files into `htdocs/`:
   - `index.html`
   - `background.jpg`
   - `envelope.png`
   - `your-song.mp3`
   - `photo1.jpg` through `photo6.jpg` (if you used local photo files)

### Step 4: Open & Share Your Live Link!
1. Go back to your InfinityFree dashboard and click your domain link (for example, `https://yourname.infinityfreeapp.com`).
2. Test it on your phone: tap the envelope, check that all 6 photos load, and verify the music plays!
3. Copy the link and send it to your girlfriend or friend! 💌

---

## 🛠️ Troubleshooting Tips

- **Photos or music not loading on InfinityFree?**  
  Web servers on InfinityFree are **case-sensitive**. If your file is named `Photo1.JPG`, then `CONFIG.photos` must say `"Photo1.JPG"` (not `"photo1.jpg"`). Keeping everything lowercase (`photo1.jpg`) is easiest.
- **Seeing a "Welcome" or "404" page instead of your site?**  
  Make sure `index.html` is directly inside the `htdocs/` folder (not inside a subfolder like `htdocs/Insta Reel/index.html`).
- **New subdomain not opening right away?**  
  Freshly created subdomains on InfinityFree can take 5–30 minutes for DNS to propagate. Wait a bit and refresh.
- **Testing on your computer before uploading:**  
  Just double-click `index.html` to open it in Chrome, Edge, or Safari!
