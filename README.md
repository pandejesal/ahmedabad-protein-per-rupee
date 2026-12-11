# Protein Per Rupee — Ahmedabad Fast Food Index

Interactive chart of every major fast-food chain in Ahmedabad ranked by **protein per rupee**, with **calories, fat, protein per 100 kcal (leanness)** and fat verdicts — because protein with a fat bomb attached is a bad deal.

**Live site:** https://pandejesal.github.io/ahmedabad-protein-per-rupee/

## Champions (Dec 2026)
- **Best Veg overall:** Domino's Pizza Mania Classic — ₹50, ~17g protein (₹2.92/g)
- **Best Non-Veg overall:** KFC Smoky Red Grilled 2pc — ₹195, 42g (₹4.64/g)
- **Best bulk buy:** KFC Wednesday 15pc Bucket — ₹399, ~134g (Wednesdays only)
- **Most protein in one item:** Pizza Hut Southern Fiery Chicken Personal — 50.3g
- **Leanest protein:** BK Boneless Wings (15.8g per 100 kcal), KFC Smoky Red (12.3)

## What's inside
- `index.html` — the whole site (no build step): hero champions, leanness strip, sticky filters (Veg/Non-Veg-Egg, budget tiers ₹100–350, chain, search, sort), complete sortable chart, per-chain winner cards, budget winners, methodology notes.
- Data from official chain nutrition sheets: McDonald's Apr-2024 (West&South), Burger King Jul-2026, KFC V6 Mar-2026, Pizza Hut India PDF, Subway Aug-2026, Domino's live menu JSON, Taco Bell India 01.04.26, La Pino'z / Wow! Momo per-100g data. Prices: Ahmedabad official/dine-in (delivery premiums noted). `[est]` flags mark derived values.

## Run locally
Open `index.html` in any browser. No dependencies beyond Google Fonts.

Full research reports (25-agent swarm, Dec 2026) are kept separately: `Ahmedabad_Protein_per_Rupee_2026.md` (v2) and `Ahmedabad_Simplified_List.md`.
