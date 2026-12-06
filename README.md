# Hide contemporaneous accounts in plain sight

A single-page tool, live at https://indelible.cola.vin.

Write a message, publish (or timestamp) a short fingerprint of it, and later prove which words you wrote, and when, without revealing the rest.

## Use it offline

You don't need to install anything. [Download `public/index.html`](https://raw.githubusercontent.com/acolavin/indelible/main/public/index.html) (right-click → *Save link as…*) and open it in any modern browser. It's the whole app in one file and works with no internet connection.

- `public/index.html` is the whole thing: no build step, no libraries, no network requests. Save it and it works offline.
- Each word is salted (HMAC-SHA-256 of a random 256-bit key) and hashed into an RFC 6962-shaped Merkle tree with SHA-256.
- Leaf: `SHA-256(00 ‖ "mr1" ‖ n ‖ i ‖ salt_i ‖ word)`. Node: `SHA-256(01 ‖ left ‖ right)`.

## Deploy

Cloudflare Workers Builds runs `npx wrangler deploy` on every push to `main`. `wrangler.jsonc` serves `public/` as static assets and attaches the `indelible.cola.vin` custom domain.
