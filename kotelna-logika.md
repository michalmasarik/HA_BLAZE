# Logika kotle a topení

Zjednodušený popis, jak řízení funguje. Podrobnosti o pravidlech jsou v [kotelna.md](kotelna.md) a v [automatizace.md](automatizace.md).

## Hlavní schéma

```mermaid
flowchart TD
OUT["Venkovní teplota - průměr předpovědi"] --> K1["Křivka Mix 1 radiátory"]
OUT --> K2["Křivka Mix 2 podlahovka"]
ROOMS["Teploty místností - dětský pokoj, koupelna, ložnice, kuchyň, obývák"] --> K1
ROOMS --> K2
K1 --> M1["Mix 1 cílová teplota max 70 C"]
K2 --> M2["Mix 2 cílová teplota max 40 C"]
TUVS["Čidlo TUV"] --> TUV["Ohřev TUV max 70 C"]
AKU["Akumulace - horní a spodní čidlo"] --> PEL["Pelety - start a stop"]
BOILER["Kotel econet300"] --> SAFE["Ochrany: přetopení, porucha, alarm"]
M1 --> BOILER
M2 --> BOILER
TUV --> BOILER
PEL --> BOILER
SAFE --> NOTIF["Upozornění do telefonu"]
```

## Pelety (režimy)

| Režim | Start | Stop |
|---|---|---|
| Přitápění | 43 °C | 44 °C |
| Pelety vypnuté (ruční topení) | 30 °C | 40 °C |
| Dřevo hoří (venku pod 5 °C) | 35 °C | 40 °C |
| Dřevo hoří (jinak) | 30 °C | 40 °C |

Další režimy: Dřevo (pelety vypnuté), Pelety trvale.

- Start podle horního čidla akumulace, stop podle spodního.
- Automatizace prahů běží při změně režimu, pytlů, podavače, venkovní teploty a každých 30 minut.

## Dočasné Léto (ochrana samotíže)

```mermaid
flowchart LR
Z["Zapalování, kotel pod 80 C"] -->|vstup| L["Dočasné Léto - čerpadla okruhů stojí"]
P["Provoz: kotel pod 60 C a horní pod 45 C a uplynulo 20 min"] -->|vstup| L
L -->|kotel 60 C+ a horní 45 C+ po 3 min, nejdřív 10 min| Z2["Zima - okruhy běží"]
L -->|kotel 80 C+| Z2
```

## Křivky (první odhad, ladí se)

| Okruh | Základ | Strmost | Rozsah / strop | Korekce |
|---|---|---|---|---|
| Mix 1 radiátory | 39 °C při 10 °C venku | 0,5 °C na 1 °C chladněji | 36–46 °C, max 70 °C | boost +2 (max +6), když dětský pokoj nebo koupelna zaostává; −8 (min 38), když jsou ložnice a dětský pokoj spokojené; noc pulzy ve 23, 1 a 3 h, max 43 °C |
| Mix 2 podlahovka | 35 °C při 10 °C venku | 0,25 °C na 1 °C chladněji | max 40 °C | ±5 °C podle kuchyně a obýváku (cíl 22 °C); noc −10 °C, minimum 28 °C |
| TUV | | | max 70 °C (centrální čidlo) | |

## Ochrany

- Přetopení: kotel ≥ 80 °C v Létě přepne hned na Zimu a uvolní TUV.
- Při hrozícím přetopení se otevřou všechny hlavice a teplo se odvede do okruhů.
- Porucha a alarm kotle posílají upozornění do telefonu.
- Plán topení je vypnutý a nesmí se zapínat (přepisoval by cíle okruhů).
