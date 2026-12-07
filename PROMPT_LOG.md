# Prompt Log

This file records every prompt I gave the AI coding agent (Claude) while building **Wander Japan**, with a short note on what we achieved after each one.

---

## Prompt 1: Start the final project

> now help me do this asssignment too and make sure to include the extra credit because i need this fucking extra credit. ask me questions but not too many questions on how you should design the website and the topic of the website and also what kind of images you need?

*(I also attached a screenshot of the final project instructions.)*

**What we achieved:** Claude asked four quick questions instead of guessing. My answers:

- **Topic:** "i want the topic to be about japan, like things to do in japan"
- **Style:** Warm and friendly
- **Images:** "you find images related to japan, whether it is food, culture, sites, and you download it"
- **GitHub:** Yes, I have an account

Based on these answers, Claude:

- planned a 3-page travel guide: **Home**, **Where to Go** and **Food & Culture**
- searched Wikimedia Commons for free-to-use Japan photos and picked 20 photos covering places, food and culture
- picked a warm color palette (cream, torii-gate red, matcha green) and rounded fonts (Zen Maru Gothic and Nunito)
- built the layout with CSS Grid and Flexbox, mobile first, with a tablet/desktop breakpoint at 768px

---

## Prompt 2: Upload the photos

> *(uploaded `japan-photos-bundle.json`, the photo file Claude downloaded through my browser)*

**What we achieved:**

- Claude pulled the 20 chosen photos out of the file, resized them to 1400px wide and saved them in `images/`.
- Claude wrote all three pages and a photo credits section that gives each photographer and license.
- Claude tested the site at desktop and phone sizes: all images load, all links work and the phone menu opens and closes.
- Claude fixed two small layout problems. The hero photo credit overlapped the button on phones, and the card labels were stretching full width.

---

## Prompt 3: Generate the documentation

> *(continuation of Prompt 1: the assignment asks for a PROMPT_LOG, FEATURES and README)*

**What we achieved:** Claude created this `PROMPT_LOG.md`, plus `FEATURES.md` and `README.md`, following the rules in the assignment.

---

## Prompt 4: Create the GitHub repository

> do i need to put anything here?

*(I sent a screenshot of GitHub's "Create a new repository" page.)*

**What we achieved:** Claude explained how to fill in the form: give the repository a name, make it **Public** so my teacher can see it, and leave the README, .gitignore and license options off because the project already has a README. I created the repository `swagjoker/japan`.

---

## Prompt 5: Upload the project to GitHub

> ok i created it. so now control the github and please help

**What we achieved:** Claude used GitHub's upload page in my browser to commit the project in steps:

1. The three HTML pages and the three `.md` files
2. `css/style.css`
3. `js/menu.js`
4. The 20 photos in `images/`

Then Claude checked that every file appears in the repository and updated this prompt log.
