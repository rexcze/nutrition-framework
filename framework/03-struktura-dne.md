# Struktura dne

Pět jídel denně, každé podle pevné šablony. Snídaně, svačiny a večeře se opakují, mění se hlavně obědy. Méně rozhodování znamená méně příležitostí to vzdát.

## Načasování

Pevné body (oběd, spánek) jsou v profilu. Zbytek se rozloží podle pravidel:

- Mezi jídly 3–4 hodiny.
- Večeře končí aspoň 3 hodiny před spaním. Ležení s plným žaludkem zhoršuje pálení žáhy a trávení.
- Pak je kuchyně zavřená: voda, čaj, nápoje bez cukru.
- Když se snídaně posune pozdě, dopolední svačina odpadá a přesune se do odpolední.

Proč: ve studii z roku 2022 měli lidé při stejném jídle posunutém o 4 hodiny později větší hlad a spálili méně energie. Přísný přerušovaný půst ale navíc nepřinesl nic oproti stejnému příjmu bez časového okna, takže stačí přirozená ~12hodinová noční pauza. Zdroje v `zdroje.md`.

Příklad pro oběd ve 12 a spánek ve 23:

| Čas | Jídlo |
| --- | --- |
| 8:00–9:00 | Snídaně |
| kolem 10:30 | Dopolední svačina, jen při hladu |
| 12:00–13:00 | Oběd |
| 14:30–15:00 | Odpolední svačina |
| 17:00–18:00 | Večeře |
| od 20:00 | Kuchyně zavřená |

Doplňky stravy, pokud je uživatel bere, mají v rozvrhu vlastní místa navázaná na jídla a spánek (nalačno po probuzení, ke snídani, před spaním). Pravidla, odstupy a limity jsou v `07-doplnky-stravy.md`; kapsle s vodou se nepočítá jako jídlo.

## Šablony jídel

| Jídlo | Šablona | Příprava | Bílkoviny |
| --- | --- | --- | --- |
| Snídaně | bílkovinný základ (řecký jogurt, skyr, vejce) + malá porce müsli nebo pečiva + ovoce | do 2 min | 20–30 g |
| Dopolední svačina | ovoce, případně + vejce nebo šunka | 1 min | 1–15 g |
| Oběd | hotové jídlo s aspoň 30 g bílkovin, jinak doplnit (2 vejce) | 3 min | 30–45 g |
| Odpolední svačina | protein nebo jiná bílkovina + zelenina; sem patří plánované sladké | 1 min | 15–25 g |
| Večeře | pečivo + hotové maso nebo ryba + sýr + zelenina; studená nebo v toastovači | do 10 min | 35–50 g |

## Variace a příprava předem

Aby plán neomrzel, doplňková bílkovina (hlavně k dopolední svačině) se střídá: vejce natvrdo, jerky, šunka, jiné. Žádné pravidlo neurčuje, kolikrát týdně co; nic nevadí, když je jedna věc dvakrát nebo třikrát po sobě, pokud je připravená.

Co se musí připravit předem (typicky vejce natvrdo na několik dnů), je krok jako vytažení z mrazáku: dostane místo v tabulce „Z mrazáku“ v jídelníčku a vlastní krátkou událost s upozorněním v kalendáři. Vařit se má v den, kdy jsou známé dny jejich spotřeby, a množství podle plánu (vejce natvrdo neloupaná vydrží v lednici asi týden, viz `05-nakup-na-rohliku.md`).

## Rychlá příprava

- Vejce natvrdo v horkovzdušné troubě: zhruba 15 minut při 150 °C, pak do studené vody.
- Zapékaná hotová jídla v horkovzdušné troubě, vršek zkřupne.
- Tuňákový nebo lososový steak na kontaktním grilu: 3–4 minuty.
- Teplá večeře: stejné suroviny v toastovači.

## Restaurace v plánu

Oběd v restauraci a hotový oběd z Rohlíku jsou rovnocenné zdroje a vybírá se mezi nimi. **Žádný pevný počet restauračních dnů neexistuje**, ani minimum, ani maximum. Co se použije v který den, rozhoduje menu, rozpočet a zbytek týdne. Podniky, odkaz na menu, kdy se menu zveřejňuje a odhady hodnot jsou v datech v `restaurants.md` (kostra v `sablony/restaurants.md`).

**Jak se vybírá.** Restaurace dostane den, kdy menu splňuje tohle:
- aspoň 30 g bílkovin v jídle, nebo jde snadno doplnit,
- nic z vylučovacího seznamu v profilu,
- smažené se vejde do týdenního limitu z `02-zlata-pravidla.md`; počítají se restaurace i hotová jídla dohromady,
- smetanové omáčky a uzeniny se vejdou do limitů,
- cena a zbytek týdne rozpočet unesou.

Den, kdy nic z menu nesedí, jde na hotový oběd z Rohlíku. Dobré menu je důvod jít do restaurace, ne povinnost. Totéž platí obráceně: týden, kdy sedí všech pět dní, může být celý v restauraci.

