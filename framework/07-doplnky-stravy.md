# Doplňky stravy

Volitelné. Zapíná se v profilu (část Doplňky). Doplňky nenahrazují jídlo, ale počítají se do denních příjmů a mají své místo v denním režimu. Nejde o lékařské doporučení: dávky, časování i limity si uživatel vede sám nebo podle lékaře či lékárníka, framework je jen hlídá a plánuje.

Co doplňky jsou, v jaké dávce a kdy se berou, je v datech v `doplnky.md` (kostra v `sablony/doplnky.md`). Tady jsou jen obecná pravidla.

## Co o doplňku vědět

U každého doplňku se vede:

- obsah **v jedné dávce** (kapsli, tabletě, měrce) po jednotlivých látkách, ne jen název přípravku,
- kolik dávek denně a v jakém čase,
- jak se bere: nalačno, k jídlu, před spaním, s kolika ml vody,
- s čím se nesmí potkat (odstup od jiných doplňků a léků),
- vlastní horní mez uživatele, pokud je nižší než obecná.

Obsah se bere z obalu nebo ze štítku, ne z odhadu. Údaje ze štítku se zapisují tak, jak jsou.

## Příjem látek

Doplňky se **přičítají** k příjmu z jídla, ne opačně:

- Denní příjem látky = z jídla + z doplňků. Počítá se hlavně u vitaminů a minerálů, které se v jídelníčku jinak nesledují (hořčík, vitamin C, B6, vláknina a další).
- Doplněk, který dodává vlákninu, bílkoviny nebo kalorie, se započítá do denních cílů z `01-cile-a-vypocty.md`. Nezapočítává se tiše: v jídelníčku je viditelně jako řádek.
- Limity se hlídají **zvlášť pro doplňky**, protože obecné horní meze (UL) se u některých látek týkají jen příjmu z doplňků, ne z jídla.
- Při sestavování jídelníčku se nepřidávají potraviny nebo obohacené produkty jen kvůli látce, kterou už pokrývají doplňky.

Orientační obecné horní meze pro dospělé, které slouží jako pojistka (ověřit u aktuálních zdrojů, `zdroje.md`; uživatelova vlastní nižší mez má přednost):

| Látka | Mez z doplňků | Poznámka |
| --- | --- | --- |
| Hořčík | 250 mg/den | týká se jen hořčíku z doplňků, ne z jídla; nad mez hrozí řidší stolice |
| Vitamin B6 | 12 mg/den | dlouhodobě vysoké dávky mohou poškodit nervy |
| Vitamin C | 1 000 mg/den | nad ~2 g denně hrozí potíže s trávením |

Když součet z doplňků mez překročí, agent to napíše a návrh neschválí sám: dávku mění jen uživatel.

## Načasování v denním režimu

Doplňky se plánují stejně jako jídla: jsou v denním rozvrhu (viz `03-struktura-dne.md`, část Doplňky v režimu dne) a navazují na pevné body, ne na hodinový čas. Obecná pravidla:

- **Nalačno** (po probuzení, před snídaní) se berou doplňky, u kterých to určuje obal nebo záleží na vstřebání. Vždy se sklenicí vody.
- **K jídlu** se berou doplňky, které dráždí žaludek, nebo rozpustné v tucích (vitaminy A, D, E, K). Navazují na konkrétní jídlo: „ke snídani“, ne „v 8:15“.
- **Před spaním** se berou doplňky, jejichž účel je zklidnění nebo spánek, zhruba hodinu před ním. Neplatí pravidlo 3 hodin před spaním ze zlatých pravidel: kapsle s vodou jídlem není.
- **Vláknina (psyllium) se zapíjí hodně vodou** (alespoň 300 ml na dávku) a bere se mezi jídly. Bez dostatku vody může ucpat.
- **Odstupy.** Psyllium a jiná rozpustná vláknina může zpomalit vstřebávání jiných látek, proto se bere **aspoň 2 hodiny** od ostatních doplňků a od léků. Další obecné odstupy se uvedou u konkrétního doplňku v datech, protože závisí na tom, co člověk bere.
- **Pitný režim.** Doplňky s vodou se počítají do denního pití z `01-cile-a-vypocty.md`, ale jen skutečný objem vody, ne „pití k tabletě“.

Když by se časy dvou doplňků kryly, rozhoduje odstup: dřív se posune doplněk, který není vázaný na jídlo ani na spánek.

## Co udělat při sestavování jídelníčku

1. Přečti `doplnky.md` v datech. Když neexistuje, tenhle krok se přeskočí.
2. Sečti příjem látek z doplňků a porovnej s limity (viz výše a vlastní limity v datech).
3. Doplň do jídelníčku tabulku „Doplňky“ (šablona `sablony/jidelnicek.md`): kdy, co, kolik a na které jídlo navazuje.
4. Zkontroluj odstupy proti časům jídel a mezi doplňky. Konflikt jde do poznámek jídelníčku.
5. Do příjmu dne přičti doplňky, které dodávají vlákninu, bílkoviny nebo kalorie.

## Kalendář

Když je zapnutý kalendář (`03-struktura-dne.md`, část Jídla v kalendáři), doplňky se do něj dávají jen tehdy, když to profil výslovně zapíná. Doplňek je buď připsaný k události jídla, ke kterému se bere („Snídaně: … · 💊 hořčík“), nebo, když nepatří k žádnému jídlu (před spaním, odpoledne), má vlastní krátkou událost s upozorněním. Událost doplňku má značku `#jidelnicek`.

## Změny a sledování

Změna dávky, nový doplněk nebo vysazení se zapíše do `doplnky.md` s datem. Účinek (spánek, trávení, pleť) se sleduje v `Jak to šlo` jídelníčku, aby bylo vidět, co se po změně stalo. Doplňky nejsou důvod k úpravě fáze nebo kalorií.
