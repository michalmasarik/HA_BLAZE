# Pelety: proč zvyšování výkonu hořáku nenabíjí akumulaci

Poznatek z provozu, 10. 12. 2026 (venku kolem 0 °C). Nejde o pravidlo automatizace, jen o vysvětlení, proč se výkon hořáku při přitápění peletami nezvyšuje.

## Situace

Hořák na pelety běžel zhruba hodinu a akumulace se přesto skoro nenabíjela.

| Veličina | Hodnota |
|---|---|
| Hořák | běží 1 h 2 min, 16 kW, ventilátor 45 % |
| Voda v kotli | 80,8 °C (spaliny 129 °C) |
| Akumulace, horní čidlo | 41,5 °C |
| Akumulace, dolní čidlo | 34,9 °C |
| Nabití akumulace | 9 % |
| Odběr Mix 1 + Mix 2 (odhad) | asi 9,8 kW |
| Dům | pod cílovou teplotou |

## Závěr

Výkon hořáku není úzké místo.

- Kotel je horký, ale teplo se do akumulace dostává jen samotíží (mezi kotlem a akumulací není čerpadlo), která přenos omezuje.
- Vyšší výkon by zvedl hlavně teplotu v kotli. Ta se už blížila prahu přetopení v HA (86 °C), takže by se dřív spustila ochrana proti přetopení, akumulace by se ale nenabila rychleji.
- Okruhy Mix 1 a Mix 2 odebíraly téměř celý výkon hořáku. Dům byl pod cílem, takže se akumulace jen držela, ne nabíjela. U přitápění peletami je to očekávané chování.

## Co pomůže víc než výkon

- Na dobu nabíjení přiškrtit nebo vypnout podlahovku (Mix 2), do akumulace půjde asi o 2–3 kW víc.
- Nahradit samotíž čerpadlem mezi kotlem a akumulací. Je to hlavní hydraulická oprava.

## Poznámka

Jde o jeden okamžitý snímek, ne o sledovaný trend. Před změnou nastavení je dobré chvíli sledovat teplotu kotle a akumulace.

Související: [kotelna-logika.md](kotelna-logika.md) (pelety, dočasné Léto, ochrany).
