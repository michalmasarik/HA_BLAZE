# Vzhled dashboardů v Home Assistantu – změny z 16. 12. 2026

Přehled toho, jak jsou ve vzhledu sjednocené dashboardy domu a kotelny. Platí pravidlo: **barva karty vždy znamená stav nebo funkci**, ne dekoraci. Kde barva nic neříká, je karta neutrální.

## Použité doplňky (marketplace / HACS)
- `Mushroom` – karty (chipy, šablonové karty s barvou podle stavu)
- `ApexCharts card` – grafy s hodnotami v záhlaví
- `card-mod` (v4.2.1) – obrys, přechod a záře karet, barva podle stavu přes šablonu
- `mini-graph-card` (v0.13.0) – malé grafy s plnou plochou
- Econet300 zůstává záměrně na v1.3.9, update na v1.4.1 se neinstaluje.

## Barevná pravidla
| Význam | Barva |
|---|---|
| v pořádku, zapnuto, zamčeno, střežený alarm | zelená |
| pozor, otevřeno, odemčeno, dostupný update | žlutá |
| provoz, topí | oranžová |
| porucha, slabá baterie, alarm, kouř, voda | červená |
| nedostupné / neznámé | šedá, přerušovaný okraj, ztlumeno |
| údaj bez významu barvy (teploty, časy, limity) | neutrální |

## Podle dashboardů
- **Kotelna – Aktuální:** barevné jen Provoz (Topí zelená, Vyhořívání oranžová, Čištění modrá, Zatápění žlutá, jinak šedá), Nabití akumulace a Palivo (od 50 % zelená, 25–50 % žlutá, pod 25 % červená), Výkon, Boost (oranžová když zapnutý) a Pelety – vypnout hned (červená). Ostatní dlaždice neutrální.
- **Kotelna – Teploty v domě:** karty Mushroom přebírají barvu své ikony (stav hlavice podle rozdílu k cíli, baterie podle úrovně); termostaty podle hvac_action (topí červenooranžová, klid šedá).
- **Kotelna – Pelety:** původní tlačítka převedena na dlaždice, akce i potvrzení zůstaly.
- **Spotřebiče:** nedostupné šedé přerušované, zapnutý spínač / automatika zelená, otevřené dvířka žlutá, počet chyb nad 0 červená.
- **Bezpečnost:** zámek zamčený zelená, odemčený žlutá, zaseknutý červená; baterie pod 20 % červená, pod 40 % žlutá; senzory zapnuté žlutá, problém / kouř / voda červená.
- **Počasí:** dlaždice aktuálních hodnot a grafy (teplota ApexCharts, vítr mini-graph), záložka Ukázka s ukázkou všech doplňků.
- **Kamery, Solary, EcoFlow, Zařízení, UniFi, Zásuvky:** stejná pravidla jako Spotřebiče a Bezpečnost – nedostupné šedé přerušované, zapnutý spínač / světlo / automatika zelená, připojení online zelená a offline červená, problém / slabá baterie červená, baterie podle úrovně, otevřeno / pohyb / dostupný update žlutá, topení oranžová, zařízení doma zelená, ostatní neutrální.

## Grafy
- 48 grafů historie (Grafy, Pelety, Teploty v domě, Nastavení) převedeno na ApexCharts: hodnoty v záhlaví, hladké čáry, u dlouhých období průměr po 1–2 h, obnovení po 60 s. Statistické grafy zůstaly beze změny.
- Po otevření záložky se grafy načítají několik sekund.

## Schéma kotelny
- Schéma je první záložka. Na telefonu se dříve zobrazoval jen seznam dlaždic, nyní je vidět i obrázek Schématu (karta široká 900 px, posouvá se do stran), pod ním zůstávají dlaždice.
- Stavový nápis „přidává“ u Mix 1 a Mix 2 zmenšen, aby nepřekrýval název okruhu. Text větru v záhlaví posunut, aby se nedotýkal textu počasí.
- Teplota okruhů se barví podle rozdílu od cíle, cílová teplota je šedá (viz [schema-dashboard.md](schema-dashboard.md)).
- Cílová teplota kotle se z dashboardu nemění.

## Návrat zpět
- Styl lze odebrat smazáním klíče `card_mod` u karty, ostatní konfigurace se nezměnila.
- Zálohy před úpravami: skryté dashboardy `kotelna-zaloha-pred-stylem` a `pocasi-zaloha-pred-stylem` (jen pro admina).

Související: [dashboard-zalozky.md](dashboard-zalozky.md), [schema-dashboard.md](schema-dashboard.md).
