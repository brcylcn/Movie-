# 🍿 Sinemaya Gidelim Mi? (Shall We Go to the Movies?)

🇬🇧 **English** | 🇹🇷 [Türkçe](README.tr.md)

A playful way to ask someone out to the movies. The "No" button runs away, the "Yes" button keeps growing, and once the invitation is accepted, a film, date and time are picked and confetti bursts on screen. 🎉

🔗 **Live demo:** [brcylcn.github.io/Movie-](https://brcylcn.github.io/Movie-/)

> The interface is in Turkish 🇹🇷

---

## ✨ Features

- ⌨️ **Typewriter effect:** The question is typed out letter by letter.
- 🏃 **Runaway "No" button:** It dodges the cursor on hover or tap. Each dodge changes its label (e.g. "Are you sure?", "I'll buy popcorn too 🍿") and increases the escape counter.
- 📈 **Growing "Yes" button:** It gets bigger with every dodge (up to 2×).
- 🎊 **Confetti animation:** Bursts when the invitation is accepted and again when the booking is confirmed.
- 🎬 **Movie selection:** Choose from poster cards. If a poster fails to load, a fallback card with an emoji and title is shown.
- 📅 **Date & time picker:** The date defaults to tomorrow, and past dates can't be selected.
- 📩 **Email notification:** Booking details are sent to your inbox via [Formspree](https://formspree.io): name, movie, date, time and how many times the "No" button was dodged.
- 🌌 **Ambient background:** An animated gradient with floating star particles.
- 📱 **Mobile friendly:** Works on touch screens too.

## 🛠️ Built With

- HTML5
- CSS3 (animations, grid, flexbox)
- Vanilla JavaScript (Canvas API, Fetch API)
- [Google Fonts](https://fonts.google.com): Fraunces and Nunito
- [Formspree](https://formspree.io): forwards form submissions to email

No libraries, frameworks or build steps. Everything lives in a single `index.html` file.

## 📁 Project Structure

```
Movie-/
├── index.html          # The whole page (HTML + CSS + JS)
├── afisler/            # Movie posters
│   ├── odyssey.jpg
│   ├── minyonlar.jpg
│   ├── oyuncak-hikayesi.jpg
│   └── kotu-ruh.jpg
├── README.md           # English README
└── README.tr.md        # Turkish README
```

## 🚀 Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/brcylcn/Movie-.git
   cd Movie-
   ```
2. Open `index.html` in your browser. That's it! 🎉

> An internet connection is required for the email notification and fonts.

## ⚙️ Customization

### 📩 Send notifications to your own email

1. Create a free account at [formspree.io](https://formspree.io) and set up a new form.
2. Copy your form endpoint (it looks like `https://formspree.io/f/xxxxxxx`).
3. Replace this line in `index.html` with your own endpoint:
   ```js
   const formspreeUrl = "https://formspree.io/f/xxxxxxx";
   ```

### 🎬 Add or change movies

1. Put the poster image in the `afisler/` folder.
2. Add a new card inside the `movies-grid` section of `index.html`:
   ```html
   <div class="movie-card" data-title="Movie Title">
     <div class="poster-wrapper">
       <div class="poster-fallback"><div class="icon">🎥</div><div class="name">Movie Title</div></div>
       <img src="afisler/movie-title.jpg" alt="Movie Title" onerror="this.style.display='none'">
     </div>
     <div class="movie-info">
       <div class="movie-title">Movie Title</div>
       <div class="movie-genre">Genre • Genre</div>
     </div>
   </div>
   ```

### 💬 Change the question and messages

- Invitation question: the `fullQuestion` variable
- "No" button messages: the `noMessages` array
- Colors: the CSS variables in `:root` (`--accent`, `--amber`, etc.)

## 🌐 Deploying with GitHub Pages

1. Go to **Settings → Pages** in your repository.
2. Under **Source**, choose `Deploy from a branch`, then select the `main` branch and the `/ (root)` folder.
3. Save. Within a few minutes the page will be live at `https://<your-username>.github.io/Movie-/`.

## 📌 Note

Movie posters are used for demonstration purposes only. All rights belong to their respective owners.

---

Made with 💜 by Burcu Yalçın
