# Lagerverdi, nettopris og Excel-eksport

Oppdatert for Salsy server/PC 1.1.26 og Warehouse 1.0.0.

## Nettopris på varer

På **Lager → Varer → Ny vare / Rediger** fylles **Netto innkjøpspris eks. MVA**
inn separat fra salgsprisen. Det er innkjøpskostnaden per enhet, uten MVA. Velg
ikke «Pris inkl. MVA» for innkjøpsprisen; dette valget gjelder bare salgsprisen.
Tom innkjøpspris betyr ukjent, mens 0 betyr en kjent kostnad på null kroner.
Leder med lager- eller fakturaadministrasjon kan sette prisgrunnlaget. Eldre
klienter som utelater feltet ved redigering, sletter ikke lagret innkjøpspris.
Vanlig lagertilgang gir ikke rett til å sette innkjøpspris ved vareopprettelse.

## Total lagerverdi i Beholdning

Under **Lager → Beholdning** vises totalen over tabellen til høyre. Den er
beregnet på serveren som antall på hver hylle × **Pris eks. MVA** (salgspris),
avrundet til to desimaler per hylle og summert. Også registrert beholdning på
inaktive varer og historiske inaktive hyller er med. Valgt avdeling avgrenser
oversikten. Kolonnen med lagerverdi per rad og listen over manglende nettopriser
er fjernet fra Beholdning. Manglende innkjøpspris påvirker ikke denne totalen.

Nettoprisen beholdes på varen og brukes i varetellingseksporten. Dette er et
annet prisgrunnlag enn totalen som vises i Beholdning.

## Eksporter lager til Excel

Knappen gir en XLSX med plassering, hylle, varenummer, navn, enhet, antall,
netto innkjøpspris, lagerverdi, salgspris eks. MVA og MVA-sats. Filen viser
totalsum og merker manglende prisgrunnlag. **Varesammendrag** summerer antall
og verdi per vare på tvers av hyller. **Veiledning** beskriver prisgrunnlaget.

## Eksporter for varetelling til Excel

Varetellingsfilen bruker bare netto innkjøpspriser eks. MVA som prisgrunnlag.
Fyll inn de grønne feltene **Telt antall**, og eventuelle merknader. **Differanse**
og **Telt verdi eks. MVA** beregnes i Excel. Bokført lagerverdi og en total står
i filen. Telt totalsum merkes «Ikke ferdigtelt» til alle linjer er talt, og
merkes ved manglende nettopriser. Filen inneholder ikke makroer eller eksterne
koblinger. Varenavn og andre brukerfelter lagres som tekst, aldri som formler.

Eksportene endrer ikke lagerbeholdningen. Kontroller telleavvik og registrer
riktige justeringer i Salsy etterpå. PC lagrer til valgt fil, nettklientene
laster ned filen og Android bruker systemets meny for lagring/deling. Bruk
samme API på alle enheter; ingen klient beregner en egen total.

## Android og varemottak

Etter at varen er skannet, velges plassering, hylle og antall. Fra Warehouse
0.11.14 ligger produkt-/plasseringsnavnet i dialogtittelen, slik at Android
viser valglisten. Meldingsfeltet brukes ikke sammen med valglister, fordi
Android ellers kan skjule listen. Inaktive valg er utelatt. Returinnsending
videresender også forespørselsnøkkelen fra appen til serveren.

## English

Net purchase cost excluding VAT is separate from sales price and may be unknown
(blank) or a known zero. The stock screen total uses sales prices excluding VAT multiplied by shelf
quantities. Per-row valuation and missing-purchase-cost banners are hidden.
Counting workbooks retain purchase costs, with explicit unknown-cost warnings.
Stock and stock-count XLSX downloads include totals and numeric fields. Counting
sheets provide blank count inputs and difference/value formulas without updating
stock automatically. Names are written as text; no macros or external links.
Desktop, web and Android use the same API. Android scan receipt dialogs now show
location/shelf lists correctly. Physical Android testing is still required.
