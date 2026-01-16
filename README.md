# Darbo skelbimų žemėlapis – LT demo

Šis projektas – **MVP demonstracija**: Leaflet + OpenStreetMap žemėlapis, skelbimų filtras ir klasteriai. Duomenys šiame demo yra **sintetiniai** (`data/jobs.json`).

## Paleidimas lokaliai

1. Atsisiųskite ZIP ir išarchyvuokite.
2. Paleiskite paprastą statinį serverį (pasirinkite vieną variantą):

   - Python 3:
     ```bash
     cd demo_jobs_map
     python3 -m http.server 5173
     # atverkite naršyklę: http://localhost:5173
     ```

   - Node.js (npx serve):
     ```bash
     npx serve .
     ```

3. Atidarykite `index.html` naršyklėje.

## Struktūra

- `index.html` – UI + Leaflet.
- `assets/` – stiliai ir piktogramos.
- `js/app.js` – žemėlapio, filtrų ir sąrašo logika.
- `data/jobs.json` – **sintetiniai** darbo pasiūlymai Lietuvoje.

## Teisinės pastabos

- Naudojant trečiųjų šalių skelbimus (pvz., **cvbankas.lt**), būtina laikytis jų **Naudojimo sąlygų** ir gauti **raštišką leidimą / API prieigą**.
- Nekopijuokite pilnų skelbimų aprašymų be licencijos. Rekomenduojama rodyti santrauką ir **nuorodą** į originalų skelbimą.
- Gerbkite `robots.txt`, srautą ribokite, naudokite kešavimą.

## Ką pridėti vėliau

- API su `bbox` filtrais ir PostGIS.
- Geokodavimas (adresas → lat/lon) su kešu.
- Dubliatų šalinimas (hash + laiko langas).
- El. pašto pranešimai pagal geozoną.

— Paruošta: 2026-01-15
