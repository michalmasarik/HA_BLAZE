# Schéma kotelny – dashboard (stav 16. 12. 2026)

Popis hlavního zobrazení „Schéma“ na dashboardu kotelny: jak je rozložené, co je z čeho živé a podle čeho se rozsvěcí trubky. Jde o popis logiky zobrazení, ne o export dashboardu. Názvy entit jsou ukázkové a u jiné instalace se budou lišit.

## Rozložení (pevná mřížka, bez překryvů)

Jedna karta `picture-elements` s podkladovým SVG a vrstvami živých prvků. Tři sloupce zleva doprava:

| Sloupec | Obsah |
|---|---|
| Zdroj tepla | nahoře blok **Pelety** (násypka, počet pytlů, režim pelet, mřížka 3×3: dávkování, ventilátor, zapalovač, odtah, podavač, výkon, aktivace, start, stop), pod ním **Kotel** (teplota, barevný stav provozu, doba stání/hoření, výkon, příkon, spaliny, hlášení o dohoření) |
| Akumulace | nádrž s barevným přechodem podle skutečných teplot a čistými přímými trubkami přívodu a zpátečky |
| Okruhy | tři stejně široké bloky **Mix 1 – radiátory**, **Mix 2 – podlahovka**, **Bojler TUV**; v každém aktuální teplota (velká, vycentrovaná) a pod ní cílová teplota (šedá) mezi tlačítky −/+ |

Hlavička: vlevo poslední alarm kotle (datum a čas, pod tím text), uprostřed venkovní teplota, vítr a počasí.

### Prvky okruhů

- Čerpadla okruhů a oběhovky: zelená točící se ikona, když jedou, červená stojící, když stojí.
- Stav směšovacího ventilu u Mixů: „drží“, „přivírá“, „přidává“ (podle stavu ventilu z řídicí jednotky).
- Bojler: nadpis „BOJLER nahoře“, nabití v % (bez pruhu a bez údaje v kWh), tlačítko **Boost TUV 50 °C** (přepíná pomocníka, který používá i karta pod schématem) a ikona oběhovky se symbolem cirkulace vlevo na řádku s procenty. Bojler se ohřívá z akumulace, čerpadlo TUV na trubce ukazuje, kdy ohřev běží.
- Cílové teploty se mění jen tlačítky −/+ (`input_number` increment/decrement); posuvníky pod schématem byly odstraněny.
- Piktogramy u nadpisů okruhů (radiátor, podlahovka, bojler) jsou jen vizuální.
- Na mobilu (pod 768 px) se schéma skryje a zobrazí se dlaždice se stejnými hodnotami.

## Barva teploty podle rozdílu od cíle

Velká teplota okruhu se barví podle rozdílu k cílové teplotě. Dělá to `card_mod` na kartě `picture-elements` šablonou, která přebije barvu prvku (`hui-state-label-element[style*="top: …%"]`, každý okruh má vlastní svislou polohu). Cílová teplota je záměrně šedá a menší důraz má jen na tlačítkách −/+.

| Stav | Mix 1, Mix 2 | Bojler TUV |
|---|---|---|
| v toleranci (±1 °C) | zelená | zelená |
| nad cílem o víc než 1 °C | modrá | zelená (teplejší voda nevadí) |
| pod cílem o 1 až 5 °C | oranžová | oranžová |
| pod cílem o víc než 5 °C | červená | červená |

Při nedostupném čidle se pravidlo nepoužije a zůstane bílá. Tolerance (1 °C) a hranice červené (5 °C) jsou v šabloně a dají se změnit.

## Bojler: čidlo nahoře a odhad tepla

Čidlo bojleru (300 l) je v horní třetině nádrže, dole je solární spirála. Údaj tedy ukazuje využitelnou teplou vodu nahoře, ne průměr celé nádrže. Proto má karta nadpis „BOJLER nahoře“.

Odhad tepla v kWh (senzor zůstal, na schématu se nezobrazuje) by při předpokladu, že je celá nádrž stejně teplá jako vrch, vycházel nadsazený (asi dvojnásobný). Počítá se proto jen s polovinou objemu (pevná konstanta 0,5, je to odhad). Nastavitelný posuvník se ukázal jako zbytečný, protože se nastaví jednou, a byl zrušen.

