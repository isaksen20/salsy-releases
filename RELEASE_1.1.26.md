# Salsy 1.1.26 – MVA-valg og ryddigere lageroversikt

- Utførelsesprisen på arbeidsordre har valget **Prisen for utførelse er inkl. MVA**. Uten avkrysning er prisen eks. MVA, som tidligere. Serveren beregner netto, MVA og totalsum med korrekt øreavrunding. Valget beholdes ved redigering og følger det lagrede e-postgrunnlaget.
- Eksempel: 625 kroner inkl. 25 % MVA gir 500 kroner netto og 125 kroner MVA. Varelinjene beholder sitt eget prisgrunnlag og sin egen MVA-sats.
- Totalen i **Lager → Beholdning** bruker nå antall × **Pris eks. MVA** (salgspris). Kolonnen med lagerverdi per rad og listen over varer med manglende nettopris er fjernet fra oversikten.
- Nettopris på varen og Excel-eksportene beholdes. Varetelling bruker fortsatt netto innkjøpspris eks. MVA, med egen verdiberegning og tydelig markering av manglende prisgrunnlag i eksportfilen. Eksport endrer ikke beholdningen.
- PC, PC-nett, mobilnett, Salsy Android og Warehouse bruker felles serverberegninger. Oppdaterte norske og engelske tekster følger Android-appen.
- Server/PC **1.1.26**, Salsy Android **1.0.12**, Warehouse Android **1.0.0**. PRP, Kasse og Status videreføres. Privat serveradministrasjon bygges separat og publiseres ikke.

Oppdater server/PC og begge Android-appene. Last nettklientene på nytt etter
serveroppdatering. Ingen ny Caddyfile kreves. Se [Arbeidsordre](WORK_ORDERS.md)
og [Lager og varetelling](WAREHOUSE_VALUATION.md).

Kontrollert med syntetiske data i API, faktisk PC-klient, PC-nett og mobilnett,
samt Androids JVM-testmiljø. Fysisk Android-/ARM-enhet og faktisk systemd-omstart
er ikke testet.

English: Optional VAT-inclusive execution prices on work orders, exact server
rounding, preservation of the entered price basis, and frozen completion/email
summaries. Stock-screen totals now use sales prices excluding VAT; per-row
valuation and missing-cost banners are removed. Stock-count workbooks continue
to use purchase costs. Server/desktop 1.1.26, Salsy Android 1.0.12, Warehouse
Android 1.0.0.
