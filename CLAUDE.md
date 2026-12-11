# Soul Flow by Maayan: project notes

Maayan's name is spelled **M-A-A-Y-A-N** (Maayan). Website: soulflowbymaayan.com (WordPress.com).

## Anti-Inflammatory Recipes (recipes page)

- Page: "Anti-Inflammatory Recipes" (WordPress page ID 695, slug `anti-inflammatory-recipes`; was "Maayan's Recipes"). **Published** 2026-12-11: https://soulflowbymaayan.com/anti-inflammatory-recipes/
- In the main menu (navigation 245) under Free Gifts as "Anti-Inflammatory Recipes".
- Published recipes are child pages of 695. Crackers: page 707, https://soulflowbymaayan.com/anti-inflammatory-recipes/crunchy-buckwheat-seed-crackers-recipe/ (comments open).
- Publishing notes: image src must use https://soulflowbymaayan.com/wp-content/uploads/... (not the maayanbahar-kyzcm.wordpress.com address the media tools return). The theme does not show the page title, so put an H1 at the top of the content. Script tags (JSON-LD Recipe schema) are stripped on this site, so don't add them. A photo's file name takes that slug, so recipe pages use `<name>-recipe` slugs.
- Recipe list so far:
  1. Crunchy Buckwheat Seed Crackers (buckwheat flour, chia, whole flax, hemp, sunflower, pumpkin, sesame, black sesame, nigella seeds, Himalayan salt, tarragon, turmeric; no onion powder). Full recipe: `recipes/crunchy-buckwheat-seed-crackers.md`
  2. Creamy Vegan Sweet Potato Butternut Squash Soup (sweet potato, butternut squash, carrot, onion, cashews, nutmeg, cinnamon, ginger, turmeric, salt)
  3. Hearty Vegan Lentil Kale Soup (green-brown lentils, kale, carrots, onion, fresh garlic, fresh parsley, turmeric, cumin, ginger, salt, pepper)

### Naming recipes: always optimize for search

When naming or writing any recipe, use SEO, AI-search and marketing skills together with the Soul Flow brand:

- Lead the title with the words people actually search: main ingredients plus the dish type
  (e.g. "Creamy Sweet Potato Butternut Squash Carrot Soup", not just "Golden Sunset Soup").
- Add searchable benefit words where true: gluten-free, vegan, high-protein, gut-friendly, easy, healthy.
- Put a warm, on-brand subtitle or tagline under the title (e.g. "my golden sunset soup").
- Write so AI search (ChatGPT, Google AI Overviews) can quote it: a short summary of the recipe,
  a clear ingredient list, numbered steps, prep/cook time, servings, and a short FAQ.
- Use a clean URL slug with the main keywords, plus an SEO title, a meta description and Recipe schema when publishing.
- Offer 2-3 name options with the recommended one first, and explain briefly why.

### Every recipe starts with a short personal opening

Before the recipe description, write a short paragraph (about 60-90 words) in Maayan's voice. Same message every time,
said a little differently and a little better each time (never copy-paste the last one):
consistency, commitment, nutrition, self-compassion. Her story (recipes page, "Why I Eat This Way"): mom of four
boys, 38; yoga and meditation weren't enough on their own; clean eating improved her IBS (no more bloating), and
removing processed food, sugar, dairy and gluten ended the brain fatigue; we all have better and worse days, keep going
with self-compassion; slowly, slowly our taste buds adapt. Tie it to that recipe and say "anti-inflammatory" naturally.
Personal experience only, no medical claims.

### Every recipe ends with this closing (always include it, word for word; "Enjoy" appears only once, so no "Enjoy!" heading above it)

> Delicious, nutritious and healthy.
>
> Enjoy! Send me pictures, and if you liked the recipe, let me know and write to me below!

### Writing up recipes

- Maayan writes the recipe briefly; organize it neatly and check it for mistakes (missing oven temperature,
  amounts, spelling) and ask her before changing anything that affects the result.
- Full recipe drafts live in `recipes/<slug>.md`.

### Recipe photos

- On the recipes page (draft) as a 3-column grid, photo + title each. WordPress media IDs: crackers 702, orange soup 703, lentil soup 704.
- To get full-size photos out of Canva: put them in a Canva design, export it, and give the export link to WordPress (wpcom-media-create source_url). Canva's download host is blocked in this environment.

- Hyperrealistic food photos, all with the **same background**: a bright white kitchen with fresh herbs.
- Model image: Canva media `MAHdXnmwlUA` (Crunchy Seed Crackers). Use it as the reference for new images.
- Soup photo (plain blended orange soup, a few parsley leaves in the center; cashews are blended in, never shown on top): Canva media `MAHdX36g1Cs`.
- Lentil soup photo (fewer greens, tidier): Canva media `MAHdc1GpTGM`. Earlier version: `MAHdX79GOUI`. Make every photo in Canva so they stay cohesive.
