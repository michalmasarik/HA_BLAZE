# Kotelna a topení v Home Assistantu

Podrobná živá dokumentace je přímo v Home Assistantu (zdroj pravdy). Tady je jen mapa a nejdůležitější pravidla.

## Kde je dokumentace v HA

| Dashboard / stránka | Obsah |
|---|---|
| `kotelna-prehled` → Dokumentace | krátká pravidla pelet a dočasného Léta |
| `kotelna-dokumentace` → Dokumentace | úplná dokumentace: hardware a mapování, helpery, automatizace, pravidla, dashboardy, změnový deník, známé rozpory |
| `kotelna-dokumentace` → Archiv změn | podrobná historie změn |

Dashboard `kotelna-prehled` má 13 záložek: Aktuální údaje, Schéma, Pelety, Místnosti, Teploty pokojů, Grafy, Statistiky, Mix 1 noc, Plán, Nastavení a detaily, Nápověda, Doporučení, Dokumentace.

## Hlavní pravidla (zkráceně)

- **Režimy pelet:** Dřevo (pelety vypnuté), Přitápění, Pelety trvale, Pelety vypnuté (ruční topení).
- Start pelet podle horního čidla akumulace, stop podle spodního.
- Přitápění: start 43 °C, stop 44 °C. Ruční režim 30 / 40 °C. Při hoření dřeva 35 / 40 °C (venku pod 5 °C), jinak 30 / 40 °C.
- **Dočasné Léto** chrání samotíž při zapalování: čerpadla okruhů ji nesmí strhnout. Přetopení v Létě (kotel ≥ 80 °C) přepne hned na Zimu a uvolní TUV.
- Automatizace prahů pelet běží při změně režimu, pytlů, podavače, venkovní teploty a každých 30 minut.

## Známé rozpory k rozhodnutí (kontrola 24. 11. 2026)

1. **Plán topení** je neaktivní a nezapínat ho: přepisoval by cíle Mix 1, Mix 2 a TUV a hádal by se s křivkami.
2. Nepoužité helpery jsou v dokumentaci označené, jejich změna řízení neovlivní.
3. Venkovní teplota pro křivky je průměr předpovědi, ne čidlo u domu.
4. Dva dashboardy Kotelna: platný je `kotelna-prehled`, `kotelna-dashboard` je pravděpodobně starý a je kandidát na úklid.
5. Cíl TUV se obousměrně synchronizuje, hodnota při změně krátce přeskakuje.
6. Křivky Mix 1 a Mix 2 jsou první odhad a mají se ladit.

## Související

- Integrace econet300 je držena na verzi 1.3.9.
- Schéma a křivky: [kotelna-logika.md](kotelna-logika.md), automatizace: [automatizace.md](automatizace.md).
