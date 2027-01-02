# Pokémon card valuator

Estimates what a trading card is worth today from sold eBay listings, giving recent sales more weight.

- `index.html`, `config.js`, `icon.png`: the app page, served by GitHub Pages
- `test/`: the next version, being tried out
- `relay/worker.js`: a Cloudflare Worker that holds the keys and does the lookups

## Setup

1. Create a Cloudflare Worker and paste in `relay/worker.js`.
2. In the Worker's Settings, under Variables and Secrets, add these as secrets and deploy:
   - `COMPSNIPER_API_KEY`
   - `PASSCODE`, 10 or more characters
   - `ANTHROPIC_API_KEY`, optional, turns on the photo button
3. Optional, saves sales so everyone shares them: create a D1 database, then in the Worker's Bindings tab add it with the variable name `DB`. The tables are created on first use.
4. Put the Worker's address in `config.js`.
5. In this repository, open Settings, Pages, and deploy from the `main` branch, root folder.

Never put a key or passcode in this repository. Everything here is public.
