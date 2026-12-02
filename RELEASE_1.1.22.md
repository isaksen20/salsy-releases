# Salsy 1.1.22 – lageruttak, direktekunder og ordrefakturering

- Uttak til bedriftens eget bruk reduserer beholdningen og loggfører vare, hylle, antall, bruksformål og bruker uten salg eller faktura. Reservasjoner for nettordre er beskyttet.
- Direkteordre kan ha en registrert kunde eller en ordrebundet direktekunde med bare navn. Adresse og andre kundedetaljer er valgfrie. Pris og MVA beholdes på varelinjene.
- Ny knapp **Innstillinger for ordrefakturering** i lageret. Velg fakturering i Salsy eller SMTP-sending fra serveren til en fast e-postadresse. Når fakturamodulen er deaktivert, kreves konfigurert SMTP-konto og mottaker før ordre fullføres.
- Automatisk e-post ved ferdigpakking/fullføring: kundeopplysninger, datoer og tidspunkt, pakker, merknader, varer, antall, priser, MVA og totalsum. Emne: **Salsy ordre (ordrenummer)**.
- Nettordre merkes **FORHÅNDSBETALT MED VIPPS**. Beløpet står i mindre skrift rett over den store merkingen i HTML-e-posten. Betalingsreferanse og nettbutikkens ordrenummer følger med. Salsy verifiserer ikke betalingen hos Vipps. Ordren skal ikke faktureres på nytt.
- Kryptert lagring av SMTP-passord, verifisert STARTTLS/587 eller TLS/465, separat oppsett per avdeling og sendekø med uforanderlig ordregrunnlag. Ukjent utfall krever dokumentert avklaring før ny sending. SMTP-aksept bekrefter ikke endelig levering.
- PC, PC-nett, lager-nett og Warehouse Android bruker de samme API- og lagerreglene. Warehouse-nett har også tydelige tilgjengelighetsetiketter på valgfelt.
- Server/PC **1.1.22**, Warehouse Android **0.11.12**. Privat serverutgave følger felles server og bygges separat; den publiseres ikke offentlig. Salsy Android **1.0.9**, PRP, Kasse og Status videreføres.

Oppdater server og PC, last nettklientene på nytt og oppdater Warehouse Android.
SMTP-kontoen må støtte pålogging; e-postleverandøren kan kreve app-passord.
OAuth-basert e-postpålogging og automatisk innsending til eksterne faktura-API-er
inngår ikke. Ordregrunnlaget sendes til mottakeren for behandling i valgt tjeneste.
Se **WAREHOUSE_ORDER_BILLING.md** for oppsett og sendestatus.

Kontrollert med syntetiske bedriftsdata og simulerte SMTP-svar. Ingen ekte
kundemeldinger er sendt under testing. Fysiske Android-/ARM-enheter og reell
systemd-omstart er ikke testet.

English: Company-use inventory withdrawals, order-only quick customers and
server-side SMTP order summaries with frozen customer, price, tax and packing
snapshots. Per-department mail settings, verified TLS and durable send-state
tracking avoid silent duplicates. Prepaid Vipps webshop orders display a smaller
total above the prominent prepaid label and remain blocked from repeat invoicing.
Requires server/desktop 1.1.22 and Warehouse Android 0.11.12. No OAuth mail login
or external invoicing API integration; SMTP account access must be enabled by
the provider. Tests use synthetic data and mocked SMTP, with no real customer mail.
