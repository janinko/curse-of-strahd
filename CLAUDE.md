---
publish: false
---
# Curse of Strahd — pokyny pro Claude

## Přehled repozitáře

Osobní wiki pro kampaň Curse of Strahd, psaná česky. Obsah tvoří propojené markdown soubory — zápisky ze sessions, postavy, místa, úkoly, texty a události.

## DŮLEŽITÉ: Zdroje dat

**Při odpovídání na otázky o obsahu kampaně (postavy, místa, události, úkoly, lore atd.) MUSÍŠ:**
- Používat **pouze** informace z lokálních souborů v tomto repozitáři
- **Nikdy** nepoužívat internetové vyhledávání (WebSearch, WebFetch)
- **Nikdy** se nespoléhat na znalosti z trénovacích dat o oficiálním modulu "Curse of Strahd"

Důvod: **zamezení spoilerům** z oficiálního modulu. Vždy hledej a čti lokální markdown soubory.

## Mapa souborů

| Soubor                          | Obsah                                                                                                                 |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `index.md`                      | Rozcestník: poslední zápisky + přehled úkolů (aktivní, probíhající, splněné)                                          |
| `Osoby a skupiny.md`            | Všechny postavy a skupiny (NPC), abecedně — vlastnosti, motivace, vztahy; hlavní reference pro cokoliv ohledně postav |
| `Hráčské postavy.md`            | Profily hráčských postav (Abukai, Aurelius, Malakai, Nethar, Rheya) — původ a zázemí                                  |
| `Strád von Zarovič.md`          | Dedikovaný profil Stráda — vzhled, pozorování ze setkání, zvěsti, rodina                                              |
| `Místa.md`                      | Přehled domén hrůzy a dalších míst ve světě; rozcestník pro ostatní soubory `Místa - *`                               |
| `Místa - Barovie.md`            | Lokace v Barovii (vesnice, Vallaki, Krezk, Ravenloft, vinařství, jezera…) — hlavní reference pro místa kampaně        |
| `Místa - Jantarový chrám.md`    | Detailní popis Jantarového chrámu po patrech a místnostech                                                            |
| `Místa - Materiální pláň.md`    | Lokace mimo Barovii (Liamova tvrz, Bowshot…) — kde kampaň začala                                                      |
| `Místa - panství Dorstových.md` | Detailní popis panství Dorstových po místnostech                                                                      |
| `Časová osa.md`                 | Chronologický přehled dějin Barovie od 3. stol. do současnosti (rok ~735)                                             |
| `Zápisky/`                      | Zápisky ze sessions — narrativní tok kampaně, chronologicky                                                           |
| `Úkoly/`                        | Aktivní, probíhající a splněné questy s detaily a progress checklisty, některé se statusovým prefixem (✅, ☑️)         |
| `Události/`                     | Historické události ve světě (dobývání Barovie, útoky, slavnosti) — lore mimo sessions                                |
| `Texty/`                        | In-game texty nalezené ve světě: dopisy, deníky, smlouvy, legendy                                                     |

## Struktura obsahu

### Systém odkazů
Soubory používají wiki-style odkazy:
- `[[NázevSouboru]]` — odkaz na jiný markdown soubor
- `[[NázevSouboru#Sekce]]` — odkaz na konkrétní sekci
- Odkazy se odkazují na názvy souborů bez přípony `.md`

### Formát časové osy
`Časová osa.md` obsahuje:
- Historické události podle roku (3xx–735)
- Aktuální herní data ve formátu: `# Oťávra 735` s fázemi měsíce
- Odkazy na zápisky ke každému datu

## Zápisky ze session

### Obecná zásada: zápisky = děj, dokumenty = fakta

Fakta (vlastnosti postav, popis lokací, zjištěné informace) patří do příslušných dokumentů (`Osoby a skupiny.md`, `Místa - Barovie.md` atd.). Zápisky (soubory ve složce `Zápisky`) zachycují **děj a narrativní tok** session — co se stalo a proč to bylo důležité. Překryv obou je v pořádku, ale zápisky by neměly být faktografickým výpisem.

### Struktura zápisků

- Soubor začíná nadpisem s herním datem: `## 21. Oťávra`. Session přesahující půlnoc má jeden takový nadpis pro každý den.
- **První úroveň odrážek = scény** (nebo důležité podscény). Pište je jako úvod do scény, ne jako výčet faktů.
  - Příklad: *"Vydali jsme se k elfům, požádat Kasimíra, aby nám dělal průvodce"* — říká co, proč a nastavuje kontext.
- Sub-odrážky rozvádí klíčové momenty scény.
- Méně důležité scény dostanou méně prostoru — stačí jedna odrážka s odkazem.
- Pokud scéna k něčemu vedla (konec boje, výsledek jednání), nevynechat to.
- Pokud je zajímavé, jak k objevu došlo, zapsat i cestu k němu, ne jen výsledek.
- Citáty a výčty, které si zaslouží vlastní řádky, jdou jako sub-odrážky pod odrážku, která je uvozuje.

### Co patří do zápisků

- Rozhodnutí skupiny a jejich kontext (i konflikty mezi postavami)
- Narrative beats — co se stalo, jaký to mělo dopad
- Atmosferické a flavor detaily (`Nethar učil havrana Krabana říkat slova`)
- Výsledky průzkumu/prozkoumání — jen pokud jsou narativně důležité; jinak stačí zmínka a detaily jdou do dokumentu lokace/postavy

