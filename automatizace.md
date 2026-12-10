# Automatizace kolem topení

Výběr automatizací, které řídí kotel, akumulaci, okruhy, teplou vodu a chytré hlavice a zásuvky Aqara. Jiné automatizace (kamery, monitoring, osobní věci) jsou záměrně vynechané. Stav: **zap** = zapnutá, **vyp** = vypnutá.

## Jak jsou skupiny propojené

```mermaid
flowchart LR
FC["Předpověď a venkovní teplota"] --> CRV["Křivky Mix 1 a Mix 2"]
ROOM["Teploty místností a hlavice Aqara"] --> CRV
CRV --> OK["Cílové teploty okruhů"]
AKU["Akumulace"] --> PEL["Pelety - prahy hořáku"]
PEL --> KOT["Kotel"]
OK --> KOT
TUVG["TUV a oběhovka"] --> KOT
KOT --> OCH["Ochrany: dočasné Léto, přetopení, mráz"]
OCH --> HL["Hlavice Aqara - odvod tepla"]
```

## Akumulace

| Automatizace | Stav | Spouští | Dělá |
|---|---|---|---|
| Upozornění, kdy zatopit | zap | změna nabití akumulace (kWh) | upozornění do telefonu |
| Pauza čerpadel Mix 1 a Mix 2 při nízké akumulaci | zap | horní čidlo akumulace, každých 5 min, teplota kotle | přepne režim čerpadel a nastaví příznaky pauzy |

## Kotel

| Automatizace | Stav | Spouští | Dělá |
|---|---|---|---|
| Porucha / alarm | zap | porucha nebo poslední alarm kotle | upozornění |
| Vysoká teplota spalin | zap | teplota spalin | upozornění |
| Horký podavač | zap | teplota podavače | upozornění |
| Málo pelet | zap | hladina paliva | upozornění |
| Ovladač nedostupný | zap | ztráta spojení s ovladačem | upozornění |
| Dohořel | zap | kotel přestal hořet | nastaví příznak dohoření, upozornění |
| Zrušit příznak dohoření | zap | kotel znovu hoří | vypne příznak |
| Doporučení přiložit | zap | nabití akumulace | upozornění |
| Pauza = dohořel | zap | režim kotle | upozornění |
| Počítadlo zapálení | zap | režim kotle | zvýší počítadlo |
| Blíží se přetopení | zap | teplota kotle a horní čidlo akumulace | upozornění |
| Ochrana akumulace – dočasné Léto | zap | režim kotle, horní čidlo akumulace | přepne na dočasné Léto a upraví cíl TUV |
| Přetopení v dočasném Létě → zpět na Zimu | zap | teplota kotle | přepne zpět na Zimu |
| Přetopení – stupeň 1 od 89,5 °C | zap | teplota kotle | uloží scénu hlavic, otevře hlavice Aqara, zapne odvod tepla |
| Hrozí přetopení: otevřít všechny hlavice | zap | příznak hrozícího přetopení | uloží scénu, otevře hlavice |
| Návrat nastavení po odeznění přetopení | vyp | konec hrozby přetopení | vrátí cíle TUV, Mix 1 a Mix 2, upozornění |
| Přetopení: odvod tepla do okruhů (nová verze) | vyp | teplota kotle, příznak přetopení | zapíná a vypíná odvod tepla |
| Log nabíjení kotel ↔ akumulace | zap | každých 10 min | zápis do logu |
| Zásuvka kotle: vždy zapnuto | zap | start HA, každých 10 min | zapne zásuvku kotle |

## Pelety

| Automatizace | Stav | Spouští | Dělá |
|---|---|---|---|
| Prahy hořáku podle volby | zap | volba režimu, zbývající pytle, porucha kotle | zapíná a vypíná hořák a nastavuje prahy |
| Kontrola prahů hořáku (hlídač) | zap | šablona | spustí automatizaci prahů, případně upozorní |
| Snímek spotřeby při doplnění | zap | doplnění pytlů do zásobníku | uloží spotřebu |
| Upozornění na docházející zásobu | zap | zbývající pytle | upozornění |
| Oznámení o spuštění hořáku | zap | podavač | upozornění |
| Čištění hořáku dokončeno | zap | režim kotle | upozornění |
| Zápis podmínek při startu a stopu hořáku | zap | režim kotle | zápis do logu |
| Po zatopení dřevem zpět na Přitápění | zap | kotel hoří | přepne volbu pelet |
| Pelety vypnuté: zastavit běžící pelety | vyp | volba pelet, podavač | vypne hořák |

## Okruhy a křivky

