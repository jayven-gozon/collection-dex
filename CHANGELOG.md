# Changelog

## v2
- Add card form is now hidden behind an "Add card" button (with Cancel)
- Rarity is a dropdown (Common to Shiny Ultra Rare, Black Star Promo) with "Add Rarity" for your own

## v1 — first release
- Pokédex-style grid of 1,025 Pokémon plus Mega, regional, Gigantamax and other forms (1,199 entries)
- Multiple figures per entry with brand and note
- Trading cards per Pokémon (English and Japanese sets, manual details)
- Brands list with counts, Unidentified fallback
- Export / import backup (JSON)
- Offline support and Home Screen install

When you update the app, bump `CACHE` in `sw.js` (for example `figure-dex-v2`) so installed copies refresh.
