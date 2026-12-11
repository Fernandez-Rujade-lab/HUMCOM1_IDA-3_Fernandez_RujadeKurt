# Design Note: Nihontree

**Designer:** Fernandez, Rujade Kurt W. (BSIT – IDA-3)
**Theme:** Refined Sakura (soft pink and purple, white cards, dark readable text)

---

## 1. Target Audience

Nihontree is for complete beginners who want to start learning Japanese on their own, mainly students and adult learners aged 13 and up.

- **Devices:** mostly smartphones, sometimes laptops, so every page collapses to one column on small screens.
- **Connection:** often mobile data, so the site uses only HTML and CSS (no JavaScript) and just a few images.
- **Needs:** large, readable text; strong contrast; clear step-by-step lessons; and navigation that works with a keyboard.
- **Why the design fits:** the soft pink and purple feel friendly for people who may be nervous about a new writing system, while white cards with dark text keep the content easy to read.

## 2. Persuasive Goal

**Goal:** convince beginners that learning Hiragana and Katakana first is achievable and worth it, and encourage them to practice the kana instead of depending on Romaji.

How the design supports this:

- The home page puts the message first: the "IMPORTANT" note in a highlighted color explains that Romaji should only be a crutch, then points to the Hiragana and Katakana lessons.
- The four main buttons (Hiragana, Katakana, Kana Practice, Romaji) are large and placed in the order a beginner should follow.
- The lessons are short, with one idea per card and an example for each rule, so progress feels small and doable.
- Kana Practice lets learners test themselves right away, with a "Reveal answer" button that gives instant feedback.
- The FAQ answers the first question most beginners have ("Where should I start?") and repeats the same learning path.

## 3. POUR Principles

### Perceivable
*Users must be able to perceive the content.*

- Images have text alternatives (`alt`): the logo and the Hiragana and Katakana charts.
- Text has strong contrast. Body text is black on the pink background (about 10:1), and card headings are dark plum on white (about 9:1). The "IMPORTANT" heading was darkened to `#8f2347` (about 4:1, which passes for large text), and the link hover color is `#4a1a9c` (about 5:1).
- Text is large: lesson text is about 19–30px and headings are 24–40px.
- Japanese text on the Practice and Grammar pages is marked with `lang="ja"` so screen readers can pronounce it correctly, and each Japanese example on the Particles and Grammar pages comes with an English translation (Romaji too on Particles).
- Information is never shown by color alone. Practice answers are given in words, and headings, cards, and borders give structure.
- The layout adapts to small screens (media queries at 750px and 850px) without side-scrolling.

### Operable
*Users must be able to operate the interface.*

- Everything works with a keyboard: links, the ☰ menu, practice choices, and the "Reveal answer" and phrase-translator toggles.
- Keyboard focus is always visible (a 3px purple outline).
- The ☰ menu lists every page and works without JavaScript, so any lesson is reachable within 2 clicks.
- Every lesson page has a "Previous page" button and breadcrumbs, so users can always go back or see where they are.
- Buttons and links have generous padding, which makes them easier to tap on a phone.
- There are no time limits, no auto-playing media, and no moving content.

### Understandable
*Users must be able to understand the content and the interface.*

- The language of each page is declared (`lang="en"`), and plain English is used for explanations.
- Every page uses the same header, footer, and card style, so navigation feels familiar.
- Lessons go from simple to more advanced: kana, then Romaji, then particles, then grammar.
- The Help form uses visible labels, marks the required field, and states clearly that it is a demo that does not send data.
- The grammar translator states that it is a fixed phrase guide, not a free-text translator, so users know what to expect.

### Robust
*Content must work with different browsers and assistive tools.*

- Pages use standard semantic HTML5 elements (`header`, `nav`, `main`, `section`, `footer`) and native form controls, `details`, and `summary`.
- UTF-8 encoding and the viewport meta tag are set on every page so Japanese characters and mobile layouts display properly.
- No JavaScript is required, so the site still works if scripts are blocked or fail.
- Relative links and one shared stylesheet (`css/style.css`) mean the site works from any folder or host.
- Font fallbacks (`'Segoe UI'`, `'Yu Gothic'`, `'Meiryo'`) keep text readable if the Google Font cannot load.
- Verified by loading every page in a headless browser at desktop and phone widths, with no broken links or horizontal scrolling. Still to do: run the pages through the W3C HTML validator and test with a screen reader.

## 4. Credits

- **Font:** Patrick Hand by Patrick Wagesreiter, via Google Fonts (SIL Open Font License). https://fonts.google.com/specimen/Patrick+Hand
- **Accessibility reference:** W3C WAI, *Understanding the Four Principles of Accessibility* (POUR). https://www.w3.org/WAI/WCAG22/Understanding/intro
- **HTML reference:** MDN Web Docs, `<details>` element. https://developer.mozilla.org/en-US/docs/Web/HTML/Element/details
- **Hiragana and Katakana chart images:** [add the source or author of your chart images]
- **Website, content, and design:** Rujade Kurt W. Fernandez (BSIT – IDA-3)
- **Assistance:** Folder restructure, link fixes, README, and this note drafted with help from Claude (Anthropic).
