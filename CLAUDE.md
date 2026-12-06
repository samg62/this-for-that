# This ⇄ That

An ingredient substitution web app. Search for an ingredient you're missing and see substitutes with a ratio, a quality rating, texture and flavor impact, and notes.

- Live site: https://this-for-that.vercel.app
- Owner: Sam. Most review happens on an iPhone, so check mobile layout first.

## Stack

- Vite + React 18 + Tailwind CSS 3, with icons from `lucide-react` and `@vercel/analytics`
- `npm run dev` starts the local server and `npm run build` makes a production build
- Hosted on Vercel, which deploys from GitHub (`samg62/this-for-that`)

## Structure

- `src/App.jsx`: the whole UI in one component. `selectedIngredient` switches between the ingredient list and an ingredient's page.
- `public/ingredients.json`: all the data, loaded at runtime. Each ingredient has `id`, `name`, `category` and `substitutes`. Each substitute has `name`, `ratio`, `quality` (`excellent`, `good` or `acceptable`), `contexts`, `dietaryTags`, `textureImpact`, `flavorImpact` and `notes`.

## How to ship a change

1. Make a branch off `main` for each change.
2. Run `npm run build` before pushing to catch errors.
3. Push the branch and open a PR. Vercel posts a preview URL.
4. Sam checks the preview on his phone. Merge to `main` only after he approves. Merging deploys to production.

Never push straight to `main`.

## Design decisions

- On an ingredient's page, the only way back is the "‹ All ingredients" link at the top left (44px tap target). There's no Back button and no arrow badge on the header card, because two arrows were confusing. (PR #1)
- The search bar only shows on the ingredient list and is hidden on an ingredient's page. The search text is kept when going back. (PR #2)
- The open ingredient is in the URL (`?item=baking-powder`), so iPhone swipe-back returns to the list and ingredient links can be shared. "‹ All ingredients" steps back in history when there's a list entry behind it.
- Headings use sentence case, like "Instead of baking powder".

## Ideas not done yet

- Show ratios as kitchen fractions (¼ tsp) instead of decimals (0.25 tsp) in `ingredients.json`.
- Note that baking soda + cream of tartar reacts right away (unlike store-bought double-acting baking powder), for example "bake right away".
- Add bottom padding with `env(safe-area-inset-bottom)` so Safari's toolbar doesn't cover the last card.
