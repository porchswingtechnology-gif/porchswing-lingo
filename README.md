# Porchswing Lingo

**Learn the lingo your grandkids speak.** A free web app by [Porchswing Technology](https://porchswingtechnology.com) that teaches seniors modern slang, tech terms, texting abbreviations, and social media lingo through flashcards and quizzes.

**Live at:** [porchswinglingo.com](https://porchswinglingo.com)

## Site Structure

```
index.html        → Landing page (porchswinglingo.com)
app/index.html    → Flashcard & quiz app (porchswinglingo.com/app)
```

## How to Add New Words Monthly

1. Open `app/index.html`
2. Find the `LINGO` object in the `<script>` section
3. Add new entries to any category array:

```javascript
{ word: "New Word", def: "What it means", example: '"Example sentence using the word."', isNew: true },
```

4. Set `isNew: true` for the current month's additions (shows a "NEW" badge)
5. Change last month's words from `isNew: true` to `isNew: false`
6. Commit and push — Netlify auto-deploys

## How to Set Up Google AdSense

1. Sign up at [adsense.google.com](https://adsense.google.com)
2. Add your site URL and wait for approval (1-14 days)
3. Create Display Ad units
4. In `app/index.html`, replace `ca-pub-XXXXXXXXXXXXXXXX` and `data-ad-slot="XXXXXXXXXX"` with your real values
5. Uncomment the AdSense `<script>` tags at the bottom of the file

## Deployment

This site auto-deploys on Netlify when you push to the `main` branch.

## Built By

**Porchswing Technology** — In-home technology assistance for seniors since 2017.
[porchswingtechnology.com](https://porchswingtechnology.com) | [Contact@PorchswingTech.com](mailto:Contact@PorchswingTech.com)
