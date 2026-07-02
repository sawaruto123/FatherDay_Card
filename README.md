# ✉️ Father's Day Animated Web Card

A beautiful, minimalist, and animated web-based greeting card designed for Father's Day. It features gentle text transitions, a warm color palette, and floating dust-like particles to create a cinematic and heartfelt experience.

## ✨ Features

* **Cinematic Text Sequence:** Heartfelt messages fade in and out smoothly using CSS animations.
* **Floating Particles Effect:** Gentle, warm "dust" particles drift up the screen, created with lightweight vanilla JavaScript.
* **Progress Indicator:** Small dots track the progress of the message sequence.
* **Replay Functionality:** A subtle "play again" button appears at the end of the sequence.
* **Fully Responsive:** Perfectly scales for both mobile and desktop screens.
* **Zero Dependencies:** 100% Vanilla HTML, CSS, and JavaScript contained in a single, lightweight file.

## 🚀 How to Use

1. Download or clone this repository.
2. Open the `index.html` file in any modern web browser (Chrome, Firefox, Safari, Edge).
3. Watch the animation play automatically!

## 🛠 Customization (Personalize Your Message)

You can easily personalize the card for your own dad by editing the `scenes` array located inside the `<script>` tags at the bottom of the `index.html` file.

```javascript
const scenes = [
  {
    eyebrow: "a small letter for",
    html: '<div class="line">Dad</div>'
  },
  {
    eyebrow: "",
    html: '<div class="line">There are people who <em>show up</em><br>once in a while.</div>'
  },
  // ... add or modify scenes here
];
