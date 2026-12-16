# Schéma kotelny – dashboard (stav 16. 12. 2026)

Popis hlavního zobrazení „Schéma“ na dashboardu kotelny: jak je rozložené, co je z čeho živé a podle čeho se rozsvěcí trubky. Jde o popis logiky zobrazení, ne o export dashboardu. Názvy entit jsou ukázkové a u jiné instalace se budou lišit.

## Rozložení (pevná mřížka, bez překryvů)

Jedna karta `picture-elements` s podkladovým SVG a vrstvami živých prvků. Tři sloupce zleva doprava:

| Sloupec | Obsah |
|---|---|
| Zdroj tepla | nahoře blok **Pelety** (násypka, počet pytlů, režim pelet, mřížka 3×3: dávkování, ventilátor, zapalovač, odtah, podavač, výkon, aktivace, start, stop), pod ním **Kotel** (teplota, barevný stav provozu, doba stání/hoření, výkon, příkon, spaliny, hlášení o dohoření) |
| Akumulace | nádrž s barevným přechodem podle skutečných teplot a čistými přímými trubkami přívodu a zpátečky |
| Okruhy | tři stejně široké bloky **Mix 1 – radiátory**, **Mix 2 – podlahovka**, **Bojler TUV**; v každém aktuální teplota, odhad výkonu v kW a cílová teplota mezi tlačítky −/+ |

Hlavička: vlevo poslední alarm kotle (datum a čas, pod tím text), uprostřed venkovní teplota, vítr a počasí.

### Prvky okruhů

- Čerpadla okruhů a oběhovky: zelená točící se ikona, když jedou, červená stojící, když stojí.
- Stav směšovacího ventilu u Mixů: „drží“, „přivírá“, „přidává“ (podle stavu ventilu z řídicí jednotky).
- Bojler: pruh nabití v %, odhad tepla v kWh, tlačítko **Boost TUV 50 °C** (přepíná pomocníka, který používá i karta pod schématem) a symbol cirkulace u ikony oběhovky.
- Cílové teploty se mění jen tlačítky −/+ (`input_number` increment/decrement); posuvníky pod schématem byly odstraněny.
- Piktogramy u nadpisů okruhů (radiátor, podlahovka, bojler) jsou jen vizuální.
- Na mobilu (pod 768 px) se schéma skryje a zobrazí se dlaždice se stejnými hodnotami.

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
