# Stravovací framework

Systém pravidel, jak jíst bez každodenního rozhodování a skoro bez vaření. Určený pro rekompozici (méně tuku, víc svalů) a pro lidi, pro které je příprava jídla věčný boj. Nákupy přes Rohlík.cz, plánování s AI agentem (Claude, Codex a další).

Framework je jen logika. Osobní údaje (míry, preference, jídelníčky) patří do samostatného, soukromého repozitáře s daty.

## Rychlý start

1. **Naklonuj** framework a vedle něj založ vlastní **soukromý** repozitář `nutrition-data` podle `sablony/README.md`:
   ```
   git clone https://github.com/rexcze/nutrition-framework
   mkdir nutrition-data && cd nutrition-data && git init
   ```
2. **Vyplň profil**: zkopíruj `sablony/profil.md` do `nutrition-data/profil.md` a doplň míry, cíl, co nejíš, rozpočet a část „Pokyny pro agenta“. Profil patří jen do tvého soukromého repozitáře.
3. **Připoj Rohlík.** Každý používá vlastní účet, nic se nesdílí.
   - Adresa Rohlík MCP serveru: `https://mcp.rohlik.cz/mcp` (přesně takhle, bez koncového lomítka). Přihlášení probíhá přes OAuth, klient tě vyzve k přihlášení do účtu Rohlíku. Potřebuješ aktivní účet u Rohlíku. Oficiální dokumentace a podmínky užití: <https://www.rohlik.cz/mcp-docs>.
   - Claude: Nastavení → Konektory → přidat vlastní konektor s touto adresou. V Claude Code: `claude mcp add --transport http rohlik https://mcp.rohlik.cz/mcp`.
   - Codex: `codex mcp add rohlik --url https://mcp.rohlik.cz/mcp`, nebo v `~/.codex/config.toml` sekce `[mcp_servers.rohlik]` s `url = "https://mcp.rohlik.cz/mcp"`.
   - Další agenti: přidej server jako vzdálený HTTP MCP server se stejnou adresou. Přihlásíš se vlastním účtem Rohlíku.
4. **Otevři agenta ve složce frameworku** (s `nutrition-data` hned vedle) a napiš: „Udělej jídelníček na příští týden.“
   - Agent si instrukce najde sám: Codex, Cursor a další čtou `AGENTS.md`, Claude Code `CLAUDE.md`, který na `AGENTS.md` odkazuje.
   - Claude Code navíc nabízí skill `jidelnicek` (`.claude/skills/jidelnicek/SKILL.md`).

Agent sestaví jídelníček, projde na Rohlíku „Zachraň a ušetři“ a slevy, naplní košík a objednávku nechá na tobě.

## Dva repozitáře

| Repozitář | Viditelnost | Obsah |
| --- | --- | --- |
| `nutrition-framework` (tento) | veřejný | principy, pravidla, výpočty, šablony, instrukce pro Clauda |
| `nutrition-data` | soukromý | profil, preference, měření, jídelníčky, ověřené produkty |

Data repozitář se zakládá ze šablon ve složce `sablony/`.

## Jak to funguje

1. **Profil** v datech určuje parametry: hmotnost, cíl, fázi, co jíš a co ne, rozpočet, denní rozvrh.
2. **Framework** z nich odvodí denní čísla a pravidla.
3. **Jídelníček** se každý týden sestaví podle frameworku a profilu a uloží do dat.
4. **Měření** ukazuje, jestli to funguje, a podle něj se upravuje fáze.

## Týdenní rutina

- **Neděle:** zapsat měření, zhodnotit uplynulý týden, sestavit jídelníček a košík. Když jsou v plánu obědy v restauraci s menu zveřejněným až v pondělí, jídelníček a košík se dělají až po jeho zveřejnění.
- **Pondělí:** doručení, pečivo do mrazáku.
- **Během týdne:** jíst podle šablony, poznámky zapsat do jídelníčku.

## Struktura

```
framework/
  01-cile-a-vypocty.md      # jak z profilu spočítat bílkoviny, kalorie, cíl
  02-zlata-pravidla.md
  03-struktura-dne.md       # šablony jídel a načasování
  04-sladke-a-chute.md
  05-nakup-na-rohliku.md    # kritéria výběru, trvanlivost, postup
  06-faze.md                # rekonvalescence, udržení, rekompozice
  07-doplnky-stravy.md      # doplňky: příjem, limity, načasování (volitelné)
  zdroje.md
sablony/                    # kostra data repozitáře
AGENTS.md                   # instrukce pro všechny agenty (Claude, Codex, Cursor…)
CLAUDE.md                   # odkaz na AGENTS.md pro Claude Code
.claude/skills/jidelnicek/  # skill: jídelníček → Rohlík → košík
```

## Upozornění

Nejde o lékařské ani nutriční doporučení. Čísla jsou orientační odhady a pokyny lékaře mají vždy přednost.
