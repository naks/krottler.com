# krottler.com

Familjen Krottlers sida: ett familjeträd där man klickar på en person och får deras krottler.com-adress, plus "Mejla hela trädet" (all@).

- Allt finns i `index.html`. Personerna ligger i listan `familj` i skriptet längst ned.
- Adresserna skrivs aldrig ut i klartext i källkoden, för att undvika spamrobotar.
- Den gamla WordPress-bloggen ligger i det privata repot `krottler-arkiv`.

**Egen domän:** filen `CNAME` med innehållet `krottler.com` läggs till först vid bytet (se checklistan för bytet). Innan dess visas sidan på naks.github.io-adressen.

**Gamla /axel/-länkar:** `404.html` skickar krottler.com/axel/... vidare till axel.krottler.com enligt listan i `naks/axel.krottler.com/docs/redirects.md`. Det verkar först när krottler.com pekar på GitHub Pages (vid bytet). En redirect-regel i Cloudflare ger en riktig 301 och kan läggas till som komplement.
