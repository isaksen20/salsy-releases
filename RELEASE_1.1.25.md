# Salsy 1.1.25 – arbeidsordre med reservasjon og pris

- Varer på åpne arbeidsordre reserveres når fristen er under 10 arbeidsdager unna. Dagens og forfalte ordre er med; helger og norske helligdager utelates. Ordre uten frist reserverer ikke. Datoendringen krever ingen nattjobb.
- Delvis beholdning reserveres uten dobbeltelling; manglende varer viser «Må bestilles». Aksepterte nettordre prioriteres først. Andre uttak og nettbutikken respekterer arbeidsordrereservasjoner.
- Egen pris eks. MVA og MVA-sats for utførelse. Serveren summerer utførelse og varer; varelinjer beholder salgsprisen fra innlegging. Innkjøpskost brukes ikke til kundebeløpet.
- Fullføring trekker materialene fra aktive lagerhyller og lagrer uttakslogg. Manglende materialer stopper hele operasjonen. Gjentatte trykk gir ikke dobbelt lageruttak eller dobbelt e-postgrunnlag.
- Ekstern ordrefakturering sender automatisk ferdig arbeidsordre gjennom bedriftens eksisterende SMTP-oppsett. Ordredetaljer, egne felt, kunde/kontakt, utført arbeid, varepriser, MVA, total og uttakslogg følger med. Lagret grunnlag og sendestatus vises på fullførte ordre; ukjent leveringsutfall krever avklaring før ny sending.
- Uferdig e-postoppsett stopper fullføringen før lagerendring. Internt fakturaoppsett lager ikke en automatisk faktura for arbeidsordren. Eldre fullførte arbeidsordre behandles ikke på nytt automatisk.
- Server og PC **1.1.25**, Salsy Android **1.0.11**. Warehouse **0.11.14**, PRP, Kasse og Status videreføres. Privat serveradministrasjon bygges separat og publiseres ikke.

Oppdater server/PC og Salsy Android, og last nettklientene på nytt. Ingen ny
Caddyfile kreves. Se [Arbeidsordre](WORK_ORDERS.md) og
[SMTP-oppsett](WAREHOUSE_ORDER_BILLING.md).

Testet med syntetiske data i API, PC-klient, PC-nett og mobilnett, samt Androids
JVM-testmiljø. Fysisk Android-/ARM-enhet og faktisk systemd-omstart er ikke testet.

English: Work-order stock reservations within fewer than ten working days,
execution pricing with explicit VAT, atomic material deductions and immutable
financial snapshots. Completed work orders use the existing external-order SMTP
configuration, durable queue and duplicate protection. Missing stock or SMTP
configuration blocks completion without partial changes. Server/desktop 1.1.25,
Salsy Android 1.0.11; Warehouse 0.11.14 is retained.
