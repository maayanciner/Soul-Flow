# Soul Flow by Maayan: project notes

Maayan's name is spelled **M-A-A-Y-A-N** (Maayan). Website: soulflowbymaayan.com (WordPress.com).

## Anti-Inflammatory Recipes (recipes page)

- Page: "Anti-Inflammatory Recipes" (WordPress page ID 695, slug `anti-inflammatory-recipes`; was "Maayan's Recipes"). **Published** 2026-12-11: https://soulflowbymaayan.com/anti-inflammatory-recipes/
- Page layout: full-width banner (cover block, crackers photo 702, dark overlay, like the other pages) holding the H1 + subtitle, "Why I Eat This Way" (Maayan's story), "Recipes" (published recipes, photo + title + "Get the recipe →" link), "Coming Soon" (photo + title).
- In the main menu (navigation 245) as its own top-level item named "Anti-Inflammatory Recipes" (Maayan asked for this name, not just "Recipes"), right after Events: Experiences, Events, Anti-Inflammatory Recipes, Reviews, ...; sub-links
  "All Recipes" and each published recipe. Add every new published recipe there.
- Homepage (page 4) has an "Anti-Inflammatory Recipes" section (group anchor `#recipes`, after "From My Healing Journey
  to Yours") with the crackers photo and a "See All Recipes" button.
- "Vegan" only in a recipe's own name/text when that recipe is vegan. Not every recipe will be vegan, so never use it
  in general wording (recipes page, menu, homepage, SEO for the recipes page).
- Recipe list so far:
  1. Crunchy Buckwheat Seed Crackers: **published**, page 707, https://soulflowbymaayan.com/anti-inflammatory-recipes/crunchy-buckwheat-seed-crackers-recipe/ . Full recipe: `recipes/crunchy-buckwheat-seed-crackers.md`
  2. Creamy Vegan Sweet Potato Butternut Squash Soup (sweet potato, butternut squash, carrot, onion, cashews, nutmeg, cinnamon, ginger, turmeric, salt). Coming soon; recipe not written yet.
  3. Hearty Lentil Kale Soup with Bone Broth (Gluten-Free & Dairy-Free): NOT vegan (bone broth; vegan swap = veggie broth or water). Written; DRAFT page 753 (slug hearty-lentil-kale-soup-recipe), recipe card wprm_recipe 751. Full recipe: `recipes/hearty-lentil-kale-soup.md`. On publish: menu sub-link, move from Coming Soon on 695 (title there still says "Vegan"), media 704 alt text still says "vegan".
  4. Buckwheat Almond Flour Buns: NOT vegan (1 egg). Maayan's first notes (2026-12-17): almond flour, buckwheat, water, salt, fresh thyme, ground bay leaf, 1 egg, 2 tbsp chia, 2 tbsp flax; mix to a sticky dough; top with sesame seeds + a little salt; bake 350°F, 25 min. Waiting on amounts, number of buns, shaping. Photo: buns with sesame on top, Canva, same white kitchen.

## Rules for EVERY recipe

### 1. Naming: always optimize for search

Use SEO, AI-search and marketing skills together with the Soul Flow brand:

- Lead the title with the words people actually search: main ingredients plus the dish type
  (e.g. "Creamy Sweet Potato Butternut Squash Carrot Soup", not just "Golden Sunset Soup").
- Add searchable benefit words where true: gluten-free, vegan, high-protein, gut-friendly, easy, healthy.
- Put a warm, on-brand tagline under the title (e.g. "my golden sunset soup").
- Offer 2-3 name options with the recommended one first, and explain briefly why.

### 2. Writing it up

- Maayan writes the recipe briefly; organize it neatly and check it for mistakes (missing oven temperature,
  amounts, spelling, ingredients that don't match what she said before) and ask her before changing anything
  that affects the result.
- Save the full recipe in `recipes/<slug>.md`.
- Recipe page order: H1 title, photo, tagline, "Jump to Recipe ↓" button (purple #8C7AB8 pill, href
  `#wprm-recipe-container-<card id>`), personal opening, description, recipe card (times, ingredients,
  equipment, numbered steps, notes), Tips, Questions, closing. The recipe appears ONCE, in the card only
  (Maayan: "once is enough"); no separate written Ingredients/Equipment/Instructions sections on the page.
  The .md file in recipes/ still keeps the full written recipe.

### 3. Personal opening (start of every recipe)

Before the description, write a short paragraph (about 60-90 words) in Maayan's voice. Same message every time,
said a little differently and a little better each time (never copy-paste the last one):
consistency, commitment, nutrition, self-compassion. Her story (recipes page, "Why I Eat This Way"): mom of four
boys, 38; yoga and meditation weren't enough on their own; clean eating improved her IBS (no more bloating), and
removing processed food, sugar, dairy and gluten ended the brain fatigue; we all have better and worse days, keep going
with self-compassion; slowly, slowly our taste buds adapt. Tie it to that recipe. Personal experience only, no medical claims.

### 4. Say "anti-inflammatory"

In the description, add a sentence naming the recipe's anti-inflammatory ingredients
(e.g. "They're made with anti-inflammatory ingredients like turmeric and omega-3-rich chia, flax and hemp seeds.").

### 4b. Nutrition & Health Benefits (every recipe)

- H2 "Nutrition & Health Benefits" right after the recipe card (before Tips): 5-6 bullets, bold label + one line.
  Maayan wants the HEALTH BENEFIT named, not just the nutrient: which ingredient gives what, and what it's good for
  (e.g. omega-3s from chia/flax/hemp: important for healthy brain function; zinc in pumpkin seeds: healthy skin,
  hair and nails; fiber: supports healthy digestion; calcium: strong bones). Use well-established benefits,
  worded as "important for / helps keep / supports", never "cures / heals / detoxes / cleanses".
- Maayan's ideas for the lentil kale soup: calcium from kale (absorbs well), protein from lentils soaked 8 hours,
  fiber for digestion. Say "supports healthy digestion", not "colon cleanse" (no medical claims).
- Crackers page 707 has its section (added 2026-12-11).

### 5. Questions section (for Google and AI search)

- Heading "Questions" (H2), then each question as its own H3 heading with the answer in a paragraph below
  (not bold text inside a paragraph). 3-4 real questions people search, e.g. is it gluten-free/vegan,
  substitutions, how to store, how to get the texture right.
- Set the page's `jetpack_seo_schema_type` to `faq`. (On 2026-12-11 this did not yet output FAQ data on pages;
  keep it on anyway.)

### 6. Closing (end of every recipe, word for word; "Enjoy" appears only once, so no "Enjoy!" heading above it)

> Delicious, nutritious and healthy.
>
> Enjoy! Send me pictures, and if you liked the recipe, let me know and write to me below!

### 7. Publishing checklist

- Publish only when Maayan says to.
- Recipe page = child page of 695, slug `<recipe-name>-recipe` (the photo's file name already takes the plain name).
- SEO title (`jetpack_seo_html_title`: "<Recipe name> (<benefits>) | Soul Flow by Maayan"), meta description
  (`advanced_seo_description`, ~150 characters with the main keywords), excerpt, featured image = the recipe photo
  with `_jetpack_hide_featured_image: true`, comments open.
- The theme does not show the page title, so put an H1 at the top of the content.
- Image `src` must use https://soulflowbymaayan.com/wp-content/uploads/... (not the maayanbahar-kyzcm.wordpress.com
  address the media tools return), with descriptive alt text.
- Script tags (JSON-LD Recipe schema) are stripped on this site, so don't add them by hand. Use the recipe card instead:
- Recipe card: hosting features were activated on 2026-12-11 and the **WP Recipe Maker** plugin is installed. For each
  recipe, create a `wprm_recipe` item (wpcom-content-items-create, post_type wprm_recipe, status publish, with a
  top-level `recipe` object: name, summary, image_id, servings, servings_unit, prep_time, cook_time, custom_time +
  custom_time_label, total_time, tags {course, keyword}, equipment, ingredients groups, instructions groups, notes).
  The tool warns "params_ignored: recipe", but the plugin does save it. Then insert
  `<!-- wp:wp-recipe-maker/recipe {"id":N} -->[wprm-recipe id="N"]<!-- /wp:wp-recipe-maker/recipe -->` right after
  the description (before Tips), and check rendered-page-get shows the "Recipe" JSON-LD type.
  Crackers card = wprm_recipe 731 (on page 707).
- Then update page 695: move the recipe from "Coming Soon" to "Recipes" with its photo, linked title and "Get the recipe →".
- Check the live page with wpcom-rendered-page-get.

## Recipe photos

- Hyperrealistic food photos, all with the **same background**: a bright white kitchen with fresh herbs.
  Make every photo in Canva (with a reference image) so they stay cohesive; never the WordPress image generator.
- Keep it tidy: not too many greens. Garnish = just a few parsley leaves in the center. Blended-in ingredients
  (like cashews in the soup) are never shown on top.
- Model image: Canva media `MAHdXnmwlUA` (Crunchy Seed Crackers). Use it as the reference for new images.
- Soup photo: Canva media `MAHdX36g1Cs`. Lentil soup photo: Canva media `MAHdc1GpTGM` (earlier version `MAHdX79GOUI`).
- WordPress media IDs: crackers 702, orange soup 703, lentil soup 704.
- To get full-size photos out of Canva: put them in a Canva design, export it, and give the export link to
  WordPress (wpcom-media-create source_url). Canva's download host is blocked in this environment.