| Automatizace | Stav | Spouští | Dělá |
|---|---|---|---|
| Radiátory: cíl max 70 °C | zap | změna cíle | drží cíl a kotel ve shodě, strop 70 °C |
| Radiátory: topná křivka + boost Mix 1 | zap | 5:00, 22:00, každých 15 min | počítá cíl z předpovědi a boostu |
| Podlahovka: cíl max 40 °C | zap | změna cíle | drží cíl a kotel ve shodě, strop 40 °C |
| Podlahovka: křivka, korekce podle kuchyně a obýváku | zap | každých 15 min, půlnoc, 17:45 | cíl vody podlahovky, termostat Aqara |
| Mix 1: noční řízení čerpadla (pulzování) | zap | každých 10 min, start HA | přepíná režim čerpadla |
| Mix 1: počítadla přepnutí čerpadla | zap | změna režimu Mix 1 | počítadla |
| Mix 1: nulování počítadel 12:00 | zap | 12:00 | vynuluje počítadla |
| Mix 1: denní protočení proti zamrznutí | zap | každou minutu v časovém okně | krátce zapne čerpadlo |
| Mix 1: noční limit na kotli i když nehoří | zap | každých 5 min | nastaví maximální teplotu Mix 1 |
| Mráz: protočení podlahovky Mix 2 a oběhovky | zap | každou minutu v časovém okně | krátce zapne čerpadlo a zásuvku Aqara |
| Mráz: upozornění na nízkou teplotu vody v okruhu | zap | šablona | upozornění |

## Teplá voda (TUV) a oběhovka

| Automatizace | Stav | Spouští | Dělá |
|---|---|---|---|
| Bojler TUV: cíl max 70 °C | zap | změna cíle TUV | drží cíl a kotel ve shodě, strop 70 °C |
| TUV: cíl podle denní doby, boost na přání | zap | každých 10 min, 15:00 | nastaví cíl TUV |
| TUV: obnova cíle při nabité akumulaci | zap | horní čidlo akumulace | vrátí cíl po vytápění |
| TUV: vypnout boost na 50 °C po dopraní | zap | stav pračky | vypne boost |
| TUV centrální zápis (nová verze) | vyp | centrální cíl TUV | zapisuje cíl |
| Oběhovka TUV: spustit při praní | zap | stav a výkon pračky | zapne zásuvku Aqara |
| Oběhovka TUV: pojistka proti dlouhému běhu | zap | zásuvka Aqara zapnutá | vypne zásuvku |
| Oběhovka TUV: drž zapnutou, dokud pračka pere | zap | zásuvka, stav pračky | zapne zásuvku |
| Oběhovka TUV: společná logika (nová verze) | vyp | požadavek oběhovky | zapíná a vypíná zásuvku |
| Myčka: TUV boost a oběhovka při mytí | zap | šablona | zapne boost a oběhovku |

## Místnosti a hlavice Aqara

| Automatizace | Stav | Spouští | Dělá |
|---|---|---|---|
| Kuchyň a obývák: cíl 22 °C od 14 h, jinak 21,5 °C | zap | 14:00, 21:30 | nastaví cíl podlahovky |
| Ložnice: spánek 19 °C od 20 h, ráno zpět na 20 °C | zap | 20:00, 22:00, 07:00 | nastaví termostat |
| Dětský pokoj: cílová teplota den / večer / noc | zap | 05:00, 14:00, 19:00 | nastaví termostat |
| Hlavice: noční útlum – start | zap | čas začátku útlumu | uloží stav a sníží teplotu |
| Hlavice: noční útlum – konec | zap | čas konce útlumu | vrátí uložený stav |
| Pracovna: hlavice vypnutá, zapnout (nová verze) | vyp | stav hlavice, čidlo, každých 10 min | zapne hlavici |
| Dům: dlouho pod cílovou teplotou | zap | příznak, že je dům pod cílem | upozornění |

## Topení – předpověď a report

| Automatizace | Stav | Spouští | Dělá |
|---|---|---|---|
| Doporučení podle předpovědi | zap | 5:00, start HA | zapíše venkovní teplotu a doporučení |
| Ochlazení podle předpovědi – předtopit | zap | každých 30 min | přidá boost Mix 1 |
| Ochlazení – vrátit boost po 10 h | zap | příznak ochlazení | vrátí boost |
| Týdenní report (neděle 19:00) | zap | 19:00 | upozornění s přehledem |
| Plán: zapsat cílové teploty | vyp | plán cílů | zapisuje cíle |
| Plán: návrat domů | vyp | čas návratu | přepne režim, upozornění |
| Plán: změna režimu push | vyp | efektivní režim topení | upozornění |

## Zařízení Aqara

| Automatizace | Stav | Spouští | Dělá |
|---|---|---|---|
| Baterie: nízká pod 20 % | zap | stav baterie čidel | upozornění |
| Nedostupné déle než 3 h | zap | dostupnost čidel | upozornění |
