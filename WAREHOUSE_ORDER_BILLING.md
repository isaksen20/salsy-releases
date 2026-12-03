# Lager: eget bruk, direktekunder og ordrefakturering

Salsy server og PC 1.1.25, Warehouse Android 0.11.14, Salsy Android 1.0.11. Funksjonene bruker samme
server-API i PC, PC-nett, lager-nett og Warehouse Android. 
## Uttak til bedriftens eget bruk

Velg vare og hylle i Warehouse og trykk **Ta ut til eget bruk**. Oppgi antall
og **Bruksformål**. I PC/PC-nett finnes handlingen under Lager → Beholdning.
Lager-nett har også et valg i menyen. Beholdningen reduseres straks; lagerloggen
beholder dato, tidspunkt, vare, hylle, antall, årsak og bruker. Dette er ikke et
salg og oppretter ingen kunde, ordre eller faktura. Ingen regnskapspostering
eller MVA-beregning foretas automatisk for eget bruk. Varer kan ikke tas fra
beholdning som allerede trengs for reserverte nettordre eller arbeidsordre.

## Direktekunde

**Ny direkteordre → Direktekunde** trenger bare navn. Valgfrie kundeopplysninger
kan fylles inn før ordren fullføres: adresse, postnummer, sted, land, e-post,
telefon, organisasjonsnummer og referanse. Kunden gjelder bare den aktuelle
ordren. Velg **Registrert kunde** for en eksisterende kunde. Legg varer fra
riktig hylle i ordren og trykk **Fullfør direkteordre**.

Direkteordre trekker lageret når de fullføres. Pris og MVA lagres på varelinjene
på dette tidspunktet. Et senere prisskifte endrer ikke det sendte ordregrunnlaget.
Hvis en direktekunde skal faktureres i Salsy, må en fullstendig registrert kunde
velges i fakturaflyten. Et kundenavn alene erstatter ikke nødvendige fakturadata.

## Innstillinger for ordrefakturering

Leder med **Administrere lager** åpner **Innstillinger for ordrefakturering**
øverst i lagerfanen eller fra innstillingene i Warehouse. Oppsettet gjelder
valgt avdeling. Andre avdelinger har egne kontoer og mottakere.

Velg **Fakturer i Salsy** når fakturamodulen er aktivert, eller **Send ordregrunnlag
på e-post** for en ekstern fakturatjeneste. Når Salsy-fakturering er deaktivert,
kreves et komplett e-postoppsett før en direkteordre fullføres eller siste vare
pakkes i en ordre. Uferdig oppsett stopper den siste operasjonen uten å trekke
varene. Uttak til eget bruk krever ikke fakturering.

Fyll inn SMTP-server, kryptering, brukernavn, passord/app-passord, avsender og
mottaker. STARTTLS bruker port 587; TLS bruker port 465. Serverens sertifikat
kontrolleres før påloggingsdata sendes. Kontoen må støtte SMTP-pålogging;
leverandøren kan kreve app-passord eller at SMTP aktiveres. OAuth-basert
Microsoft-/Google-pålogging er ikke inkludert. Oppsettet ligger kryptert på
Salsy-serveren, ikke i telefonens e-postapp. Lagret passord returneres aldri til
klientene. Tomt passord beholder det eksisterende; ved bytte av SMTP-server
eller brukernavn må passordet oppgis på nytt.

Trykk **Lagre**, deretter **Send test-e-post**. Testen går til den konfigurerte
mottakeren. Senderkonto og mottaker kan være forskjellige adresser.

## Automatisk e-post og sendestatus

Med e-post som valgt arbeidsflyt legges ferdigpakkede ordre og fullførte
direkteordre i en varig sendekø og sendes fra Salsy-serveren. Meldingen har emnet
**Salsy ordre (ordrenummer)**, for eksempel **Salsy ordre 1001**. Den inneholder
alle registrerte kundeopplysninger, ordrereferanser og merknader, opprettelses-
og pakketidspunkt, pakker, pakkelogg, varenummer, varenavn, antall, enhet,
enhetspris, linjesummer, MVA per sats og totalsum i NOK.

**Nettordre:** E-posten merkes tydelig **FORHÅNDSBETALT MED VIPPS** og **SKAL IKKE
FAKTURERES PÅ NYTT**. Totalbeløpet står i mindre skrift rett over den store
Vipps-merkingen i HTML-utgaven. Betalingsreferanse, nettbutikkens ordrenummer og
rapportert betalt beløp følger med. Betalingen er rapportert av nettbutikken;
Salsy verifiserer ikke Vipps-betalingen. Eksisterende sperre mot dobbeltfakturering
beholdes. Slike meldinger dokumenterer betaling og pakking for den eksterne tjenesten.

Åpne **Ordregrunnlag / e-post** på en ferdig ordre for innhold og sendestatus.
**Akseptert av e-postserveren** betyr at SMTP-serveren har akseptert meldingen,
ikke en bekreftelse på at mottakeren har lest den. Gjentatt trykk sender ikke
meldingen på nytt når den allerede er akseptert. Sikker avvisning kan forsøkes
igjen etter retting; vent minst 30 sekunder mellom forsøk.

