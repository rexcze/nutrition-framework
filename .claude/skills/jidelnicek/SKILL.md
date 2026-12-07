---
name: jidelnicek
description: Sestaví týdenní jídelníček podle stravovacího frameworku a profilu uživatele, projde Rohlík (Zachraň a ušetři, slevy) a naplní košík. Použij při žádosti o jídelníček nebo nákup na týden.
---

# Jídelníček a košík na Rohlíku

Zdroj pravdy je `AGENTS.md` v tomto repozitáři; tady je jen postup ve zkratce. Osobní údaje jsou v samostatném soukromém repozitáři `nutrition-data` (`../nutrition-data`), do frameworku se nikdy nezapisují.

## Postup

1. Přečti `framework/` a v datech `profil.md`, poslední jídelníček (včetně „Jak to šlo“), poslední měření, `roadmap.md`, `restaurants.md` a `doplnky.md` (pokud existuje).
2. Spočítej denní cíle podle `framework/01-cile-a-vypocty.md` a fáze z profilu.
3. Vyber produkty z `produkty.yaml`; nové na Rohlíku ověř (složení vůči vylučovacímu seznamu, nutriční hodnoty) a přidej.
4. **Rohlík, Zachraň a ušetři:** nejdřív projdi tuto sekci, volitelně i zlevněné zboží. Datum spotřeby musí sedět na den, kdy se jídlo sní. Nalezené položky navrhni uživateli, porovnej cenu se zásobami doma a s běžnou cenou. Nikdy nic nepřidávej jen proto, že je ve slevě.
5. Hlídej limity z `framework/02-zlata-pravidla.md`, rozpočet a trvanlivost. Vyplň tabulku „Z mrazáku“. Když uživatel bere doplňky, započítej je do příjmů, ohlídej limity a odstupy a vyplň tabulku „Doplňky“ (`framework/07-doplnky-stravy.md`).
6. Ukaž jídelníček jako jednu tabulku den × 5 jídel (snídaně, dopolední svačina, oběd, odpolední svačina, večeře). Nic nezkracuj, nejedené jídlo označ „vynecháno“.
7. Ulož do dat jako `jidelnicky/RRRR-MM-DD.md` (datum pondělí) podle `sablony/jidelnicek.md`.
8. Naplň košík přes Rohlík MCP. Jen košík: sloty ani objednávku neřeš, potvrzuje uživatel.
