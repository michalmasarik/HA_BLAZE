# Dashboard kotelny – záložky a změny z 16. 12. 2026

Popis struktury dashboardu kotelny po sloučení záložek a přestavbě záložky Aktuální. Je to popis uspořádání, ne export dashboardu. Názvy entit jsou ukázkové a u jiné instalace se budou lišit. Podrobnosti o samotném schématu jsou v [schema-dashboard.md](schema-dashboard.md).

## Záložky (6, dříve 13)

Pořadí zleva doprava:

| # | Záložka | Obsah |
|---|---|---|
| 1 | **Schéma** (výchozí) | živé schéma pelety + kotel – akumulace – okruhy, ovládání cíle přímo ve schématu; pod ním Režim kotle, Boost karty a pelety |
| 2 | **Aktuální** (ikona „i“) | čistý výpis stavů a ovládání s piktogramy, bez schématu |
| 3 | **Teploty v domě** | teploty a hlavice po místnostech; níže grafy teplot pokojů (24 h, 7 dní, 30 dní) |
| 4 | **Pelety** | zásobník, parametry hořáku a ladicí grafy |
| 5 | **Grafy** | všechny grafy na jednom místě, včetně Doporučení a rozborů, Statistik a nočního logu Mix 1 |
| 6 | **Nastavení** | automatika radiátorů a TUV, alarmy; níže Plán topení, Nápověda a Dokumentace |

Sloučení se dělalo bez mazání obsahu (84 sekcí před i po): staré záložky se přidaly jako sekce s nadpisem pod cílovou záložku.

| Původní záložka | Nově v |
|---|---|
| Teploty pokojů | Teploty v domě |
| Doporučení, Statistiky, Mix 1 noc | Grafy |
| Plán, Nápověda, Dokumentace | Nastavení |

Před sloučením se celý původní dashboard uložil do skrytého dashboardu (jen pro správce, mimo postranní menu), takže se dá vrátit.

## Záložka Aktuální

Tři sloupce dlaždic s piktogramy:

- **Kotel** a **Akumulace a okruhy**: provoz, teplota kotle, spaliny, výkon, ventilátor, palivo; akumulace nahoře a dole, nabití, bojler TUV, Mix 1 a Mix 2. Pod nimi krátký souhrn radiátorů a TUV.
- **Ovládání**: režim kotle (výběr), cílové teploty Mix 1, Mix 2 a bojleru tlačítky −/+, Boost TUV 50 °C a Boost myčka. Když je zapnutý plán topení, místo cílů se zobrazí „základ“ teplot.
- **Pelety**: režim (Dřevo / Přitápění / Trvale), stav zdroje, start a stop podle čidel akumulace, počet nasypaných pytlů, nouzový start podle venkovní teploty a vypnutí pelet.

Hlášení „Porucha kotle“ a „Hrozí přetopení“ nahoře zůstávají. Cílová teplota kotle se z dashboardu nemění; zobrazuje se jen u kotle.

## Rozbor grafů (před sloučením)

V dashboardu bylo 115 grafů mimo Schéma. Nejvíc jich bylo na záložkách Grafy (37), Teploty pokojů (26) a Statistiky (19). Stejná data se opakovala na více místech: venkovní teplota na 7 záložkách, nabití akumulace na 5, teplota kotle na 4. Čištění duplicit zatím nebylo provedeno.

## Co se ten den změnilo

- Hlavní Schéma nahradila přepracovaná verze na pevné mřížce; původní schéma a zkušební verze se smazaly.
- Přibyly dva pomocné šablonové senzory jen pro zobrazení (oběh kotel → akumulace a čitelné datum posledního alarmu); viz [schema-dashboard.md](schema-dashboard.md).
- Záložky se sloučily z 13 na 6 a upravilo se jejich pořadí; Schéma je první.
- Záložka Aktuální se přestavěla na čistý výpis s piktogramy.
- Posuvníky cílových teplot pod schématem se odstranily; cíle se mění tlačítky −/+.
- Popis záložek se aktualizoval v Nápovědě a v Dokumentaci.
