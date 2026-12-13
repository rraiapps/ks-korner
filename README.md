# K's Korner – School Study Guides

A kid-friendly study guide website (5th grade), hosted on GitHub Pages at https://kskornerapp.com (custom domain set in `CNAME`; DNS at Squarespace).

- `index.html` – the whole site: homepage → table of contents → study guides.
- To add a guide: add a `<section id="...">` for it in `index.html` and one entry in the `GUIDES` list near the top of the `<script>`. The table of contents and guide count update automatically.

## Guides
1. Figurative Language (Reading & Writing)
2. Early Peoples & Native Americans (Social Studies)
3. The Three Branches of Government (Social Studies)
4. Decimal Number Forms (Math) – generates new numbers every time; includes a Practice Sheet
5. Appositives (Reading & Writing)
6. Sentence Combining (Reading & Writing)
7. Multiplication Facts (Math) – tables 1–16, Practice Sheet
8. Comparing Decimals (Math) – <, >, =, Practice Sheet
9. Decimals and Fractions (Math) – Practice Sheet
10. Matter (Science)
11. Properties of Matter (Science)
12. Powers of 10 (Math) – ×10/÷10, exponents, digit worth one tenth, Practice Sheet
13. Rounding Decimals (Math) – nearest whole/tenth/hundredth, Practice Sheet
14. Changes in Matter (Science) – conservation of matter, physical vs chemical changes, moving particles, lab skills & units, Practice Sheet
15. Equivalent Fractions (Math) – equivalent fractions, LCD, rewriting pairs, adding/subtracting unlike denominators, Practice Sheet
16. Adding Fractions (Math) – unlike denominators, sums over 1, 3–4 fractions, mixed numbers, equation judge, word problems, Practice Sheet
17. Maya, Aztec & Inca Civilizations (Social Studies)
18. Mixed Numbers (Math) – mixed numbers ↔ improper fractions, Practice Sheet
19. Adding & Subtracting Decimals (Math) – line up the dots, longest − shortest, money steps, word/expanded form, Practice Sheet
20. Subtracting Mixed Numbers (Math) – borrowing, 3 strategies, story equations, spot the mistake, estimating, fraction models, Practice Sheet

New guides are built with the `makeGuide(cfg)` engine in index.html (see the 6 guides above for examples).

## Prizes
Mystery boxes, a 100-plushie Prize Shelf (special series on top), Swap Shop, daily badges, series-complete trophies and Save My Stash codes. Progress is saved in the browser plus the stash code.
