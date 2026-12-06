# Ewurẹ Isoko — Learn Isoko Language & Heritage

**Ewurẹ Isoko** (*Learn Isoko*) is a mobile-friendly, interactive web platform dedicated to preserving and teaching the **Isoko language** and cultural heritage. Built with a clean, bright white-to-slate editorial aesthetic and vibrant typography, it guides learners through respectful greetings, numbers, family titles, everyday market expressions, and meaningful Isoko names.

🌐 **Live Site:** [https://learnisoko.vercel.app](https://learnisoko.vercel.app)  
🐦 **Community & Support:** [@theisokos on X (Twitter)](https://x.com/theisokos)

---

## ✨ Key Features

- **5 Structured Curriculum Modules (47 Verified Entries):**
  1. **Everyday Greetings & Etiquette (7):** *Digwọ*, *Mẹrigwẹ*, *Vrẹdo*, *Ẹvẹ whẹ rọ*, *Mẹ riẹ*, *Uwoma*, *Wẹkobiruo / Do*
  2. **Numbers 1–10 (10):** *Ọvo* through *Ikpe* (including *Iso* for five and *Ire* for seven)
  3. **Family & People (7):** *Ọsẹ*, *Oni*, *Ọmọ*, *Ọmọzae*, *Ọmọtẹ*, *Oniọvo*, *Ọkpako*
  4. **Common & Market Phrases (8):** *Efe*, *Igho*, *Udi*, *Emu*, *Kọmẹ*, *Mẹ gwọlọ dẹ oware*, *Eeh*, *Ijo*
  5. **Isoko Names (15):** *Efemẹna*, *Oghale*, *Aruoriwo*, *Ọghẹnẹ*, *Efezino*, *Oghọghọ*, *Udhedhẹ*, *Obaro*, *Ọghẹnẹmairo*, *Iruo*, *Ewomazino*, *Orezimena*, *Evi*, *Orevaọghẹnẹ*, *Ọmẹna*
- **Phrase of the Day:** Daily rotating highlight with phonetic pronunciation, cultural context, and audio playback.
- **Interactive 3D Flashcards:** Tap-to-flip cards with category filtering, mastery tracking, and community dialect note submissions.
- **Quick Quiz Mode:** Randomized multiple-choice quizzes across individual categories or a mixed challenge, awarding `+15 XP` per correct answer.
- **Collapsible Cultural Dictionary:** Real-time search across Isoko orthography, English meanings, and phonetic guides, with an expandable full-category drawer.
- **Progress & Gamification:** Automatic `localStorage` persistence for daily streaks, XP points, and mastered vocabulary.
- **PIN-Locked Creator Audio Studio:** Public visitors experience a clean, read-only learning site, while contributors with the Creator PIN (default: `2026`, customizable) can unlock inline microphone recording, audio file uploads (`.mp3`, `.wav`, `.m4a`), and JSON audio manifest exports.

---

## 📁 Project Structure

```text
/
├── index.html          # Complete single-file web application (HTML, Tailwind CSS, JS)
├── social-thumb.jpg    # 1200×630 Open Graph & X (Twitter) social preview card
└── README.md           # Project documentation
```

---

## 🚀 Getting Started & Local Preview

Because **Ewurẹ Isoko** is built as a lightweight, zero-build single-file web application (`index.html`), no bundler or compilation step is required.

1. **Clone or download the repository:**
   ```bash
   git clone https://github.com/your-username/ewure-isoko.git
   cd ewure-isoko
   ```
2. **Run locally:**
   - Open `index.html` directly in any modern browser, **or**
   - Serve it with a local static server (recommended for testing microphone recording in the Creator Audio Studio):
     ```bash
     npx serve .
     ```

---

## 🎙️ Adding Authentic Native Audio Recordings

1. Open the website and click **Studio** in the navigation bar (or footer).
2. Enter the Creator PIN (`2026` by default; can be changed once unlocked).
3. Use **Record Mic** or **Upload Audio** directly on any flashcard or dictionary entry to test native pronunciations in your browser session.
4. Click **Export Manifest** to download `ewure-isoko-audio-manifest.json`, which maps every Isoko entry to its recommended `/audio/<slug>.mp3` filename for permanent hosting.

---

## 🌐 Deploying to Vercel & Social Preview Setup

1. Ensure `social-thumb.jpg` (under 1 MB, `1200×630` recommended) is placed in the root directory alongside `index.html`.
2. Push your repository to GitHub and import it into [Vercel](https://vercel.com) as a static site (no build command needed).
3. Verify that `https://learnisoko.vercel.app/social-thumb.jpg` loads directly in your browser so Open Graph (WhatsApp, Facebook, LinkedIn) and X/Twitter cards display properly.

---

## 🤝 Contributing & Support

Isoko has rich regional dialects across clans (*Oleh*, *Ozoro*, *Uzere*, *Aviara*, *Owhe*, etc.). Learners and native speakers can submit regional variations using the **Dialect Note** button on any flashcard.

- **Developed & Maintained by:** [@theisokos](https://x.com/theisokos)
- **Support the Project:** Follow and share [@theisokos on X](https://x.com/theisokos) to help preserve the Isoko language for future generations.
