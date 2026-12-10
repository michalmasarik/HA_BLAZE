# Schémata řízení kotle a topení

Diagramy se na GitHubu vykreslí automaticky. Vycházejí z [kotelna-logika.md](../kotelna-logika.md) a [automatizace.md](../automatizace.md).

## 1. Cílové teploty okruhů (křivky)

```mermaid
flowchart TD
OUT["Venkovní teplota - průměr předpovědi"] --> B1["Mix 1 základ 39 C při 10 C venku"]
OUT --> B2["Mix 2 základ 35 C při 10 C venku"]
B1 --> S1["Strmost 0,5 C na 1 C chladněji"]
B2 --> S2["Strmost 0,25 C na 1 C chladněji"]
S1 --> C1["Korekce: boost +2 až +6 když pokoje zaostávají, minus 8 když jsou spokojené, noční pulzy"]
S2 --> C2["Korekce: plus minus 5 C podle kuchyně a obýváku, v noci minus 10 C"]
C1 --> L1["Strop Mix 1 max 70 C, rozsah 36 až 46 C"]
C2 --> L2["Strop Mix 2 max 40 C, v noci minimum 28 C"]
L1 --> T1["Cíl Mix 1 do kotle"]
L2 --> T2["Cíl Mix 2 do kotle"]
```

## 2. Pelety – prahy startu a stopu

```mermaid
flowchart TD
TRG["Spouští: změna režimu, pytlů, podavače, venkovní teploty a každých 30 minut"] --> MODE{"Režim pelet"}
MODE -->|Přitápění| P1["Start 43 C, stop 44 C"]
MODE -->|Pelety vypnuté - ruční topení| P2["Start 30 C, stop 40 C"]
MODE -->|Dřevo hoří a venku pod 5 C| P3["Start 35 C, stop 40 C"]
MODE -->|Dřevo hoří a venku 5 C a více| P4["Start 30 C, stop 40 C"]
P1 --> SENS["Start podle horního čidla akumulace, stop podle spodního"]
P2 --> SENS
P3 --> SENS
P4 --> SENS
SENS --> BURN["Hořák zapnout nebo vypnout"]
```

Další režimy: Dřevo (pelety vypnuté), Pelety trvale.

## 3. Dočasné Léto (ochrana samotíže)

```mermaid
stateDiagram-v2
state "Zima - okruhy běží" as ZIMA
state "Dočasné Léto - čerpadla okruhů stojí" as LETO
[*] --> ZIMA
ZIMA --> LETO: Zapalování a kotel pod 80 C
ZIMA --> LETO: Provoz - kotel pod 60 C a horní čidlo pod 45 C a uplynulo 20 min
LETO --> ZIMA: Kotel 60 C a více a horní 45 C a více po 3 min, nejdřív po 10 min
LETO --> ZIMA: Kotel 80 C a více
```

## 4. Přetopení

```mermaid
flowchart TD
T["Teplota kotle roste"] --> A{"Kotel 80 C a více v dočasném Létě"}
A -->|ano| Z["Přepnout na Zimu a uvolnit TUV"]
T --> B{"Stupeň 1 od 89,5 C nebo hrozí přetopení"}
B -->|ano| S["Uložit scénu hlavic"]
S --> O["Otevřít všechny hlavice Aqara"]
O --> D["Zapnout odvod tepla do okruhů"]
D --> N["Upozornění do telefonu"]
D --> R["Po odeznění vrátit cíle TUV, Mix 1 a Mix 2 - tato automatizace je zatím vypnutá"]
```

## 5. Teplá voda a oběhovka

```mermaid
flowchart TD
TIME["Cíl TUV podle denní doby - každých 10 min a v 15:00"] --> TUV["Cíl TUV max 70 C"]
BOOST["Boost na 50 C na přání"] --> TUV
AKU["Akumulace nabitá po vytápění"] --> REST["Obnovit cíl TUV"]
REST --> TUV
WASH["Pračka nebo myčka běží"] --> OB["Zapnout oběhovku - zásuvka Aqara"]
OB --> KEEP["Držet zapnutou, dokud pračka pere"]
KEEP --> SAFE["Pojistka proti dlouhému běhu - vypnout zásuvku"]
WASH --> BOOST
DONE["Pračka dopraná"] --> OFFB["Vypnout boost na 50 C"]
```

## 6. Mix 1, noc a mráz

```mermaid
flowchart TD
NIGHT["Noc"] --> PULSE["Pulzování čerpadla Mix 1 - kontrola každých 10 min, pulzy ve 23, 1 a 3 h, max 43 C"]
NIGHT --> LIM["Noční limit na kotli i když nehoří - každých 5 min"]
DAY["Každý den"] --> SPIN["Denní protočení čerpadla Mix 1 proti zamrznutí"]
FROST["Mráz"] --> SPIN2["Protočení podlahovky Mix 2 a oběhovky"]
FROST --> WARN["Upozornění na nízkou teplotu vody v okruhu"]
LOW["Nízká akumulace"] --> PAUSE["Pauza čerpadel Mix 1 a Mix 2"]
SW["Každé přepnutí čerpadla Mix 1"] --> CNT["Počítadlo, nulování ve 12:00"]
```

## 7. Hlavice a zařízení Aqara

```mermaid
flowchart LR
SCH["Časy: ložnice 19 C od 20 h a zpět na 20 C v 7 h, dětský pokoj den, večer, noc, kuchyň a obývák"] --> TH["Termostaty Aqara"]
NU["Noční útlum hlavic - start a konec"] --> TH
OVER["Hrozí přetopení"] --> OPEN["Otevřít všechny hlavice"]
OPEN --> TH
BAT["Baterie pod 20 % nebo zařízení nedostupné déle než 3 h"] --> NOTIF["Upozornění do telefonu"]
```