### Co patří do dokumentů, ne zápisků

- Detailní popis lokací a jejich obsahu → `Místa - Barovie.md`
- Vlastnosti, motivace a vztahy postav → `Osoby a skupiny.md`
- Výsledky identifikace předmětů, magie, rituálů → příslušná sekce
- Výsledky průzkumu lokace → sekce té lokace v `Místa - Barovie.md`
- Teorie a dohady skupiny k otevřené otázce → soubor úkolu; zápisek je zmíní jen tehdy, když vznikly během session a mají narativní váhu

### Věrnost tomu, co se stalo

- Do wiki patří jen to, co postavy vědí (IC). Znalosti hráčů mimo hru (OOC) se nezapisují.
- Rozlišovat, co postavy přímo viděly či slyšely, od toho, co si domyslely. Dohady psát jako dohady skupiny: *"Domýšleli jsme se, že…"*, *"usoudili jsme, že…"*.
- Nespojovat entity bez důkazu (nalezená mrtvola není automaticky postava, o které se mluvilo).
- Přesné počty místo vágního plurálu: *"dva duchové"*, ne *"duchové"*.
- Nepřiostřovat formulace: *"byl ochoten se hole vzdát"* není *"hůl odmítl"*. Držet se toho, co se stalo.
- Časovou perspektivu držet v době děje: *"(tehdy už bývalý) pán"* znamená bývalý z pohledu vypravěče dnes, ne v době vyprávěné události.
- Procedurální detaily bez dopadu na děj (kdo první přeřízl lano) do zápisku nepatří.
- Vysvětlení, jak funguje schopnost postavy, a nejisté detaily o tom, kde přesně předmět je, do zápisku nepatří.
- Pokud postava při vyprávění pojmenuje věc po svém a z kontextu nebo odkazu poblíž je jasné, o co jde, lze její slovo ponechat v uvozovkách kvůli autenticitě (*Kasimírův „sarkofág“*).
- Přímá řeč v ručních poznámkách bývá zkrácená. V zápisku ji lze stylisticky přeformulovat, aby zněla přirozeně, pokud se nemění význam.

### Styl

- Psáno v první osobě množného čísla (*"vydali jsme se"*, *"zastavili jsme se"*)
- Nespojovat dvě myšlenky pomlčkou na jednom řádku — navazující myšlenka patří jako vnořená odrážka na nový řádek
  - Špatně: *"Narazili jsme na mrtvolu — ožila a strhl se boj"*
  - Správně: odrážka *"Narazili jsme na mrtvolu"* a pod ní sub-odrážka *"Ožila a strhl se boj"*
- Hráčské postavy tučně: **Malakai**, **Nethar**, **Rheya**, **Aurelius**
- Ostatní postavy a místa jako Obsidian odkazy: `[[Osoby a skupiny#Kasimir Velikov|Kasimír]]`
- Předmět, který už má ve wiki zavedené české pojmenování, psát tak, ne zkratkou z poznámek (*„magický vak“*, ne *„BoH“*)
- Název souboru: číslo + výstižný název zachycující téma session (ne doslovný popis)
  - Minimálně 2 slova
  - Nesmí být tak obecné, aby sedělo na jakoukoliv session
  - Dobré je, pokud má náznak více významů: více věcí ze session, dva pohledy na totéž, slovní hříčka, nebo reference (na dřívější události v kampani, nebo popkulturní)
  - Příklady dobrých názvů z kampaně: *"A kurva, havran"*, *"In vino somnium"*, *"Smrtební hostina"*

## Aktualizace dokumentů po session

Každý nový fakt ze session má domovský dokument:

- Nové postavy → `Osoby a skupiny.md`, nadpis `##` zařazený abecedně (ověřit okolní nadpisy). Postavy podřízené jiné (rodina, družina) jako `###` pod ní.
- Nové poznatky o existující postavě → její stávající záznam.
- Nové poznatky o lokaci → sekce lokace v `Místa - Barovie.md` (nebo jiném `Místa - *`). Přepisovat čistě, jako by text byl od začátku správný.
- Do záznamu postavy a místa patří trvalé fakty. Dočasný stav (kde postava právě je, co zrovna chce) a průběh rozhovoru zůstávají v zápisku, případně v úkolu.
- Vlastnost společnou celému místu (materiál dveří v chrámu) neopakovat u jednotlivých položek.
- Progres úkolu → soubor v `Úkoly/`. Úkoly jsou questlog: cíl, checkboxy co udělat a co je hotovo, indicie a dohady k cíli. Průzkum lokací a nesouvisející fakty do nich nepatří. Deníkové úkoly postavy (s příponou 🧑🏻) jsou psané v první osobě jednotného čísla z pohledu té postavy a členěné nadpisy `#### <datum>`.
- `Časová osa.md` → odkaz na zápisek pod každý herní den, který session pokrývá.
- `index.md` → zápisek na vršek sekce Epizody, nejstarší položka vypadne (seznam drží zhruba 10 položek). Aktualizovaný úkol do „Nové a aktualizované“, úkoly, které tam byly předtím, zpět do své kategorie.
- Sporné údaje (protichůdné dřívější zápisy, nesedící světové strany) nahlásit, ne tiše sjednotit.
- Drobné fakty, které přibudou při ručních úpravách zápisku, zpětně promítnout do dokumentů.
