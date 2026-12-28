# Copia di menu e collezioni – 28/12/2026

Letta da Shopify (lussissimi.com). È una copia di riferimento: modificarla qui non cambia il negozio.

- `menus.json`: i 7 menu con voci, link, ordine e titoli EN (`titleEn`, `null` = nessuna traduzione). `main-menu` è quello online, `main-menu-novo` è una bozza.
- `collections.json`: le 107 collezioni con ordinamento e regole.
  - `matchType` accanto a `conditions`: `ALL` = devono valere tutte le condizioni, `ANY` = ne basta una.
  - `exclusion`: regole che tolgono prodotti dalla collezione (es. tag «друг-размер»).
  - `additionalSources`: altri gruppi di regole che si sommano al primo (solo `marki`).
  - `handpickedProducts`: prodotti aggiunti a mano, oltre a quelli scelti dalle regole.
  - `productsCount`: numero di prodotti al momento della copia, bozze comprese.

Non inclusi: descrizioni, immagini e traduzioni delle collezioni, ordine manuale dei prodotti, prodotti.
