# Project: [Project Name]

> Project brief for this client. Fill what you know; leave the rest empty.
> Claude reads this after CLAUDE.md. Anything written here wins over CLAUDE.md for this project.

---

## 👤 Client
- **Name (Arabic / English):**
- **Field:** (e.g. dental clinic, perfume brand, interior studio)
- **City:**
- **Years of experience:**
- **Target audience:** (who visits the site, age, what they want)
- **What makes them different:** (1-2 lines)

---

## 📱 Contact & Social
- **WhatsApp (international, digits only, e.g. 201001234567):**
- **Phone:**
- **Email:**
- **Instagram:**
- **TikTok:**
- **Facebook:**
- **Google Maps link / address:**
- **Old website:**

---

## 🎨 Brand
- **Logo:** provided / needs design
- **Brand colors:** (hex if known, or "pick for me")
- **Vibe:** (e.g. premium, friendly, medical, luxury, playful)
- **Design direction:** auto / soft / minimalist / brutalist / awwwards
- **Motion level:** minimal / medium / rich
- **Default language on first visit:** ar / en
- **Default theme on first visit:** system / light / dark
- **Fonts:** (leave empty to let Claude pick an Arabic + Latin pair)
- **Reference sites he likes:**
- **Things he does NOT want:**

> Fixed by CLAUDE.md for every site, no need to write here: Arabic + English, RTL, light + dark mode, client image system, auto WebP.

---

## 📄 Pages & Content
- **Pages:** (e.g. Home, About, Services, Gallery, Contact)
- **Main CTA:** (e.g. Book on WhatsApp, Call, Order)
- **Contact method:** WhatsApp button / EmailJS form / both
- **Services or products:** (list, with prices if shown)
- **Copy (text):** provided by client / Claude writes it (Arabic + English)
- **Testimonials:** provided / not needed
- **Gallery / portfolio items:** (how many, which categories)

---

## 🖼️ Images & Media
- **Photos:** provided / placeholders until client uploads
- **Videos:** provided / not needed (hero video? yes / no)
- **Who uploads images later:** client (GitHub collaborator) / me
- **Client's GitHub username (if he uploads):**

---

## 🚀 Delivery
- **Platform:** GitHub Pages / Vercel / Netlify
- **Domain:** client's own (write it) / GitHub Pages link for now
- **EmailJS:** yes / no
- **Deadline:**

---

## 💬 Notes
- Hero title: its entrance is `.hero-anim` (`hero.css`). Keep it out of the `.page h1` rule in `transitions.css`: that rule would replace it, and the title would disappear about a second after the page opens
- Hero height: a minimum of one screen and never a fixed height, because on a phone the words and the cards are taller than the screen. The video is sized from the hero (140%), so its framing stays the same
- Reduced motion: no entrances, the title is there from the start
- The white title over the video, measured every 3 seconds of it at 5 screen sizes: 5.6:1 at worst
- The clinic's phone and WhatsApp number is in two files: `CTA.jsx` (booking section) and `Footer.jsx`
