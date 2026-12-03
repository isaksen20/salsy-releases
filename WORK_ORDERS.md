# Arbeidsordre – reservasjon, priser og fullføring

Salsy server/PC 1.1.26 og Salsy Android 1.0.12 bruker samme arbeidsordre-API som
PC-nett og mobilnett. Lager må aktiveres for materialer. Modulen Arbeidsordre
aktiveres i Innstillinger; leder styrer påkrevde felt og tilleggsfelt.

## Varer og utførelsespris

Legg til varer og antall i Ny/Rediger arbeidsordre. Manglende beholdning hindrer
ikke opprettelse: **Må bestilles** vises. Sett **Pris for utførelse** og
**MVA på utførelse (%)**; standard er 0 NOK og 25 %. Kryss av **Prisen for
utførelse er inkl. MVA** for å oppgi et beløp inkludert MVA. Uten avkrysning
er prisen eks. MVA, som tidligere. Serveren beregner avgiften og nettobeløpet;
for eksempel gir 625 kroner inkl. 25 % MVA 500 kroner netto og 125 kroner MVA.
Valget beholdes ved senere redigering. Velg korrekt avgift.
Varene bruker salgspris eks. MVA og varens MVA-sats, aldri netto innkjøpskost.
Varepris/sats lagres når varen legges til og beholdes ved senere mengdeendring.
Åpne ordren for å se varepriser, reservasjon og samlet beløp eks./inkl. MVA.

## Når reserveres lageret?

Åpne arbeidsordre med **under 10 arbeidsdager til fristen** reserverer tilgjengelig
beholdning. Mandag–fredag teller, norske helligdager teller ikke. I dag utelates;
fristdagen teller dersom det er en arbeidsdag. Nøyaktig ti dager gir ingen
reservasjon. Dagens og forfalte åpne ordre reserverer fortsatt. Uten frist blir
varene ikke reservert. Datoendringen virker uten nattjobb eller manuell lagring.

Aksepterte nettordre prioriteres først; arbeidsordre prioriteres etter frist,
opprettelsestid og ID. Delvis beholdning reserveres bare én gang og manglende
varer merkes. En ordre ser sin egen reservasjon som tilgjengelig. Andre salg,
uttak og nettbutikk-API ser redusert disponibel beholdning. Andre lageruttak kan
ikke ta reserverte varer. Flytting av varer mellom hyller endrer ikke totalen.
Endret frist eller fjernede varelinjer kan frigjøre reservasjonen.

## Fullføring og automatisk lageruttak

**Lageruttak ved fullføring** viser automatisk fordeling mellom aktive plasseringer
og hyller, sortert etter plasserings- og hyllenavn. Kontroller fysisk uttak mot
listen. Ved **Fullfør arbeidsordre** valideres alle varer på nytt; alle uttak,
fullføring og eventuell e-postjobb lagres samlet. Manglende varer, sperrede
reservasjoner eller utilgjengelige hyller stopper operasjonen uten delvis uttak.
Ikke registrer samme uttak manuelt i tillegg. Gjentatt innsending gir ikke dobbelt
uttak. Lagerbevegelser lagrer arbeidsordre, bruker, tidspunkt og hylle.

Fullførte ordre kan ikke redigeres. Lagret kunde-/ordrebilde, priser, MVA, summer,
ansattnavn og uttakslogg endres ikke av senere endringer. Tidligere fullførte
arbeidsordre får ikke et nytt lageruttak eller en automatisk e-post ved oppgradering.

## E-post til ekstern fakturering

Lager → **Innstillinger for ordrefakturering** har avdelingsvis SMTP-oppsett,
avsender og fast mottaker. Når fakturering er deaktivert eller e-postmodus er
valgt, må dette være komplett før arbeidsordren fullføres. Meldingen inneholder
kunde/kontakt, beskrivelse, utstyr, arbeidssted, referanse, frist, prioritet,
tildelte ansatte, tilleggsfelt, utført arbeid, vare-/utførelsespris, MVA og total,
samt hvem som fullførte og lageruttakene. Emne: **Salsy arbeidsordre (nummer)**.
Dette er et fakturagrunnlag, ikke en faktura. Intern Salsy-fakturering oppretter
ikke automatisk faktura eller e-post for arbeidsordren.

**Ordregrunnlag / e-post** viser lagret grunnlag og sendestatus. Ventende eller
feilet sending kan prøves på nytt etter minst 30 sekunder. Ved ukjent SMTP-utfall
må leder med arbeidsordreadministrasjon kontrollere at mottakeren ikke har fått
meldingen, begrunne **Avklar ukjent sending**, og deretter sende igjen. En sending
som pågår må være minst 120 sekunder gammel før den avklares. Godtatt av SMTP
betyr ikke garantert levering. Eldre fullførte ordre uten lagret prisgrunnlag
må følges opp manuelt; de sendes ikke fra denne nye flyten.

English: Shared deadline-based stock reservations, server-calculated execution
and material sale prices, explicit VAT, and atomic material consumption. All
open work orders with fewer than ten Monday–Friday non-holiday working days to
the deadline participate; missing deadlines do not reserve. Existing webshop
commitments take precedence. Completed orders retain immutable financial and
material snapshots. External invoicing reuses encrypted SMTP settings, a durable
queue, fixed recipient and duplicate-safe delivery handling. Existing completed
orders are not retrospectively consumed or sent. No automatic invoice creation,
payment processing or purchase ordering is included.
