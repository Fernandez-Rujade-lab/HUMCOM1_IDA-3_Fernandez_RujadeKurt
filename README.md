# HANDOFF: Nihontree – Basic Japanese Lessons

---

## 1. Student Information

- **Name:** Fernandez, Rujade Kurt W.
- **Course & Section:** BSIT – IDA-3
- **Root Folder Name:** [Activity Number], Fernandez - Folder
- **Date of Week 1 Check:** [Month Day, Year]
- **No-Switch Policy:** [ ] I understand that my theme is LOCKED after the Week 1 check and I cannot change it later.

---

## 2. UX Project Proposal

### 2.1 User Problem

Many beginners find it hard to start learning Japanese because the writing system (Hiragana, Katakana, and Kanji) looks overwhelming, and they fall back on Romaji, which is not how Japanese is actually written. Nihontree helps by teaching the two kana alphabets first, in short and clear lessons with charts, pronunciation rules, example sentences, and practice questions.

### 2.2 Target Audience

- **Age range:** 13 years old and up (students and adult beginners)
- **Who they are:** Complete beginners in Japanese who want to learn the basics on their own
- **Devices they use:** Mostly smartphones, sometimes laptops
- **Internet access:** Often mobile data, so pages are light (plain HTML and CSS, no JavaScript, only a few images)
- **Accessibility needs:** Large readable text, strong color contrast, and navigation that works with a keyboard
- **How this affects my design:** Big readable type, a simple menu that lists every page, large buttons, consistent page layouts, and a layout that stacks into one column on small screens

### 2.3 Chosen Aesthetic Theme

- **Theme name:** Refined Sakura
- **3 mood words:** soft, friendly, clear
- **Why this theme fits my users:** Pink and purple feel welcoming and playful for beginners, while white cards and dark text keep the lessons easy to read.

### 2.4 Interface Goals

1. Users can reach any lesson page from the home page or from the ☰ menu within 2 clicks.
2. Users can send a message or suggestion through the Help page (demo form; it does not submit data yet).
3. Users can read all text comfortably on a phone without side-scrolling.

---

## 3. Design Tokens Summary

Copied from the `:root` block in `css/style.css`.

| Token Name             | Value                              | Where I Use It                                   |
| ---------------------- | ---------------------------------- | ------------------------------------------------ |
| --color-primary        | #913cff                            | Header and card borders, focus outlines, accents |
| --color-secondary      | #c7476b                            | Highlights, example-box borders, link hover      |
| --color-secondary-dark | #8f2347                            | "IMPORTANT:" heading (better contrast on pink)   |
| --color-bg             | #f39ab5                            | Page background                                  |
| --color-surface        | #ffffff                            | Header, footer, and card backgrounds             |
| --color-text           | #000000                            | Main text                                        |
| --color-heading        | #713556                            | Card headings                                    |
| --color-link           | #0000ff                            | Links in the introduction                        |
| --color-link-hover     | #4a1a9c                            | Introduction link hover                          |
| --font-main            | 'Patrick Hand', 'Segoe UI', 'Yu Gothic', 'Meiryo', cursive | All text |
| --font-size-base       | 16px                               | Normal text size                                 |
| --space-md             | 16px                               | Normal gaps and bottom margins                   |

---

## 4. Folder Structure

```plaintext
[Activity Number], Fernandez - Folder/
├── index.html
├── README.md
├── DESIGN-NOTE.md
├── css/
│   └── style.css
├── images/
│   ├── Nihontree.png
│   ├── Hiragana.jpg
│   └── Katakana.jpg
└── pages/
    ├── about.html
    ├── faq.html
    ├── grammar.html
    ├── help.html
    ├── hiragana.html
    ├── katakana.html
    ├── particles.html
    ├── practice.html
    └── romaji.html
```

---

## 5. Progress Log

- [x] **Week 1:** Folder created, :root tokens added, proposal written
- [x] **Week 2:** Semantic HTML, navigation (Home, About us, and a ☰ menu with all pages), form card (Help page), centered layout
- [ ] **Week 3:** In progress. Done so far: folder restructure (`pages/`, `css/`, `images/`), working links and ☰ menu, About page, README, and Design Note

---

## 6. Handoff Notes

- **What is finished:** All pages are linked correctly and share one stylesheet (`css/style.css`). Pages: Home, Hiragana, Katakana, Kana Practice, Romaji, Particles, Grammar, FAQ, Help, and About. The ☰ menu works without JavaScript and lists every page. Pages stack into one column on phones.
- **What is not finished yet:** The Help form is a demo (Send does nothing). Kana Practice is a fixed, JavaScript-free set (no shuffling or scoring).
- **Known problems or bugs:** The three image files (`Nihontree.png`, `Hiragana.jpg`, `Katakana.jpg`) must be placed in `images/`; until then the logo and charts show only their alt text. The Patrick Hand font loads from Google Fonts, so without internet the site falls back to a default font.
- **Next steps:** Add the image files, fill in the date and folder name above, and add the Hiragana and Katakana quiz pages.

---

## 7. Sources and Credits

- Patrick Wagesreiter. *Patrick Hand* (font, SIL Open Font License). Google Fonts. https://fonts.google.com/specimen/Patrick+Hand
- W3C Web Accessibility Initiative. *Understanding the Four Principles of Accessibility* (POUR). https://www.w3.org/WAI/WCAG22/Understanding/intro
- MDN Web Docs. *The Details disclosure element* (used for the ☰ menu and the answer reveals). https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details
- Hiragana and Katakana chart images: [add the source or author of your chart images]
- Folder restructure, link fixes, README, and Design Note drafted with help from Claude (Anthropic).
