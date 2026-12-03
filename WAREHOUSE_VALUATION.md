# Lagerverdi, nettopris og Excel-eksport

Fra Salsy server/PC 1.1.24 og Warehouse 0.11.14.

## Nettopris på varer

På **Lager → Varer → Ny vare / Rediger** fylles **Netto innkjøpspris eks. MVA**
inn separat fra salgsprisen. Det er innkjøpskostnaden per enhet, uten MVA. Velg
ikke «Pris inkl. MVA» for innkjøpsprisen; dette valget gjelder bare salgsprisen.
Tom innkjøpspris betyr ukjent, mens 0 betyr en kjent kostnad på null kroner.
Leder med lager- eller fakturaadministrasjon kan sette prisgrunnlaget. Eldre
klienter som utelater feltet ved redigering, sletter ikke lagret innkjøpspris.
Vanlig lagertilgang gir ikke rett til å sette innkjøpspris ved vareopprettelse.

## Total lagerverdi

Under **Lager → Beholdning** vises totalverdien over tabellen til høyre.
Verdien beregnes på serveren som registrert antall på hver hylle multiplisert
med dagens innkjøpspris eks. MVA. Hylleverdier avrundes til to desimaler og
summeres. Også inaktive varer og historiske inaktive hyller med beholdning
regnes med. Valgt avdeling avgrenser både oversikten og eksporten.

Varer med beholdning og manglende innkjøpspris vises som **Ikke verdsatt**.
Da står det **Kjent lagerverdi eks. MVA (ufullstendig)** med antall varer som
mangler nettopris. Salgspris brukes ikke som erstatning. Fyll inn manglende
priser for å få fullstendig total. Dette er nåverdi basert på registrerte
innkjøpspriser, ikke historisk FIFO/gjennomsnittskost eller automatisk ukurans.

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
(blank) or a known zero. Server-side valuation multiplies current cost by shelf
quantities and sums rounded shelf values within the selected department.
Unknown costs make the total incomplete; sales prices are never substituted.
Stock and stock-count XLSX downloads include totals and numeric fields. Counting
sheets provide blank count inputs and difference/value formulas without updating
stock automatically. Names are written as text; no macros or external links.
Desktop, web and Android use the same API. Android scan receipt dialogs now show
location/shelf lists correctly. Physical Android testing is still required.
