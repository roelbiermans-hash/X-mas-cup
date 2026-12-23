X-MAS CUP – gedeelde webapp via GitHub JSON + Cloudflare Worker

1. Open index.html en zoek bovenaan in het script:
   const API_URL = "https://VUL-HIER-JE-WORKER-URL-IN.workers.dev/api/scores";
2. Vervang dit door jouw echte Worker-URL, bijvoorbeeld:
   const API_URL = "https://xmas-cup-api.jouwnaam.workers.dev/api/scores";
3. Bewaar index.html en upload ALLE bestanden uit deze map naar je bestaande hosting.
4. De Worker moet de variabelen GITHUB_TOKEN (Secret), GITHUB_OWNER,
   GITHUB_REPO, GITHUB_BRANCH en ALLOWED_ORIGIN bevatten.
5. De GitHub-repository moet data/scores.json bevatten.
6. Open de app. De centrale scores worden bij het laden opgehaald.
   Wijzigingen aan spelers of scores worden automatisch naar GitHub geschreven.

Let op:
- Zet de echte GitHub-token nooit in index.html.
- Gebruik voor ALLOWED_ORIGIN exact de origin van je website, zonder slash achteraan.
- Deze basisversie synchroniseert wijzigingen automatisch, maar is bedoeld voor
  één score-invoerder tegelijk. Gelijktijdige wijzigingen kunnen elkaar overschrijven.
- Lokale browseropslag blijft als noodkopie bestaan.
