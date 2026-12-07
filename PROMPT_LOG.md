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

## Prompt 3: Generate the documentation and publish to GitHub

> *(continuation of Prompt 1: the extra credit asks for the project to be committed to GitHub)*

**What we achieved:**

- Claude created this `PROMPT_LOG.md`, plus `FEATURES.md` and `README.md`, following the rules in the assignment.
- Claude set the project up as a git repository so it can be pushed to GitHub for the extra credit.
