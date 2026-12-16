# HA_BLAZE – logika řízení kotle a topení v Home Assistantu

Popis toho, jak je v Home Assistantu postavené řízení kotle na pelety a dřevo, akumulační nádrže, topných okruhů (radiátory, podlahovka), teplé vody a ochran. Součástí jsou i chytré hlavice a zásuvky Aqara. Jde o dokumentaci logiky, ne o hotovou konfiguraci ke zkopírování.

## Obsah

- [kotelna-logika.md](kotelna-logika.md) – schémata a hlavní pravidla: křivky, pelety, dočasné Léto, ochrany
- [kotelna.md](kotelna.md) – mapa dokumentace a hlavní pravidla, známé rozpory
- [automatizace.md](automatizace.md) – přehled automatizací kolem topení po skupinách
- [poznatky-pelety-vykon.md](poznatky-pelety-vykon.md) – proč vyšší výkon hořáku nenabíjí akumulaci (samotíž je úzké místo)
- [schema-dashboard.md](schema-dashboard.md) – hlavní zobrazení Schéma na dashboardu kotelny: rozložení, proudění kotel → akumulace bez čerpadla, pomocné senzory
- [dashboard-zalozky.md](dashboard-zalozky.md) – uspořádání záložek dashboardu kotelny (6 záložek) a přestavba záložky Aktuální
- [vzhled-dashboardu.md](vzhled-dashboardu.md) – vzhled dashboardů: barvy podle stavu, doplňky (card-mod, Mushroom, ApexCharts), grafy a Schéma na telefonu
- [schema/README.md](schema/README.md) – sedm schémat: křivky, pelety, dočasné Léto, přetopení, TUV a oběhovka, Mix 1 v noci a mráz, Aqara

## Jak to spolu funguje (zkráceně)

```mermaid
flowchart LR
FC["Předpověď počasí"] --> CRV["Topné křivky"]
ROOM["Čidla a hlavice Aqara v místnostech"] --> CRV
CRV --> MIX["Mix 1 radiátory a Mix 2 podlahovka"]
BUF["Akumulační nádrž - horní a spodní čidlo"] --> PEL["Pelety - start a stop"]
PEL --> KOT["Kotel - integrace econet300"]
MIX --> KOT
TUV["Ohřev TUV"] --> KOT
KOT --> PROT["Ochrany a upozornění"]
PROT --> HLA["Odvod tepla do hlavic"]
```

- Cílové teploty okruhů se počítají z topných křivek podle venkovní teploty (průměr předpovědi) a podle teplot v místnostech.
- Pelety startují podle horního čidla akumulace a stopují podle spodního.
- Při zapalování a v létě chrání samotíž dočasné Léto, při hrozícím přetopení se otevřou hlavice a teplo se odvede do okruhů.
- Chytré hlavice a zásuvky Aqara řídí teploty v místnostech a oběhovku teplé vody.

## Co tu není

IP adresy, hesla, tokeny, webhooky, domény ani jména osob. Názvy entit jsou jen ukázkové a mohou se u jiné instalace lišit.
