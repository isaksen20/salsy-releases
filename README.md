# Salsy – offisielle installasjonsfiler / official installers

Last ned fra [nyeste utgivelse](https://github.com/isaksen20/salsy-releases/releases/latest).
[Bruksanvisning (PDF)](https://github.com/isaksen20/salsy-releases/releases/latest/download/Salsy-bruksanvisning.pdf) ·
[Regnskapsfører – bruksanvisning (PDF)](https://github.com/isaksen20/salsy-releases/releases/latest/download/Salsy-regnskapsforer-bruksanvisning.pdf) ·
[Lager-API (PDF)](https://github.com/isaksen20/salsy-releases/releases/latest/download/Salsy-lager-API.pdf) ·
[Kassekonfigurasjon (PDF)](https://github.com/isaksen20/salsy-releases/releases/latest/download/Salsy-kassekonfigurasjon-bruksanvisning.pdf) ·
[Utgivelsesnotat 1.2.5](RELEASE_1.2.5.md) ·
[Ressursstyring](RESOURCE_MANAGEMENT.md) · [Kompetanse](COMPETENCIES.md) ·
[Reise og Utlegg](TRAVEL_EXPENSES.md) · [Kurs](COURSES.md) · [Regnskapsfører](ACCOUNTANT.md) ·
[PowerOffice og lønnseksport](POWER_OFFICE_PAYROLL.md) · [Ferieoppgjør](VACATION_FINANCE.md) · [Personalverktøy](STAFF_TOOLS.md) · [Bruksstatistikk](USAGE_STATISTICS.md) ·
[Serverstatus og IT ansvarlig](SERVER_STATUS.md) · [Lys og mørk modus](APPEARANCE.md) · [Passnøkler](PASSKEYS.md) · [Stoffkartotek](STOFFKARTOTEK.md) · [HMS](HMS.md) · [HMS-sikkerhet](HMS_SECURITY.md)

Utvikler og utgiver: **Thomas Isaksen**. Brukerstøtte: support@salsy.eu.
Dette repositoriet inneholder offentlig utgivelsesinformasjon og installasjonsfiler.
Kildekoden holdes privat; ingen åpen kildekodelisens gis. Se
[distribusjonsinformasjon](NOTICE.md) og vilkår på
[norsk](terms-nb.md) / [English](terms-en.md). Tredjepartslisenser følger pakkene.

## Nytt i 1.2.5 / New in 1.2.5

**Møteinnkallinger:** Leder kan opprette og administrere møter under Beskjeder. Ansatte kan svare i Beskjeder og varsler. Aksepterte møter vises i kalenderen, og Salsy Android 1.0.18 viser møtevarsler og svaralternativer.

**Meeting invitations:** Managers can create, edit, postpone and cancel meetings. Employees can respond from the inbox and see accepted meetings on the calendar. Salsy Android supports meeting notifications and responses.

## Fra 1.1.30 / Since 1.1.30

**Nye ansatte og brukere:** Første ledige ansattnummer vises i skjemaet når automatisk nummerering er aktivert. Brukernavn foreslås ved valg av ansatt. Velkomstmeldingen viser bedriftsnavnet i signaturen og kan sendes via SMTP-oppsettet i Lager.

**Employee and account setup:** Displays the next available employee number and suggests usernames when enabled. Welcome emails use the company name in the signature and can be sent through the warehouse SMTP settings.

## Fra 1.1.29 / Since 1.1.29

**Support ved innlogging:** Salsy Android 1.0.18 og Warehouse 1.0.5 viser supportkontakt fra den valgte serveren nederst på innloggingsskjermen. Vises som `Support: --` når kontaktinformasjon mangler.

**Login support:** Both Android apps display the selected server’s support contact details before login.

## Fra 1.1.28 / Since 1.1.28

**Appoppdateringer:** Salsy Android og Warehouse planlegger daglig sjekk kl. 07.30 lokal tid og varsler når en ny versjon oppdages. Nedlastingsfremdrift vises i appen, som deretter åpner Androids pakkeinstallasjon for bekreftelse. Android kan forskyve tidspunktet for bakgrunnssjekken. Begge appene sjekker også manglende og nye Android-tillatelser ved åpning. Tillatelsene kan åpnes på nytt i **Innstillinger → Apptillatelser**.

**App updates:** Salsy and Warehouse schedule a daily check at 07:30 local device time and notify users of new versions. The apps display download progress and open Android’s package installer with the verified APK. Android may defer the background check.

## Fra 1.1.27 / Since 1.1.27

**Ansattnummer, Minioppgaver og Warehouse på web:** Felles grunnnummer for automatisk nummerering, skrollbar liste over minioppgaver og lokal lesing av QR- og strekkoder i nettlesere uten innebygd strekkodeleser. Tilgangskontrollen for felles nummerinnstillinger er strammet inn.

**Employee numbering, mini tasks and Warehouse web:** Configurable starting employee number, scrollable mini-task list and locally decoded QR codes and barcodes. Shared numbering settings require company-wide access when departments are enabled.

## Fra 1.1.26 / Since 1.1.26

**Arbeidsordre og lager:** Utførelsespris kan oppgis inkl. MVA med et eget valg. Salsy beregner netto, MVA og total, og lagrer prisgrunnlaget ved fullføring. Beholdning viser total lagerverdi basert på salgspris eks. MVA; radkolonnen med lagerverdi og listen over manglende nettopriser er fjernet. Varetellingseksporten bruker fortsatt netto innkjøpspris. Server/PC 1.2.5, Salsy Android 1.0.18, Warehouse 1.0.5. [Arbeidsordre](WORK_ORDERS.md) · [Lager og varetelling](WAREHOUSE_VALUATION.md).

**Work orders and inventory:** Optional tax-inclusive execution pricing, exact server-side net/VAT totals and immutable completion snapshots. Stock-screen totals use sales prices excluding VAT; counting workbooks retain purchase costs. The per-row valuation column and missing-cost banner are removed from stock screens.

## Fra 1.1.25 / Since 1.1.25

**Arbeidsordre:** Varer reserveres automatisk når fristen er under 10 arbeidsdager unna. Fullføring trekker varer fra lageret, lagrer utførelsespris, varepriser, MVA og total, og sender ordregrunnlaget via bedriftens SMTP-oppsett når ekstern ordrefakturering brukes. Manglende lager eller e-postoppsett stopper fullføring uten delvis uttak. Server/PC 1.1.25, Salsy Android 1.0.11; Warehouse 0.11.14 videreføres. [Veiledning](WORK_ORDERS.md).

**Work orders:** Deadline-based inventory reservations, atomic stock consumption, execution pricing and immutable VAT totals. Completed work orders use the existing SMTP order-summary queue in external invoicing mode, with duplicate protection and visible retry/uncertain-delivery handling.

## Fra 1.1.24 / Since 1.1.24

**Lager og utlegg:** Egen netto innkjøpspris på varer, total lagerverdi eks. MVA og XLSX-eksport for lageroversikt og varetelling. Manglende priser merkes tydelig. Taxi krever ikke ekstra begrunnelse; dato, beløp og vedlegg er nok for utleggsgrunnlaget. Android viser plasseringer og hyller ved skannet varemottak. Server/PC 1.1.24, Salsy Android 1.0.10, Warehouse 0.11.14. [Veiledning](WAREHOUSE_VALUATION.md).

**Inventory and expenses:** Separate purchase costs, shared stock valuation and numeric stock/counting workbooks. Unknown costs remain explicit. Taxi expense explanations are optional; approval controls remain. Android scan receiving displays its location/shelf lists correctly.

## Fra 1.1.23 / Since 1.1.23

**Ordre i retur:** Hel- og delretur fra ferdig ordre eller tidligere direkteordre. Velg antall og returhylle, skriv årsak og bekreft at varene er lagt tilbake på hyllen. Beholdningen oppdateres og returen loggføres. Ufakturert antall reduseres; kreditnota og tilbakebetaling følges opp separat. Server/PC 1.2.5, Warehouse 1.0.5. [Veiledning](WAREHOUSE_ORDER_BILLING.md).

**Order returns:** Confirmed shelf restocking, full and partial returns, duplicate protection and an audit trail across desktop, web and Warehouse Android. Unbilled quantities are reduced. Issued invoices, external corrections and payment refunds require separate follow-up; no automatic money transfer.

## Fra 1.1.22 / Since 1.1.22

**Lager og ordrefakturering:** Uttak til bedriftens eget bruk med lagerlogg, direktekunder med bare navn og ordrebundne kundeopplysninger. «Innstillinger for ordrefakturering» velger Salsy-fakturering eller direkte SMTP-sending av ferdige ordre til en fast mottaker. E-postene inneholder kundeopplysninger, tidsstempler, pakkelogg, varer, lagrede priser, MVA og summer. Nettordre har stor «FORHÅNDSBETALT MED VIPPS»-merking og beløpet i mindre skrift rett over. Sikker sendestatus beskytter mot utilsiktet gjentatt sending. Server/PC 1.1.22, Warehouse Android 0.11.12; Salsy Android beholdes på 1.0.9. [Oppsett og veiledning](WAREHOUSE_ORDER_BILLING.md).

**Inventory and order invoicing:** Audited company-use withdrawals, order-only quick customers and server-side SMTP order summaries. Department-specific credentials and a fixed recipient stay in the encrypted server vault. Completed orders retain customer, price and tax snapshots. Prepaid webshop orders are clearly marked and remain protected against duplicate invoicing. Unknown send outcomes require a documented resolution. No external invoicing API submission or OAuth mail login is included.

## Warehouse 0.11.11 (02.12.2026)

Bytt tilkoblingsfil fra innlogging eller innstillinger. Reset rydder den gamle tilkoblingen og viser filvalg på nytt. Oppdateringssjekk, nedlastingsknapp og diskret oppdateringsikon fungerer også før innlogging. Dette videreføres i 0.11.12. [Veiledning og tester](RELEASE_WAREHOUSE_0.11.11.md).

## Fra 1.1.21 / Since 1.1.21

**Lager, arbeidsordre og nettbutikk:** Varer og mengder på arbeidsordre, «Må bestilles» ved manglende beholdning og varsler når varebehovet kommer på lager. «Eksporter API-oppsett (TXT)» gir en privat, ferdig utfylt tilkoblingsfil med en separat nøkkel og instruksjoner til Codex. Eget dokumentert lager-API med avdelingsbundne nøkler, disponibel lagerstatus og duplikatsikker innlesing av nettordre fra JSON-fil. Nettordre reserverer varer, pakkes i lagerflyten og bruker en ordrebundet kundekopi. Klikk og hent med Vipps-betaling rapportert av nettbutikken; nettbutikken må kontrollere betalingen selv. Hentebeskjeder åpnes som e-post-/SMS-utkast som sendes fra enheten. Server/PC 1.2.5, Android 1.0.18, Salsy Lager Android 1.0.5.

**Inventory, work orders and webshop:** Product requirements, missing-stock labels and arrival notifications. A documented inventory API provides department-bound credentials, available quantities and idempotent JSON order import. Pickup orders reserve stock, reuse warehouse packing and keep order-only customer details. Vipps verification stays with the webshop; pickup notifications open email/SMS drafts for the operator to send. [API guide (PDF)](https://github.com/isaksen20/salsy-releases/releases/latest/download/Salsy-lager-API.pdf) · [JSON example](salsy-nettordre.json).

## Avtalearbeid fra 1.1.20 / Agreements from 1.1.20

**Avtaler og brukeropprettelse:** Egne avtalemaler med tekstbokser og utfyllingsfelt, tydelig bekreftelse ved sending til signering, valgfrie felter og PDF med bedriftslogo og elektroniske signeringsbekreftelser. Valgfritt automatisk ansattnummer/lønnsnummer og brukernavn. «Send e-post» åpner et velkomstutkast i e-postprogrammet med midlertidige innloggingsdata. Server/PC 1.2.5; Android 1.0.18 bruker den eksisterende signeringsflyten.

**Agreements and account creation:** Custom templates, optional inputs, explicit signing-delivery receipts, and branded PDFs with authenticated signature blocks. Optional employee-number and username generation. An explicit email action opens a temporary-credentials welcome draft in the configured email application. Desktop and web share the server rules. Existing Android signature access is retained.

## Fra 1.1.19 / Since 1.1.19

**Android 1.0.8 (01.12.2026):** Rettet pilspissen på kalenderens oppdateringsikon i lys og mørk modus. / Fixed the calendar refresh arrowhead in light and dark mode. Server/PC remains at 1.1.19.

**Kompakt mobilkalender:** Stempling viser bare knappene på Android og mobilnett. Kalenderoppdatering ligger som en liten ikonknapp ved logoen. Android viser et diskret blått/turkist nedlastingsikon øverst til høyre når en ny offisiell appversjon finnes; trykk for å åpne Innstillinger og laste ned. Ikonene holder seg på én linje på smale skjermer. Server/PC 1.2.5, Salsy Android 1.0.18.

**Compact mobile calendar:** Clock buttons use less space, and calendar refresh moves to the header. Android shows a small Salsy-coloured download icon only when an official app update is available. Tapping it opens Settings. No extra header row is added.

## Fra 1.1.18 / Since 1.1.18

**Utvidet stempling:** Leder kan aktivere funksjonen under Innstillinger → Stemplingssystem når stempling er aktivert. Ansatte stempler inn på nytt ved bytte av arbeidssted og stempler ut én gang ved arbeidsdagens slutt. Mellomregistreringene logges med sted og tidspunkt; kalender, vaktbok og «Bruk stemplingstider» beholder første inn- og avsluttende utstempling som arbeidsperiode. Funksjonen er av som standard. Oppdater server/PC til 1.2.5 og Salsy Android til 1.0.18. Se [stemplingsveiledningen](STAFF_TOOLS.md).

**Extended time clock:** Optional location check-ins record where an employee works without restarting the working session. One final checkout closes it. Desktop, desktop web, mobile web and Android use the same API and payroll rules. Restart the server and reload web clients after updating.

## Fra 1.1.17 / Since 1.1.17

**Sikkerhetsoppdatering:** Store opplastinger kontrollerer innlogging før mottak, deler begrenset kapasitet og har tidsgrense. Python- og Caddy-avhengigheter er oppdatert. Se [sikkerhetsgjennomgangen](SECURITY_REVIEW_2026-11-28.md) for funn, tester og gjenstående forbehold. Etter installasjon må både Salsy og Caddy/HTTPS startes på nytt; en omstart av servermaskinen gjør dette når automatisk oppstart er konfigurert. Ingen ny Caddyfile eller DNS-endring kreves.

**Security update:** Large uploads authenticate before buffering, share a bounded budget and enforce read deadlines. Python and Caddy dependencies are updated. See the security review for findings and limitations. Restart both Salsy and Caddy/HTTPS after installing. Android remains unchanged.

## Fra 1.1.16 / Since 1.1.16

**Lageretiketter:** Nye QR-koder har Salsy-klokken i midten i rent svart/hvitt. Eksisterende koder beholdes uendret ved ny utskrift. PC og PC-nett har et ekstra PDF-format på 4 × 6 tommer, med stor QR-kode, varenavn og varenummer. Dagens A4-etiketter og strekkoder beholdes. Server/PC 1.1.16; Android 1.0.5 var uendret.

**Warehouse labels:** New warehouse QR registrations include the monochrome Salsy clock; existing codes retain their original artwork. Desktop and desktop web add a 4 × 6 inch product-label PDF alongside existing A4 sheets and barcodes. Both clients use the shared server label API. Android 1.0.5 remained unchanged.

## Fra 1.1.15 / Since 1.1.15

**Stemplingsetikett:** Nytt PDF-format på 4 × 6 tommer ved siden av dagens A4. Stor QR-kode, «Salsy stempling» og plasseringens navn i fet svart skrift. Tilgjengelig i PC, PC-nett og Android; samme kode brukes som før. Nye koder har Salsy-klokken i midten i rent svart/hvitt. Eksisterende koder beholder sitt opprinnelige utseende. Skriv ut i faktisk størrelse / 100 %. En feil ved NFC-skanning i nettklientene er også rettet. Server/PC 1.2.5; Android 1.0.18.

**Clock location labels:** additional portrait 4 × 6 inch PDF with a large vector QR, “Salsy stempling” and the location name in bold black text. Available in desktop, desktop web and Android, using the existing location credential. New credentials include a monochrome Salsy clock icon; existing codes keep their original artwork. Print at actual size / 100%. Also fixes an NFC scanning error in the web clients.

## Fra 1.1.14 / Since 1.1.14

**Overtid og lønnsartnummer:** Innstillinger har et samlet oppsett for overtidsgrenser og satser, med valgfrie 50/100 % og tidsrom, ukedager og helligdager for høy sats. Standard er lovens 40 % og normalt 9/40 timer; valgt tariff beholdes. PDF viser tallkode sammen med tekstkoden; CSV og vanlig Excel får en egen kolonne. Uten eget register brukes dokumenterte PowerOffice-standarder 100 Fastlønn og 120 Timelønn. Egne koblinger har forrang. Server/PC 1.2.5; Android 1.0.18.

**Overtime and numeric pay item codes:** company overtime thresholds and rates can be configured in Settings, including 50/100% and periods for the higher rate. Statutory defaults remain 40% and normally 9/40 hours, with collective agreements retained. PDF exports show numeric and text codes together; CSV and regular Excel include a separate numeric-code column. Documented PowerOffice defaults are used for fixed salary (100) and hourly pay (120) when no custom register exists. Company mappings take precedence.

## Fra 1.1.13 / Since 1.1.13

**Bankdager og lønnsgrunnlag:** utbetalingsdato flyttes til siste bankdag før helg, norsk helligdag eller julaften. Skjæringsdatoen flyttes tilsvarende og videre til siste virkedag ved behov. Opptjeningsperiodene følger hverandre uten hull; tidligere utstedte lønnsslipper beholder sine lagrede perioder. Faktisk utbetalingsdato vises i PC/nett, på mobil og i Android. PDF viser **TOTALT FØR SKATT** med fet skrift øverst på hver ansatts side, også fortsettelsessider; refusjoner vises separat. Server/PC 1.2.5; Android 1.0.18.

**Banking dates and payroll PDFs:** paydays move to the preceding Norwegian banking day, with a matching cut-off adjustment and contiguous earning windows. Issued payslips retain their frozen periods. Actual payment dates appear across desktop, web and Android. Each employee's PDF page, including continuation pages, shows a bold **TOTAL BEFORE TAX**; reimbursements are separate. Server/PC 1.2.5; Android 1.0.18.

## Fra 1.1.12 / Since 1.1.12

**Lønn:** fast månedslønn med separat timelønn for overtid og tillegg, og datostyrte valg per ansatt for forskuddsvis/etterskuddsvis ordinær lønn og egne perioder for variable betalinger. PDF, CSV/Excel, PowerOffice og lønnsslipper bruker samme grunnlag. Skjæringsdatoene justeres nå for bankdager som beskrevet over.

**Payroll:** independent monthly salary and hourly overtime/supplement rates, dated employee payment schedules and separate variable earning periods. Exports, payslips and mobile estimates share the calculations; banking-date adjustments now apply as described above.

## Fra 1.1.11 / Since 1.1.11

**Logo i Server/PC og nettklientene:** samme gjennomsiktige logo og tynne hvite kontur som i Android 1.0.1. Den hvite ruten rundt logoen er fjernet fra PC-sidemenyen og mørke nettklienter. Oppdater Server og PC til 1.1.11 og last nettappene på nytt. Android er fortsatt 1.0.1.

**Server/PC and web client logo:** transparent artwork with a thin white contour, matching Android 1.0.1. Removes the white logo panel in the PC sidebar and dark web clients. Update Server and PC to 1.1.11 and reload web apps. Android remains at 1.0.1.

## Fra 1.1.10 / Since 1.1.10

**Avtalesignering:** varsler over den ansattes kalender, opplasting av eldre arbeidsavtaler/taushetserklæringer og passordbekreftet registrering fra begge parter. Original PDF og signaturbekreftelse beholdes. **Avslutt arbeidsforhold** krever lederens personlige passord.

**Agreement signing:** own pending-signature notices, upload and two-party registration acknowledgement of earlier employment/confidentiality PDFs, preserved originals and signature records. Ending employment requires the manager’s personal password.

## Fra 1.1.9 / Since 1.1.9

**Vaktbok:** fravær fulgt av nye vakter gir ikke lenger serverfeil. Nettklientene håndterer ugyldige serversvar med en leselig melding og HTTP-status.

**Roster fix:** prevents a server failure when absence information precedes another shift across employees or dates. All roster views retain correct statuses. Web clients handle non-JSON errors safely, with a readable message and HTTP status.

## Fra 1.1.8 / Since 1.1.8

**Detaljert lønnsgrunnlag i PDF:** stående A4 med alle datoer i rekkefølge, ordinær tid før overtid samme dato, ferie/avspasering og summer øverst og nederst. Ansattfeltet viser utbetalingskonto og gjenstående feriedager ved periodeslutt, med framtidige reservasjoner separat. Hver ansatt starter på ny side, og lange dagsoversikter fortsetter med gjentatt navn og tabellhode. Felles lønnsberegninger og PowerOffice-importens sju kolonner beholdes.

**Detailed payroll PDF:** portrait A4, chronological daily hours and overtime, leave/time bank information, employee details and totals above and below. Each employee starts on a new page; long tables continue with repeated employee headings. Shared payroll calculations and the exact PowerOffice import format remain unchanged.

## Fra 1.1.7 / Since 1.1.7

- **Arbeidsordre:** valgfri modul for PC, PC-nett, mobilnett og Android. Opprett ordre med frist, prioritet og tildelte ansatte. Leder bestemmer påkrevde felt og egne tilleggsfelt. Søk, Mine/Alle og Ikke utførte/Fullførte følger samme avdelingsavgrensede API. Fullføring lagrer bruker, tidspunkt og utført arbeid.
- **Synlig vaktstatus:** På jobb, Kurs, Annet oppdrag og Møte kan velges fra vakten. Statusen vises i kalender og vaktbok uten å endre arbeidstid, betalte timer, lønn eller fravær.
- **Android 1.0.18:** arbeidsordre og vaktstatus med samme oppsett og validering som PC/nett. Ny bruksanvisning følger utgivelsen.

Optional work orders now support configurable required/custom fields, deadlines, employee assignments, search and completion history across desktop, web and Android. Informational shift statuses never change payroll or absence records.

## Fra 1.1.6 / Since 1.1.6

- **Kameraveiledning:** Innstillinger → Kamera → Tillat kamerabruk viser trinn for Chrome på iPhone/iPad, Safari på iPhone/iPad og Chrome på Android. Veiledningen finnes i mobilnett, PC-nett og PC, på norsk og engelsk, med offisielle kilder. Den starter ikke kameraet eller endrer tillatelser.
- **Oppdateringsknapp i sidemargen:** ↻ ligger ved rollen og brukernavnet. Topplinjen er fjernet i PC og PC-nett. Regnskapsfører beholder knappen blant sine øvrige toppknapper.

Camera permission help is available in Settings, with browser-specific instructions and official sources. Desktop refresh has moved to the sidebar beside your identity; the old top strip is removed.

## Fra 1.1.5 / Since 1.1.5

- **Automatisk oppfrisking ved trygge overganger:** nye data vises når du bytter fane eller lukker et vindu. Andre åpne vinduer og ulagrede redigeringer på siden stopper automatisk nytegning. PC og PC-nett bevarer veivisere, tekst og valgt PDF under bakgrunnshenting. **↻** beholdes for manuell oppdatering.

Fresh data is applied at safe tab and dialog transitions. Open editors and unrelated page drafts prevent automatic redraws. Both desktop clients retain the manual refresh button.

## Fra 1.1.4 / Since 1.1.4

- **Leselig vaktbok:** opptil to linjer i hver celle, avkorting innenfor kolonnen og full tekst ved pekeren. Ansatte med arbeid vises før fri og heldagsfravær.
- **Lønnsgrunnlag og PowerOffice:** én ansatt per PDF-side, kontonummer og rødt førstegangsvarsel ved kontobytte. Egen SalaryBasis Excel-import, oppsett av lønnsarter og klargjort API-overføring med forhåndskontroll og kvitteringer. Se [PowerOffice-veiledningen](POWER_OFFICE_PAYROLL.md).

Background polling preserves drafts and chosen files. Safe transitions apply fresh data automatically; the circular arrow is also available. Roster cells wrap to two lines and keep workers first. Payroll PDFs include payout accounts and a first-export account-change notice. PowerOffice file/API integration requires company-specific setup; live provider testing and credentials are still required.

## Fra 1.1.0 / Since 1.1.0

**Utstyrskontroll** er en valgfri modul for utstyrsregister, egne kontrollister og kontroll ved bruk. Fire eksempelmaler følger med. Utstyret får automatisk et unikt femsifret nummer; kjøretøy kan ha registreringsnummer i tillegg. Skriv ut QR-etiketter i 4 × 6 tommer og åpne riktig utstyr etter innlogging. Avvik, bruksstans, dokumentert utbedring og uforanderlig kontrollhistorikk følger avdeling og tilganger. [Veiledning](EQUIPMENT_INSPECTIONS.md).

Optional equipment inspections include editable checklists, automatic five-digit equipment numbers, vehicle registration, 4 × 6 inch QR labels, authenticated mobile lookup, fault follow-up and immutable history. Pre-use checks do not replace required maintenance or expert inspections.

## Fra 1.0.1 / Since 1.0.1

HMS har kompakte faneknapper som på Ansettelse-siden. Aktiv fane er markert. PC-nett viser flere korte rader ved behov, mens mobilnett og Android lar fanerekken rulles sideveis. Dette retter den store loddrette menyen som tok opp skjermen. Oppdater server og PC til **1.2.5**, og Salsy Android til **1.0.18**. Start serveren på nytt og last nettklientene på nytt. Ingen ny Caddyfile kreves.

HMS now uses compact tabs with a visible selected state across desktop, web and Android. Mobile tabs scroll horizontally.

## Fra 1.0.0 / Since 1.0.0

HMS samler nå hele oppdraget: enkle avvik, tilpassbar risikomatrise, tiltak, SJA, vernerunder, versjonert håndbok, mål/ansvar, årshjul og integrasjoner med eksisterende kurs, kompetanse og stoffkartotek. Arbeidsmiljøundersøkelser har personvernvern for små grupper. Separat identifisert, konfidensiell varsling har eksplisitte saksmottakere; administratorrett alene gir ikke innsyn. Kanalen er av til bedriften har konfigurert egne rutiner. [HMS-veiledning](HMS.md) · [Sikkerhet og personvern](HMS_SECURITY.md).

Utgaven inkluderer også arbeidsavtaler og taushetserklæringer med elektronisk aksept, stemplingsavvik med forklaring/lederlogg, stoffkartotekets kontrolliste, serverstyrt support og lønnsgrunnlag som PDF med én ansatt per side. [Detaljer](COMPANY_CONTROLS_0.98.md).

The complete health and safety workspace includes risk assessments, job safety analyses, inspections, controlled documents, action plans, annual schedules, qualifications, confidential surveys and a separate identified confidential reporting channel. Ordinary administrators do not automatically see confidential cases. See the Norwegian guides before company activation. This is not an independent safety certification or automatic legal compliance approval.

Oppdater server og PC til **1.2.5**, start serveren på nytt, oppdater Android og last nettklientene på nytt. [Utgivelsesnotat](RELEASE_1.2.5.md). ARM64 har samme serverfunksjoner. Fysisk telefon, Raspberry Pi og faktisk systemd-oppstart er ikke testet i denne runden; automatiske tester bruker syntetiske data. Privat serveradministrasjon beholdes lokalt.

## Fra 0.97.3 / Since 0.97.3

Passnøkler starter automatisk når innlogging vises i mobilnett, PC-/regnskapsførernett
og Warehouse, når enheten husker en lokalt aktivert eller tidligere brukt nøkkel,
brukernavn og klientkode. Utløpt økt starter ny bekreftelse. Egen utlogging og avbrudd
gir ingen løkke, og passord er fortsatt tilgjengelig. Eldre oppsett trenger én
manuell passnøkkelinnlogging etter oppgradering. Nettleseren kan kreve et trykk.
[Oppsett / English](PASSKEYS.md).

Salsy Android **1.0.18** og Warehouse **1.0.5** starter aktivert biometri
ved åpning av innlogging og når økten må fornyes. **Innstillinger → Appoppdatering**
viser **Last ned oppdatering** når en nyere offisiell APK finnes. Nedlastingen åpnes
i nettleseren og installasjonen bekreftes av brukeren. Konto- eller bedriftsdata
sendes ikke i oppdateringssjekken. Ni timers mobilgrense og PC-nettets 30 minutters
inaktivitet gjelder fortsatt.

Fra 0.97.3 følger også forbedringene som først ble laget lokalt etter 0.97.0:

- Vaktbok med dag-, tredagers- og ukevisning i PC og PC-nett.
- Utvidet deling av ordinære ansattilganger for Administrator/leder og IT med brukeradministrasjon. Regnskapsførertilgangene forblir avgrenset til regnskapsførerrollen.
- **Stoffkartotek** med import/eksport i **.sdb**, original PDF og faremerking/tiltak/verneutstyr. Import krever gjennomgang, hopper over identiske duplikater og overskriver ikke eksisterende produkter. Avdelingsgrenser håndheves. **48 produktikoner**.

Oppdater server og PC til **1.2.5**, start serveren på nytt og last nettklientene
på nytt. [Utgivelsesnotat / release notes](RELEASE_1.2.5.md).

Automatic passkey prompts are available on remembered devices across mobile,
desktop/accountant and Warehouse web. Native Android biometrics start at login
and reauthentication. Explicit sign-out, cancellation and password fallback remain
available. Android Settings checks official app releases and offers direct APK
downloads. This release also includes roster day/week views, expanded delegated
staff permissions, and SDB chemical register import/export with 48 icons.

Physical Android biometrics and Safari/iPhone have not been tested. ARM64 is
checked under QEMU. Private server administration is built locally and excluded
from public downloads. User-provided product PDFs/SDB files are not published.
Existing tariff coverage remains incomplete and Checkout remains test-only.

The separate illustrated chemical HMS course is available for manual import:

- [PowerPoint course](https://github.com/isaksen20/salsy-releases/releases/latest/download/HMS-ved-bruk-av-kjemikalier.pptx)
- [Quiz with answer key](https://github.com/isaksen20/salsy-releases/releases/latest/download/Prove-HMS-ved-bruk-av-kjemikalier.txt)
- [Import guide](https://github.com/isaksen20/salsy-releases/releases/latest/download/HMS-kjemikalier-LES-MEG.txt)

## Passnøkler fra 0.96.2

Passnøkler støttes i mobilnett, PC-nett, regnskapsførersiden og Warehouse-nett.
Aktiver under **Innstillinger → Passnøkler** etter vanlig innlogging, eller bruk
knappen **Passnøkler** på regnskapsførersiden. Bekreft passord og klientkode.
Riktig konfigurert HTTPS-domene og port kreves. [Oppsett / English](PASSKEYS.md).

## Lys og mørk modus fra 0.96.1

Velg **Innstillinger → Utseende** i PC, Android, mobilnett, PC-nett og Warehouse.
Regnskapsfører har **Tema** øverst til høyre. [Veiledning](APPEARANCE.md).
Salsy Status **0.1.3** har innstillinger, testvarsel og server-widget.
[Oppsett](SERVER_STATUS.md).

Kalenderrettingen fra Salsy Android 0.35.8 er også med i **1.0.18**.
[Last ned Android](https://github.com/isaksen20/salsy-releases/releases/latest/download/salsy-android-1.0.18.apk).

## Nettsidelenke i Brukerstøtte fra 0.95.7

Brukerstøtte har nå en klikkbar lenke til **https://salsy.eu/** under
**support@salsy.eu** på PC, Android, mobilnett og Warehouse. Dette gjelder også
Kasse og regnskapsførersiden. PRP har en **Brukerstøtte**-knapp med samme lenke.
Lenken åpner enhetens nettleser eller en ny nettleserfane. Den egne
[regnskapsførerveiledningen (PDF)](https://github.com/isaksen20/salsy-releases/releases/latest/download/Salsy-regnskapsforer-bruksanvisning.pdf)
følger med. Oppdater server og aktuelle apper, start serveren på nytt og last
nettklientene på nytt. [Utgivelsesnotater](RELEASE_0.95.7.md).

Support includes a clickable official website link across native and web clients,
including Checkout, PRP and the accountant workspace. Updated general and
accountant PDF manuals are included. Existing access and calculations are unchanged.

## Beskjeder på mobil fra 0.95.6

Mobilkalenderen på **/app/** og Android **0.35.5** viser **1 ny beskjed** eller
**2 nye beskjeder** som en lenke til **Beskjeder og varsler**. Bare din kontos
uleste, tilgjengelige varsler telles. Markering som sett eller fjerning oppdaterer
antallet; ved null skjules telleren. Den oppdateres automatisk mens kalenderen
brukes og når du kommer tilbake til appen/fanen. Oppdater server og Android,
start serveren på nytt og last mobilnettklienten på nytt.
[Utgivelsesnotater](RELEASE_0.95.6.md) · [Veiledning](STAFF_TOOLS.md).

Mobile web and Android show an own-account unread count linking to the inbox.
The indicator refreshes while visible and is hidden at zero. Existing seen/delete
actions and permission boundaries are retained.

## Dagens minioppgaver fra 0.95.5

Mobilnettklienten på **/app/** og Salsy Android **0.35.4** viser **Dagens
minioppgaver** over kalenderen. Navn, valgfrie tider og beskrivelse vises i
kronologisk rekkefølge. Listen gjelder dagens norske dato, også når du blar
til en annen måned, og skjules uten oppgaver eller når modulen er av.
Androids kalenderoppdatering henter nye tildelinger fra serveren. PC og PC-nett
beholder eksisterende visning inne i kalenderen. Oppdater server og Android,
start serveren på nytt og last mobilnettklienten på nytt.
[Utgivelsesnotater](RELEASE_0.95.5.md) · [Personalverktøy](STAFF_TOOLS.md).

Mobile web and Android show today's assigned mini tasks above the calendar,
chronologically, independently of the browsed month. Android refresh fetches
current assignments. Existing desktop views and access controls are retained.

## Bruksstatistikk fra 0.95.4

Serveren rapporterer automatisk ett tall for aktive kontoer til demoserveren.
Rapporteringen kan slås av i serverfanen **Bruksstatistikk**. Ingen navn,
e-post, klientkode eller bedriftsdata sendes. Tallene er egenrapporterte
kontoer, ikke unike personer; eldre rapporter utløper etter 30 dager.
Mottak må aktiveres på demoserveren etter oppgradering. Les
[veiledningen](USAGE_STATISTICS.md) og [utgivelsesnotatene](RELEASE_0.95.4.md).

Servers report an active-account count by default with an opt-out. Latest
self-reported counts expire after 30 days; no account/company details are sent.
Collection must be enabled on the upgraded demo host.

## Stempling og innloggingsfrister fra 0.95.3

Stemplingskameraet kan startes på nytt etter avbrudd/hengende video. Mobilvalg
**Forbli innlogget** varer maksimalt ni timer fra innlogging. PC og PC-nett logger
ut etter tretti minutter uten brukeraktivitet; bakgrunnshenting teller ikke.
Manuell stempling avviser ugyldige sommertider og identiske tidspunkter.
[Utgivelsesnotater](RELEASE_0.95.3.md) · [Sikkerhetsgjennomgang](SECURITY_REVIEW_2026-11-13.md).

QR video recovery and clock-entry validation improved. Mobile stay-signed-in is
limited to nine hours; PC/desktop web use thirty-minute inactivity sign-out.


## Kronologiske minioppgaver fra 0.95.1

Tildelte minioppgaver i kalenderen sorteres etter starttid, med oppgaver uten
starttid nederst. Rekkefølgen oppdateres også når oppgaver tildeles i det åpne
kalendervinduet. Samme retting gjelder PC, PC-nett og mobil gjennom den felles
serveren. Biblioteket beholder alfabetisk rekkefølge. Oppdater server og PC,
start serveren på nytt og last nettsiden på nytt.

## Ferieoppgjør og utvidet regnskapsførerportal fra 0.95.0

Leder velger datert ferieoppsett: betalt ferie uten samlet trekk, ubetalt ferie
med trekk for planlagte timer, eller samlet ferieoppgjør i valgt måned.
Årsoppgjør forhåndsberegnes og bekreftes per ansatt. Feriepenger og ferietrekk
er separate poster; ordinær lønn beholdes når ferien tas ut ved årsoppgjør.
Kontroller avtalte ferieuker, ekstraferie, tidligere utbetalinger og lokale
beregningsmåter. Utstedt lønn sperrer historiske endringer.
[Veiledning for ferieoppgjør](VACATION_FINANCE.md).

Regnskapsfører har en egen avgrenset redigeringsrettighet til lønnssatser,
lønnstabeller, skattekort, tillegg, kontrakter og ferieoppgjør. Nye kontoer får
rettigheten som standard. Eksisterende eksplisitte tilgangslister beholdes;
leder kan aktivere rettigheten under **Brukere og tilganger**. Økonomisk ansvar
for attestering er ikke et krav for å opprette en regnskapsførerkonto.

Fakturering må være aktivert før fakturaer vises. Regnskapsfører kan velge
**Alle fakturaer (uansett dato)**, åpne dokumentene og eksportere listen til
CSV eller Excel. HR-notater, medisinske opplysninger og avdelingsgrenser
beskyttes fortsatt. Velg én avdeling før lønnsopplysninger endres.
[Regnskapsførerveiledning](ACCOUNTANT.md).

Denne utgivelsen inkluderer også personalverktøyene fra den tidligere lokale
0.94.0-utgaven: Minioppgaver, stemplingslogg og begrunnet bruk av stemplingstid
til lønn, samlet ferieoversikt, korrigering av timebank og OnCall per dag i
skiftplanen. [Veiledning](STAFF_TOOLS.md) · [Endringsliste](RELEASE_0.94.0.md).
Salsy Android 1.0.18 følger med. Oppdater server og PC, start serveren
på nytt og last nettklienten på nytt. Regnskapet er fortsatt skyggeregnskap.

## Fakturainnstillinger og bankavstemming fra 0.92.0

PC og PC-nett har **Fakturainnstillinger** oppe til høyre. Generelt, EHF,
eFaktura, fakturaavstemming og Open Banking / API samles i et eget vindu.
Importer ISO 20022 camt.053/camt.054, Nets OCR giro eller CSV med
forhåndsvisning og duplikatkontroll. Avstem innbetalinger, delbetalinger og
restbeløp; opphev feil koblinger med historikk. KID kan aktiveres for nye
fakturaer etter bekreftet bankavtale. Bedriften kan velge egen API-leverandør,
HTTPS-adresse, autentisering og JSON-feltkoblinger.

Kun lesing av bankdata; ingen betalinger sendes. Bankavtale og samtykke kreves.
BankID/OAuth, tokenfornyelse, mTLS og alle leverandørspesifikke formater er ikke
universelt støttet. Ekte bankintegrasjon er ikke produksjonstestet.
Ingen automatisk bokføring i hovedboken. eFaktura-sending er fortsatt kun
klargjort. Oppdater server og PC, restart serveren og last nettklienten på nytt.
Les [veiledningen for fakturaavstemming](INVOICE_RECONCILIATION.md).

## EHF og sikkerhetsrettelser fra 0.91.1

PC og PC-nett har lokal EHF-kontroll, XML-eksport og Recommand-integrasjon.
Sending krever bedriftens egen avtale og API-tilgang; testmiljø er standard.
Kunder velges som Privatkunde eller Bedriftskunde. eFaktura er kun klargjort.
Miljøbundet sendebekreftelse, aktive sendesperrer, atomisk lagring, tryggere
statusoppdatering og feilbehandling inngår i denne utgivelsen. Produksjonssending
har ikke vært tilgjengelig for testing. Oppdater både server og PC, restart
serveren og last nettklienten på nytt. Java/Saxon installeres som avhengigheter.
Les [EHF-veiledningen](EHF.md) og [sikkerhetsgjennomgangen](SECURITY_REVIEW_2026-11-09.md).

## Kursfiler og fjerning av tildeling fra 0.90.0

Leder kan velge **Fjern tildeling** fra kursstatus på PC og PC-nett. Tilgangen stoppes,
mens tidligere forsøk og resultater beholdes i serverens historikk. Fjernede
introduksjoner tildeles ikke automatisk igjen; ordinære kurs kan tildeles på nytt.

**Eksporter kurs (.ksa)** inneholder siste lagrede utkast med lysbilder, bilder,
bakgrunn, prøve/fasit, tidsgrenser, beståttgrense og antall forsøk. Ansatte og
resultater følger ikke med. **Importer kurs (.ksa)** oppretter et nytt upublisert
utkast som leder kontrollerer, publiserer og tildeler. Filen er ikke kryptert og
inneholder fasit: del den bare med kursholdere. Maks 40 MiB og 24 MiB bilder.
Les [kursveiledningen](COURSES.md).

## Større lysbilder og prøveforsøk fra 0.89.1

Kurs bruker mer av skjermen i PC, PC-nett og mobilnett, med fullskjerm og
zoom/panorering av kursbilder. Android 1.0.18 viser større kursbilder og
har fullskjerm med knipezoom.

Leder velger **Antall prøveforsøk** i kursbyggeren, med **2 som standard**.
Etter siste feilslåtte forsøk vises **Du har ikke bestått, kontakt din leder**.
Serveren sperrer egen omstart; leder med kurstilgang kan nullstille kurset og
gi en ny runde. Tidligere forsøk og nullstillinger beholdes. Eldre kurs uten
feltet får to forsøk, og tidligere fullførte forsøk teller med.
Introduksjonskursene har fortsatt ingen prøve. Les [kursveiledningen](COURSES.md).

## PowerPoint-kurs og introduksjoner fra 0.89.0

Importer PPTX i **Kurs** i PC-klienten og PC-nettklienten. Presentasjonen blir
et nytt utkast med ett bilde per lysbilde; legg til prøve etterpå om ønskelig.
Skjulte lysbilder tas også med. Importen støtter inntil 20 MiB og 100 lysbilder.
Animasjon, video og lyd blir ikke interaktive kurselementer. Konverteringen
bruker LibreOffice/Poppler i en nettverksisolert Bubblewrap-sandkasse og krever
nye systemavhengigheter som følger serverpakkens avhengighetsliste.

Når Kurs aktiveres, tildeles illustrerte introduksjoner automatisk: ni
innholdssider for leder/admin og seks for ansatte på mobil, på norsk og engelsk.
**Introkursene har ingen prøve.** Også ledere uten ansattilknytning får eget
kurs. Fullføring beholdes når modulen slås av/på. Les [kursveiledningen](COURSES.md).

## Ressursstyring og Kompetanse

Aktiver **Ressursstyring og Mine oppgaver** i Innstillinger → Tilleggsmoduler.
Leder får en tidslinje med ansatte, vaktrammer og oppgaver med faste klokkeslett,
detaljer, kompetansekrav og prioritet. Dra oppgaver vertikalt fra oppgaveruten
til en ansatt eller mellom ansatte; klokkeslettet beholdes. Vaktene åpner de
samme handlingene som kalenderen. Datofestede oppgaver kan gå over midnatt.
Et gjenbrukbart oppgavebibliotek kommer senere.

Utenfor vakten tilbys **Avbryt**, **Utvid vakt automatisk** eller **Endre start/slutt
manuelt**. Vaktutvidelse og tildeling lagres samlet med kalenderens kontroller.
Kompetansekrav, overlapp, fravær, GS-arbeidstid og betalt hvile/deldagsfri kontrolleres.
Ansatte får **Mine oppgaver** i PC, PC-nett, mobilnett og Salsy Android og ser
bare sine egne oppgaver. Modulen er valgfri og beholder data ved deaktivering.

Aktiver også **Kompetanse** for å administrere kompetanser og ansattmatrisen.
Fullt navn, forkortelse, farge, planmarkering og krav om sammenhengende dekning
kan overføres til PRP. Salsy og PRP kan importere/eksportere kompetanse som JSON;
ansatte kobles med samme ansatt-ID. [Veiledning](COMPETENCIES.md).

## Salsy Kasse – tidlig testutgave

Separat Android-/Linux-app med servertilkobling og frakoblet demo, store
vareknapper, søk, handlekurv, parkert kvittering, ordrehenting og A4/58/80 mm
PDF-utskrift. Android er tilpasset nettbrett og kasseskjermer på 10 tommer eller
mer. **Kun testing: ingen reelle betalinger, lagerendringer, fakturaer eller
regnskapsposter.** Kortterminal og øvrige krav før virkelig kassebruk gjenstår.
Les [testveiledningen](SALSY_KASSE.md).

## Nedlasting og oppgradering

| Program | Versjon | Plattform |
| --- | --- | --- |
| Salsy Server | 1.2.5 | Debian 13 amd64 |
| Salsy Server ARM64 | 1.2.5 | Debian 13 arm64 / 64-bits Raspberry Pi OS (trixie) |
| Salsy PC-klient | 1.2.5 | Debian 13 amd64 |
| Salsy PRP, frittstående | 0.2.28 | Debian 13 amd64 |
| Salsy Android | 1.0.18 | Android 7+, arm64 eller x86_64 |
| Salsy Warehouse Android | 1.0.5 | Android 7+, arm64 eller x86_64 |
| Salsy Kasse – test | 0.1.3 | Debian 13, Python 3.13 |
| Salsy Kasse Android – test | 0.1.3 | Android 7+, arm64 eller x86_64 |
| Salsy Status | 0.1.3 | Android 8+, uten særskilt CPU-krav |

Ta sikkerhetskopi før oppgradering. Installer ny server- og PC-DEB over eksisterende
pakke med `sudo apt install ./FILNAVN.deb`, start serveren på nytt og last
nettklientene på nytt. Oppdater Android med den nye signerte APK-filen.
Samme offisielle Android-signatur beholdes. Eldre debug/test-apper kan kreve
avinstallasjon; ta da vare på tilkoblingsinformasjonen først.

Debian-pakkene krever Debian 13 og Python 3.13. Kontroller arkitektur med
`dpkg --print-architecture`: velg amd64 eller arm64 for serveren. ARM64 krever
64-bits OS; 32-bits ARM/armhf og Debian 12 støttes ikke av disse pakkene.
PC og PRP er amd64. Begge serverarkitekturer har samme funksjoner og nettklienter.
Kasse Linux er en arkitekturuavhengig tilleggspakke; se dens veiledning om avhengigheter.

Server og PC-klient sjekker GitHub ved oppstart og daglig. Manuell sjekk finnes
under Oppdateringer i serveren og Innstillinger i PC/PC-nett. Oppdateringer
installeres ikke automatisk. `release.json` har direkte nedlastingslenker,
versjoner, SHA-256 og Android-signatur. `SHA256SUMS` dekker utgivelsesfilene.
Privat Hosting Manager følger serverversjonen, men publiseres ikke her.

## Reise, tariff, PRP og regnskap

Reise og Utlegg fra 0.85-serien beholdes: kvitteringer før reiseregning, egne
utlegg, attestering, statlige eller uttrykkelig valgte bedriftsdiettsatser,
tilpasning av store kvitteringsbilder og kopiering av overnattingssted.
Automatiske reisesatser er avgrenset til vanlige innenlandsreiser i Norge i
2026 inntil 28 døgn. Andre land/år og særtilfeller krever separat behandling.
Se [reiseveiledningen](TRAVEL_EXPENSES.md).

**Flyoverenskomsten og Luftfartsoverenskomsten (HK) er fortsatt ufullstendige.**
Kontroller kilder, personkrets, lokale valg og gjenstående dekning før bruk.
En kontrollert enkeltregel gjør ikke hele avtalen fullstendig. Salsy og PRP
kan fortsatt brukes uten tariffavtale. Se [tariffmaler](TARIFFMALER.md),
[luftfartsstatus](AIRLINE_TARIFF_REVIEW.md),
[beregningsstatus](TARIFF_CALCULATIONS_STATUS.md) og [PRP-veiledning](SALSY_PRP.md).
Genererte planer kan ha udekket behov og krever gjennomgang. Regnskap er
fortsatt i kontrollmodus; komplett årsregnskap, skattemelding og direkte
myndighetsinnsending er ikke implementert. Betalinger og myndighetsinnsending
skjer fortsatt manuelt.

## Salsy dependency fix

Last ned [Salsy-dependency-fix.sh](https://github.com/isaksen20/salsy-releases/releases/latest/download/Salsy-dependency-fix.sh)
og kjør `sh Salsy-dependency-fix.sh --install` fra nedlastingsmappen.
Hjelpefilen ber om Linux-administratorpassord, oppdaterer APT-pakkelisten og
installerer systemavhengigheter på Debian 13 amd64/arm64. Den kan reparere
manglende pakkeavhengigheter uten at APT får fjerne pakker. Uten sudo brukes
su og root-passord. Passord lagres ikke. Den installerer ikke Salsy eller pip-
pakker og endrer ikke bedriftsdata, porter, proxykonfigurasjon eller APT-kilder.
Vanlige Debian-installasjonsskript kan starte tjenester. Python-biblioteker og
Caddy følger med serverpakken. `--check` kontrollerer uten endringer eller passord.
Les [hele veiledningen](DEPENDENCY_FIX.md).

## English

Salsy includes server monitoring and IT accounts as described above. Earlier
mini-task improvements remain: assigned mini tasks are sorted chronologically, including
live assignment refresh, with tasks without a start time last. Native PC,
desktop web and mobile use the same corrected server order.

Salsy 0.95.0 introduced dated vacation payment policies and reviewed annual vacation
settlements, with separate holiday pay and salary deductions. Accountants can
be authorized to edit pay rates, pay tables, tax cards, supplements, contracts
and vacation settlements without general HR access. Existing explicit permission
lists are preserved. When invoicing is enabled, accountants can view and export
all invoices, irrespective of date. Native PC and desktop web share the same
server validation and calculations. [Guide](VACATION_FINANCE.md).

The staff tools from the previously local 0.94.0 build are included: mini tasks,
clock logs with reviewed payroll deductions, vacation overview, audited timebank
corrections and daily OnCall selection. Android 1.0.18 is included.
[Staff tools guide](STAFF_TOOLS.md).

Earlier versions added course assignment removal and `.ksa` course exchange in
native PC and PC web. Removal blocks access while retaining historical attempts
and results. Export contains the latest saved draft, images, exam/answer key
and settings, without learner records. Import creates a new unpublished draft
for review and manual publication/assignment. Files are not encrypted; share
only with course administrators. Limits: 40 MiB per file, 24 MiB total images.

Course display improvements from 0.89.1 remain available in native PC, PC web and mobile web,
with full-screen viewing and image zoom/pan. Android 1.0.18 adds larger
course images and full-screen pinch zoom. Managers set the final-exam attempt
limit, defaulting to **two attempts**. After all attempts fail, learners must
contact their manager; the server blocks self-reset. Managers with course
access may grant a new round while retaining attempt/reset history. Older
course versions default to two and count earlier completed attempts.

PPTX import from 0.89.0 remains available in native PC and PC web. Slides become static
images in a new course draft, with an optional exam added afterwards. Conversion
runs in a network-isolated sandbox. Bundled Norwegian/English illustrated
introductions are assigned automatically when courses are enabled: nine content
slides for managers/admins and six for employees on mobile. Neither introduction
has an exam. Android 1.0.18 and mobile web support course completion.
See the [course guide](COURSES.md) for limits and dependencies.

Resource management is available in native PC and PC web. Allocate dated,
fixed-time tasks with competency requirements and priorities by dragging between
employees. Outside a shift, cancel or explicitly extend the shift automatically
or with manually entered times. Shift changes and assignment commit atomically
using shared calendar checks. Employees see only their own tasks in native PC,
PC web, mobile web and Android 1.0.18. A reusable task library will follow.

The Competencies module and PRP 0.2.28 share stable competency and employee IDs,
with employee matrices, colours, plan markers and JSON exchange.
Salsy Kasse 0.1.3 is an early Android/Linux test edition with an offline demo,
tablet-friendly checkout, parked receipts, order retrieval and receipt PDFs.
**It does not perform real payments or alter stock, invoices or accounting.**
Terminal integration and production register requirements remain outstanding.

Back up, upgrade server/PC, restart/reload web clients and update Android.
Native/browser workflows, packaged public/private server flows and ARM64 under
QEMU were tested with synthetic data. No physical Android/iPhone/ARM device or
real systemd boot was tested for this release. Office conversion was tested on
AMD64; the ARM64 Office converter has not been tested. Both aviation agreements remain
incomplete. Source code and private hosting installers are not published.

Leder/admin med brukeradministrasjon kan opprette regnskapsførerkontoer uten Økonomisk ansvar. Avdelingsgrenser og øvrige administratorrettigheter beholdes.