```yaml
# sensor: Teplo v bojleru TUV (odhad), kWh
{% set t = states('sensor.huw_tank_water_heater_temperature')|float(0) %}
{% set a = states('input_number.bojler_tuv_teplota_studene_vody')|float(10) %}
{{ ([t-a,0]|max * states('input_number.bojler_tuv_objem')|float(300) * 0.5 * 4.186 / 3600)|round(1) }}
```

Údaj zůstává odhadem. Procento nabití se počítá jen z teploty nahoře vůči teplotě studené a plně nabité vody. Spodní čidlo solárního regulátoru v HA není, proto se nepoužívá.

## Úpravy vzhledu schématu (16. 12. 2026)

- Odhad výkonu v kW u okruhů byl odstraněn (ve schématu nic nového neříkal).
- Teploty okruhů jsou vycentrované nad řádkem cíle a tlačítek.
- Nadpisy okruhů zmenšeny z 16 na 14, aby se nepřekrývaly se stavovým štítkem „přidává“.
- Oranžový pruh nabití bojleru a údaj kWh byly odstraněny, oběhovka TUV se symbolem cirkulace přesunuta z pravého horního rohu karty na řádek s procenty (roh byl přeplněný).
- Animace teček: zpomalen jen samotížný oběh kotel → akumulace (z 0,5 s na 2 s), protože tam není čerpadlo. Okruhy a čerpadlo TUV zůstaly na původní rychlosti 0,5 s. Rychlost nenese informaci o průtoku, jen rozlišuje samotíž a čerpadlem hnané větve. Barvy teček beze změny.
- Akumulace: uprostřed nádrže zůstalo jen velké číslo nabití v % (bez slova „nabito“ a bez údaje v kWh).
- Plamínek u kotle (svítí při hoření) posunut níž, vedle velké teploty kotle.

## Proudění kotel → akumulace (bez čerpadla)

Mezi kotlem a akumulační nádrží není čerpadlo, oběh je samotížný. Proto zobrazení **nezávisí na stavu kotle** (Topí / Pauza / Dohořelo) ani na čerpadle. Trubky mají dva stavy:

- bez proudění: přívod a zpátečka ztlumené,
- s prouděním: plná červená a modrá a animované tečky.

Podmínku vyhodnocuje pomocný šablonový senzor jen pro zobrazení:

```yaml
# binary_sensor: Kotel – oběh do akumulace
{{ states('sensor.boiler_heating_temperature')|float(0) > 35
   and states('sensor.boiler_heating_temperature')|float(0)
       > states('sensor.buffer_lower_buffer_temperature')|float(0) + 5 }}
```

Je to odhad z teplot, ne měřený průtok. Prahy (35 °C a 5 K) se dají podle reality doladit. Starší senzor (kotel nad 40 °C a o 3 K teplejší než horní čidlo akumulace) zůstal beze změny a zobrazení ho už nepoužívá, protože blokoval tok vždy, když byl kotel chladnější než vrch nádrže.

## Formátované datum posledního alarmu

Senzor posledního alarmu vrací datum jako text `2026-12-12 16:27:58`. Pro čitelné zobrazení slouží druhý šablonový senzor:

```yaml
# sensor: Poslední alarm kotle – datum
{% set d = state_attr('sensor.boiler_last_alarm','from_date') %}
{% if d is string and d|length >= 16 %}
  {{ strptime(d[:16], '%Y-%m-%d %H:%M').strftime('%-d. %-m. %Y, %H:%M') }}
{% else %}neznámý{% endif %}
```

Hlavička pak ukazuje „Poslední alarm: 12. 12. 2026, 16:27“. Je to záznam z historie, ne aktuální stav.

## Neměřeno a neověřeno živě

- Příspěvek solárních kolektorů se neměří, proto se ve schématu nezobrazuje.
- Animace plamene kotle (zapnutí při hoření) a točení čerpadla TUV a oběhovky nebyly při psaní vidět živě, protože zařízení stála.
