# Salsy 1.1.24 – lagerverdi, Excel og enklere utlegg

- Taxi krever ikke egen forklaring/godkjenningstekst på kvitteringen. Dato, beløp og vedlegg er nok for utleggsgrunnlaget. Beskrivelse og overskrift er valgfrie for ordinære utlegg; attestant og bekreftelse beholdes. Utenlandsk valuta krever fortsatt dokumentert kurs.
- Egen netto innkjøpspris eks. MVA på varer, adskilt fra salgspris. Lagret pris bevares når eldre klienter redigerer uten det nye feltet.
- Total lagerverdi eks. MVA under Beholdning, beregnet av felles server-API. Varer uten innkjøpspris merkes som ikke verdsatt, med tydelig ufullstendig total. Det brukes ikke salgspris som reserve.
- Excel-eksport for lageroversikt og varetelling. Nettopriser, totalsum, varesammendrag og tellefelt med differanse/verdi-formler. Ingen makroer/eksterne koblinger eller automatisk lagerjustering.
- Android-varemottak viser nå plasseringer og hyller etter skanning: kontekst flyttet fra meldingsfeltet til tittelen, slik at Android ikke skjuler valglisten. Returflytens forespørselsnøkkel videresendes korrekt gjennom Android-broen.
- Tilpasset grense for LibreOffices virtuelle adresserom ved isolert PowerPoint-import. Tids-, fil-, nettverks- og øvrige isoleringsgrenser beholdes.
- Server/PC **1.1.24**, Salsy Android **1.0.10**, Warehouse Android **0.11.14**. Privat serveradministrasjon bygges separat og publiseres ikke. PRP, Kasse og Status videreføres.

Oppdater server/PC og begge Android-appene. Nettklientene følger serverpakken;
last dem på nytt etter oppdatering. Ingen ny Caddyfile kreves.
[Veiledning](WAREHOUSE_VALUATION.md). Lagerverdi bygger på dagens registrerte
innkjøpskostnader, ikke historisk FIFO/gjennomsnittskost eller ukuransvurdering.

Testet med syntetiske data, faktiske PC-/nettklienter og Android JVM-testmiljø.
Fysiske Android-/ARM-enheter og faktisk systemd-omstart er ikke testet.

English: Optional taxi receipt explanation; minimum documented ordinary expenses
retain approval/signature controls. Separate purchase cost, shared inventory
valuation with explicit unknown-cost warnings, numeric XLSX stock/counting sheets
with totals and safe text cells. No stock updates from downloaded files. Android
scan receiving now displays location/shelf choices; return request keys reach the
server. Server/desktop 1.1.24, Android 1.0.10, Warehouse 0.11.14.