**Postup v týdnu.** Menu bývá známé až na začátku týdne (podle `restaurants.md`), proto se jídelníček a objednávka dělají až po jeho zveřejnění:
- **První den týdne je oběd v restauraci,** pokud uživatel neřekne jinak. Jídelníček se sestavuje po zveřejnění menu, objednávka z Rohlíku se dělá hned po něm a doručení je odpoledne.
- **Objednávka pokryje jen to, co se opravdu bude jíst:** obědy z Rohlíku jen na dny, kdy restaurace nesedla, a ostatní jídla od odpoledne prvního dne do oběda prvního dne příštího týdne. Tak odpadá zásoba hotových obědů na jistotu a nic se nevyhazuje.
- **Doručení musí přijít před večeří prvního dne.** Jinak se ten večer řeší ze zbytků nebo ze spíže. Ranní jídla prvního dne (snídaně, svačiny před doručením) pokryje předchozí objednávka.
- **Na konci týdne** zapsat do jídelníčku a do `restaurants.md`, které dny restaurace opravdu sedla.

**Hodnoty jsou odhad,** restaurace je obvykle neuvádí a chyba může být 150–200 kcal. Odhady a zkušenosti (co chutnalo, jak dlouho se jídlo čeká) se zapisují do `restaurants.md` a časem zpřesňují.

## Z mrazáku

Na rozmrazování se zapomíná, takže ho jídelníček plánuje stejně jako jídlo. Platí dvě pravidla:

- **Každé vytažení je navázané na jídlo, které se dělá stejně.** Ne „odpoledne“, ale „k odpolední svačině“. Pevný bod připomene krok líp než hodinový čas.
- **Každá mražená věc má záchranu.** Když se na vytažení zapomene, jídlo se dá udělat i rovnou z mrazáku a plán nespadne.

| Položka | Kdy vytáhnout | Jak | Když zapomeneš |
| --- | --- | --- | --- |
| Rohlíky, malé pečivo | k jídlu o 2–3 hodiny dřív (na večeři k odpolední svačině, na snídani večer předem) | na linku v uzavřeném sáčku, ať nevyschne | rovnou z mrazáku do horkovzdušné trouby, 180 °C asi 6–8 minut; nebo 20–30 s mikrovlnka a pak toastovač |
| Bochník, krájený chléb | plátky zmrazit zvlášť a brát po kusech | stejně jako rohlíky | plátek rovnou do topinkovače |
| Mražené ovoce | k večeři porci z mrazáku do misky do lednice na snídani | v lednici přes noc | rovnou zmražené do jogurtu, za 5–10 minut povolí |
| Syrové nebo marinované maso, ryba | večer předem, u tlustých kusů ráno předchozího dne | **jen v lednici**, 12–24 h, na talíři kvůli šťávě | v uzavřeném sáčku do studené vody na 30–60 minut, vodu měnit; nikdy ne na lince |
| Mražené hotové jídlo | nic, pokud obal říká ohřev ze zmrazeného | podle obalu | — |

Maso a ryba se nerozmrazují při pokojové teplotě: povrch je dlouho v teplotě, ve které se množí bakterie. Rozmrazené maso se znovu nezamrazuje a sní se do 24 hodin.

**První den týdne.** Co je potřeba už v pondělí ráno nebo v poledne (snídaňové ovoce, maso na oběd), se vytahuje v neděli večer, při večeři. Řádek pro neděli patří do tabulky „Z mrazáku“ na začátek, protože jídelníček jinak začíná až pondělím a tenhle krok by vypadl.

V jídelníčku jsou všechny tyto kroky v jedné tabulce nahoře (šablona `sablony/jidelnicek.md`): každodenní i ty, které se týkají jen jednoho dne.

## Jídla v kalendáři

Volitelné, zapíná se v profilu. Kalendář ukazuje, co je v jídelníčku; když se jídlo mění, mění se nejdřív jídelníček.

- **Každé jídlo je jedna událost** v čase z tabulky „Každý den stejně“: hlavní jídla 30 minut, svačiny 15 minut.
- **Název říká, co jíst**, krátce: „Oběd: kuřecí paprikáš“. Do popisu patří detail, kcal a bílkoviny a cesta k jídelníčku.
- **Upozornění jen tam, kde je potřeba jednat.** Krok z tabulky „Z mrazáku“ se připíše k události jídla, při kterém se dělá („Svačina: protein a mrkev · 🧊 vytáhni 2 rohlíky“), a tahle událost dostane upozornění v čase začátku. Navíc upozornění dostanou jídla, která profil vyjmenuje, typicky svačiny, na které se snadno zapomene. Ostatní jídla jsou v kalendáři bez upozornění. Když by upozornění chodilo ke každému jídlu, rychle se začne odklikávat bez čtení.
- **Krok, který nepatří k žádnému jídlu,** dostane vlastní krátkou událost s upozorněním.
- **Jen na dny jídelníčku**, žádné nekonečně opakované události. Při změně jídelníčku se události upraví.
- Události jsou soukromé, bez hostů a neblokují čas. V popisu mají značku `#jidelnicek`, aby se daly najít.
- Události bez upozornění musí mít výchozí upozornění kalendáře výslovně vypnutá, jinak dostanou to výchozí.
