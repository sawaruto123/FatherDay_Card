# Father's Day Card

A six-scene letter for Dad. Each line fades in over a warm paper background. The dots at the bottom show how far you are through the letter.

## Open the card

Download [index.html](index.html) and open it in a browser. Everything runs in one file without a build step. The card requests Cormorant Garamond and Inter from Google Fonts, with local serif and sans-serif fallbacks when offline.

- By default, the letter plays automatically. Select **play again** after the last scene to restart.
- With **Reduce Motion** enabled on your device, the card starts still. Choose **next** to read at your own pace. The last button changes to **play again**.
- You can use Tab to focus the button, then Enter or Space to activate it.

## Write your own letter

Edit the `scenes` array near the end of `index.html`. Each object is one scene. Keep at least one entry. Use `eyebrow` for the small heading or leave it empty. Use `<em>` for emphasis and `<br>` for a line break.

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
];
```

Save the file and reload it. Check the longest line on a phone and in landscape orientation before sharing. Only paste HTML you trust, as the browser renders the markup directly.
