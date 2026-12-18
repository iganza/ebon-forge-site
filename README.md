# ebonforgegames.com

The studio's one-page site and privacy policy. Plain HTML and CSS, no build step, hosted on GitHub Pages.

- `index.html`: studio, games, links, contact. Footer names the legal company (Apple, Google and Wise check it).
- `privacy/index.html`: privacy policy; the URL Apple and Google ask for is https://ebonforgegames.com/privacy/
- `img/`: Steam header capsules (460x215) and the Pixel rain logo, copied from `ebon-forge-marketing/media/brand/logo/`.
- `CNAME`, `.nojekyll`: GitHub Pages custom domain, and no Jekyll processing.

Preview: `python3 -m http.server 8765` in this folder, then open http://127.0.0.1:8765/

Update when a game's Steam date changes, a new game page goes public, or a game starts collecting any data
(the privacy policy says it will be updated first). Ebon Forge only; never Sparebit games.

## Publish (the user)

1. Create a public GitHub repo `iganza/ebon-forge-site`, then in this folder:
   `git init -b main && git add . && git commit -m "Studio site" && git remote add origin git@github.com:iganza/ebon-forge-site.git && git push -u origin main`
2. Repo Settings, Pages: Source "Deploy from a branch", branch `main`, folder `/`. Custom domain: `ebonforgegames.com`.
3. Namecheap, Domain List, ebonforgegames.com, Advanced DNS. Delete the parking records (the `@` URL Redirect or
   A record to 162.255.119.230, and the `www` CNAME to parkingpage.namecheap.com). Add:

   | Type | Host | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | AAAA | @ | 2606:50c0:8000::153 |
   | AAAA | @ | 2606:50c0:8001::153 |
   | AAAA | @ | 2606:50c0:8002::153 |
   | AAAA | @ | 2606:50c0:8003::153 |
   | CNAME | www | iganza.github.io. |

   Leave the Mail Settings (Google Workspace MX) and every TXT record as they are, or email stops.
4. When GitHub shows the DNS check passed, tick "Enforce HTTPS".
