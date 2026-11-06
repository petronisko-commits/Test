# 💰 Peněžní stroj

Idle/clicker hra v jednom souboru — žádné závislosti, žádný build. Otevři `index.html` v prohlížeči a začni vydělávat.

## Co to umí

- **Klikání** na bankovku → okamžitý výdělek
- **9 pasivních investic** od prasátka po AI startup (každá další odemkne, když na ni "skoro máš")
- **7 vylepšení kliku** od rukavic po Midasův dotyk
- **12 achievementů** za milníky
- **Pasivní příjem i offline** (až 8 hodin se sčítá, když máš zavřený prohlížeč)
- **Auto-save** do `localStorage` každých 5 sekund
- **Export stavu** do schránky
- Plně responzivní, funguje na mobilu

## Spuštění

```
open index.html
```

Nebo dvojklik. To je celé.

## Princip "vydělávání"

1. Klikneš → získáš peníze
2. Za peníze koupíš investici, která ti **automaticky** generuje další peníze každou sekundu
3. Cena každé další stejné investice roste o 15 %
4. Postupně odemykáš dražší a výnosnější možnosti
5. Po čase už ani nemusíš klikat — peníze ti přitékají samy

## Karty Miven × Match Hype (`karty/`)

Samostatná sada statických stránek podle designu „Match Hype × Miven – karty v praxi“ – s hrou nesouvisí. Otevři `karty/index.html` (rozcestník). Opět bez buildu a závislostí; obrázky a fonty jsou v `karty/assets/`.

- **K1 detail zápasu** a **Sazkabet web**: stav hráče se přepíná parametrem `?stav=pauza` (u K1 i klikem na štítek „Stav hráče“) – při pauze karta skryje odkazy na trhy.
- **K11 turnajový hub**: přepínání dnů mění program zápasů.
- Stránky Sazkabet používají logo Sazkabetu a font PP Pangram Sans (`karty/assets/`) – před zveřejněním ověř licenci.