Ved nettbrudd under innsending kan utfallet være ukjent. Da må leder kontrollere
hos mottaker/sender før **Avklar ukjent sending** brukes med en begrunnelse.
Et avbrudd mens sending pågår behandles på samme måte; avklaring kan tidligst
gjøres etter to minutter. Deretter kan sending forsøkes igjen manuelt. En kølagt
eller feilet melding kan også sendes manuelt fra ordregrunnlaget etter omstart;
ukjente sendinger forsøkes aldri automatisk på nytt.

Ekstern ordrefakturering lager et fakturagrunnlag. Den oppretter eller sender
ikke automatisk en faktura i den eksterne tjenesten, og erstatter ikke en
integrasjon mot tjenestens API. Hentebeskjeder til kjøper fra nettordre bruker
fortsatt den separate e-post-/SMS-utkastfunksjonen.

## English

Company-use withdrawals reduce the selected shelf and record the purpose and
operator without creating a sale. Quick customers need only a name and belong
only to their direct order. Per-department order invoicing settings select Salsy
invoicing or SMTP delivery to a fixed recipient. Completed order summaries retain
customer, price, tax and packing snapshots. SMTP credentials remain in the encrypted
server vault; verified STARTTLS/587 or TLS/465 is required. Prepaid webshop orders
show a smaller total immediately above a prominent **PREPAID WITH VIPPS** label
(the actual order email currently uses Norwegian labels). No new invoice is created.
The store reports the payment; Salsy does not independently verify Vipps.
Unknown transmission outcomes require a manager's documented resolution before
retrying. SMTP acceptance is not proof of final delivery. OAuth mail login and
external invoicing API submission are not included.

## Ordre i retur (1.1.23 / Warehouse 0.11.13)

Åpne en ferdigpakket eller levert ordre og velg **Retur av ordre**. Direkteordre
finnes under **Tidligere direkteordrer**. Dette er tilgjengelig i PC, PC-nett,
lager-nett og Warehouse Android. Velg varelinjer, antall og returhylle; bruk
**Velg alle gjenværende** for helretur. Oppgi årsak og kryss av for **Jeg bekrefter
at returvarene er lagt tilbake på valgt hylle**. Først når **Registrer retur**
lykkes, økes beholdningen på disse hyllene. Uten bekreftelse registreres ingenting.
Også varer som er deaktivert for salg, kan returneres til en aktiv hylle.

Delreturer bevarer gjenstående antall. Salsy sperrer for å returnere mer enn det
som er pakket/solgt, og beskytter mot dobbel registrering ved gjentatt innsending.
Returloggen beholder ordre, dato, bruker, varer, antall, hyller, årsak og beløp
inkludert MVA. Ordre merkes **Delvis returnert** eller **Returnert**. Opprinnelige
varelinjer og sendte e-postgrunnlag beholdes som historikk. Upakkede nettordre
avbrytes med den eksisterende **Avbryt nettordre**-funksjonen.

Retur er ikke en tilbakebetaling. Ufakturerte mengder reduseres med returantallet.
Allerede utstedte fakturaer endres ikke: kreditnota og eventuell tilbakebetaling
må behandles separat. Ved delretur av en allerede fakturert ordre kan dagens
fulle kreditnota brukes sammen med en ny faktura for det kunden beholder;
kontroller også øvrige linjer på fakturaen. Nettordre med Vipps må refunderes
hos betalings-/nettbutikkleverandøren. Eksterne fakturagrunnlag må korrigeres i
den eksterne tjenesten. Det sendes ikke automatisk en reture-post.

Leder med lager- eller fakturatilgang kan bekrefte økonomisk oppfølging med en
referanse til kreditnota/tilbakebetaling eller en begrunnelse for at betaling
ikke var nødvendig. Dette er en dokumentert manuell bekreftelse, ikke en
bankbekreftelse. Returbeløp følger utstedt faktura når den finnes, ellers lagret
ordrepris. Eldre linjer uten prisgrunnlag bruker dagens pris som anslag og må
kontrolleres før oppgjør. Originale fakturaer, lagerbevegelser og returhistorikk
beholdes. Ingen penger flyttes automatisk.

English: Open a completed order or direct-order history and choose **Order
return**. Select quantities and destination shelves, enter a reason and explicitly
confirm that the goods have physically been placed back on the shelf. Successful
registration restores stock atomically, limits cumulative return quantities and
keeps immutable return records. Unbilled invoice quantities are reduced; issued
invoices and sent order emails remain unchanged. Credit notes, external service
corrections and payment refunds are separate manual tasks. A manager records a
follow-up reference; this does not verify a bank refund. No return email is sent
automatically. Desktop, desktop web, warehouse web and Android share one API.


## Arbeidsordre fra 1.1.25

Fullførte arbeidsordre bruker samme SMTP-oppsett og sikre sendekø når ekstern
ordrefakturering er valgt eller fakturamodulen er deaktivert. Meldingen heter
**Salsy arbeidsordre (nummer)** og har også utførelsespris, MVA, varepriser,
ordredetaljer, egne felt og lageruttak. Fullføring krever komplett SMTP-oppsett
og full lagerdekning. Se [Arbeidsordre](WORK_ORDERS.md) for reservasjoner,
automatisk materialuttak og håndtering av sendefeil.
