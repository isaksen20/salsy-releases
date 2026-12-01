# Salsy lager-API – nettbutikk og klikk og hent

API-versjon 1. Første utgave støtter Vipps-betalte nettordre som hentes lokalt.
API-et er et server-til-server-grensesnitt. Nettbutikkens backend gjør kallene;
API-nøkkelen skal aldri legges i JavaScript på den offentlige nettsiden.

## Klargjøring

1. Aktiver Lager i Salsy Innstillinger.
2. Opprett varer og beholdning på lagerhyller. Varenummeret er et positivt heltall
   og må være identisk i Salsy og nettbutikken. SKU med bokstaver støttes ikke nå.
3. Åpne Lager → Ordre / Ordre og pakking → Nettbutikk-API i PC eller PC-nettklienten.
   En bruker med «Administrere lager» kan opprette og tilbakekalle nøkler.
4. Gi integrasjonen navn og opprett en nøkkel. Kopier den straks; den vises én gang.
   Nøkkelen gjelder bare valgt avdeling og har ingen vanlig Salsy-innlogging.
5. Bruk HTTPS med gyldig sertifikat. Ikke send nøkkel, klientkode eller passord i URL.
   Nettbutikken trenger ikke ansattbrukernes passord eller klientkode.

Nøkkelen er kryptert i Salsy-datafilen som en kontrollhash, ikke lagret lesbart.
Den blir ugyldig hvis eier deaktiveres, får tvunget passordbytte, mister
lagertilgang/avdelingstilgang eller bytter passord. En leder kan rotere nøkkelen
på samme integrasjons-ID med POST `/api/v1/warehouse/store-keys/{id}/rotate`.
Rotering ugyldiggjør gammel nøkkel og bevarer ordrenumrenes duplikatkontroll.
Opprettelse av en helt ny integrasjon gir et eget ordrenummerområde.
Nøkler kan tilbakekalles med DELETE `/api/v1/warehouse/store-keys/{id}`.
Disse administrasjonskallene krever vanlig Salsy-innlogging, ikke butikknøkkelen.

## Eksporter ferdig API-oppsett til Codex (TXT)

I Nettbutikk-API-vinduet velger du «Eksporter API-oppsett (TXT)». Skriv navn på
nettbutikken og kontroller HTTPS-serveradressen. Adressen er forhåndsutfylt fra
forbindelsen som brukes i PC-programmet eller nettleseren. Bytt til den offentlige
adressen hvis nettbutikken skal koble til fra utsiden av bedriftens nettverk.

Eksporten oppretter en **ny, separat API-nøkkel** og laster ned en privat TXT-fil
med faktisk adresse, nøkkel, integrasjons-ID, avdeling, endepunkter, ordremal og
full dokumentasjon. Den inneholder også et konkret oppdrag til Codex om å koble
nettbutikken til lageret, holde nøkkelen på backend, kontrollere Vipps-betaling og
håndtere lagerkonflikter og ny sending etter nettverksfeil. Gi filen til Codex
sammen med prosjektet/nettstedet som skal kobles til.

Eksisterende nøkler endres ikke. En tidligere nøkkel kan ikke hentes frem som
lesbar tekst; Salsy lagrer bare kontrollhashen. TXT-filen inneholder en aktiv
hemmelighet og skal ikke legges i offentlig Git eller frontend. Ved mistet eller
feilsendt fil tilbakekalles nøkkelen i Nettbutikk-API. Ordremalens kundedata og
betalingsreferanse er eksempler og må erstattes med faktiske, verifiserte kjøp.
Ingen fiktiv ordre blir sendt når filen eksporteres.

## Adresser og autentisering

Grunnadresse: `https://din-server/api/v1/warehouse-api/v1`

Alle butikkall krever:

```http
Authorization: Bearer salsy_store_DIN_HEMMELIGE_NOKKEL
Content-Type: application/json
```

Ingen CORS-tilgang til en nettbutikk er nødvendig: kall API-et fra backend.
`X-Salsy-Department` kan ikke overstyre nøkkelens avdeling.
Maks 120 kall per minutt per nøkkel. Maks forespørselskropp 256 KiB og 200
varelinjer. Ikke send kortinformasjon, personnummer eller unødvendige persondata.

## Lagerstatus

GET `/products?offset=0&limit=100` (limit 1–200).

```json
{
  "total": 1,
  "items": [{
    "product_number": 1001,
    "name": "Eksempelvare",
    "unit": "stk",
    "stock_quantity": "6",
    "reserved_quantity": "2",
    "available_quantity": "4",
    "in_stock": true
  }],
  "as_of": "2026-12-01T12:00:00+00:00"
}
```

Bruk **available_quantity**, ikke fysisk stock_quantity, på nettsiden.
Vis eksempelvis «4 på lager» eller «Tomt på lager». Desimaltall sendes som
strenger; mengder kan ha fire desimaler. Aktive, ikke-slettede varer returneres.
En side om gangen er et øyeblikksbilde. Lagerstatus kan endres mens kunden handler.
Hent status på nytt før bestilling og håndter 409 uten å opprette en ny betaling.
Det finnes ingen webhook eller egen forhåndsreservasjon før betaling i denne utgaven.

## Send nettordre som JSON-fil

Nettbutikken genererer et stabilt ordrenummer. JSON-filen sendes som selve
forespørselskroppen, **ikke** multipart eller et vedlegg med filsti.
POST `/orders`. Filformatets maskinlesbare JSON Schema hentes fra GET `/schema`.

```json
{
  "order_number": "NETT-2026-0001",
  "customer": {
    "name": "Eksempelkunde",
    "email": "kunde@example.no",
    "phone": "+4799999999",
    "address": "Eksempelveien 1",
    "postal_code": "0001",
    "city": "Eksempelby"
  },
  "payment_method": "vipps",
  "payment_status": "paid",
  "payment_reference": "nettbutikkens-vipps-referanse",
  "fulfillment": "pickup",
  "currency": "NOK",
  "total_paid": "250.00",
  "lines": [{
    "product_number": 1001,
    "quantity": "2",
    "unit_price_including_vat": "125.00",
    "vat_rate": "25"
  }],
  "note": "Hentes i butikk"
}
```

Kunden må ha navn og minst e-post eller telefon. Hver vare skal bare forekomme
én gang; samle mengdene på én linje. Pris er faktisk pris per enhet inkludert MVA.
Beløp og prosenter kan ha to desimaler. total_paid må stemme med summen av
varelinjene (hver linje avrundet til to desimaler, halv opp). Frakt er ikke støttet.
Salsy kontrollerer ikke betaling mot Vipps: «paid» er nettbutikkens opplysning.
Nettbutikkens backend må kontrollere fullført betaling mot Vipps før filen sendes.
Tilpasset rabatt skal gjenspeiles i linjeprisene. Ingen automatisk bokføring,
Vipps-oppgjør eller kvitteringsutsendelse utføres av dette API-et.

Eksempel fra backend/sikker terminal (nøkkelen ligger i miljøvariabel):

```sh
curl --fail-with-body \
  -H "Authorization: Bearer $SALSY_STORE_TOKEN" \
  -H "Content-Type: application/json" \
  --data-binary @nettordre.json \
  https://din-server/api/v1/warehouse-api/v1/orders
```

Svar ved første akseptering (HTTP 200):

```json
{
  "id": "salsys-interne-id",
  "order_number": "NETT-2026-0001",
  "salsy_order_number": 1001,
  "status": "open",
  "payment_verification": "reported_by_store",
  "lines": [{"product_number": 1001, "quantity": "2", "packed_quantity": "0"}],
  "updated_at": "2026-12-01T12:00:00+00:00",
  "replayed": false
}
```

Alle linjer valideres før lagring. Ukjente/inaktive varer gir 422; utilstrekkelig
disponibelt lager gir 409. Ingen delordre eller delreservasjon opprettes ved feil.
En eventuell betaling som allerede er utført, må håndteres i nettbutikken.

Salsy lagrer en ordrebundet kundekopi, **ikke** en permanent kundekonto.
Personopplysningene er kun til denne ordren, men slettes ikke automatisk ved
henting. Bedriften må følge egne dokumentasjons- og personvernrutiner.

## Retry, rekkefølge og pakking

Ved timeout: send nøyaktig samme JSON med samme ordrenummer på nytt. Samme
integrasjon og nummer gir samme ordre og `replayed: true`. Endret innhold gir
409. Ikke bytt ordrenummer for å omgå konflikt. Ved nøkkelbytte bruk rotasjon
på samme integrasjon, ikke en ny integrasjon.

Aksepterte ordre reserverer restmengden atomisk. Lageruttak i andre moduler kan
ikke redusere beholdningen under reserverte nettordremengder. Pakk via vanlige
Lager → Ordre og pakking i PC/nett, Salsy Lager på Android eller lagernettappen.
Ved pakking trekkes hyllens fysiske beholdning og tilsvarende reservasjon frigjøres
samtidig. Slik blir ikke varen trukket to ganger. Nettordre faktureres ikke på nytt.

GET `/orders/NETT-2026-0001` gir status og pakket mengde; ingen kundedata returneres.
Status: `open`, `packing`, `packed`, `delivered` eller `cancelled`.
Nøkkelen kan bare lese ordre fra sin egen integrasjon.

Etter pakking velger operatøren «Send hentebeskjed på e-post» eller «… på SMS».
Et ferdig utkast åpnes i enhetens meldingsprogram og må sendes der. Salsy
bekrefter ikke levering og sender ikke automatisk SMS/e-post via leverandør.
Desktop uten SMS-program kan bruke e-post; mobil kan åpne SMS-appen.
«Registrer levert» betyr at kunden har hentet ordren.

Leder kan avbryte en nettordre som ikke har noen registrerte plukk. Reservasjonen
frigjøres, ordrehistorikken beholdes. Refusjon må håndteres separat i nettbutikken.
En delvis eller helt pakket ordre kan ikke avbrytes her; tilbakeføring av slike
ordre er ikke del av første utgave.

## Arbeidsordre med varer

I Ny/Rediger arbeidsordre kan varer og mengder velges fra lageret. «Må bestilles»
vises når hele behovet ikke finnes disponibelt. Dette er behovslinjer: de reserverer
eller trekker **ikke** beholdning og bestiller ikke automatisk hos leverandør.
Faktisk uttak føres i lagerets eksisterende uttaksflyt.
Når tilgjengelig mengde går fra under til minst behovet, opprettes en lederhendelse
og en beskjed til tildelte ansatte. Flere små mottak gir først varsel når behovet
er dekket. Flere arbeidsordre kan trenge samme vare; varselet er ikke en reservasjon.
Leder kan merke hendelsen behandlet. Fullførte arbeidsordre varsles ikke.
Android bruker eksisterende bakgrunnsvarsling: varseltillatelse, nett og Androids
batteri-/bakgrunnsbegrensninger gjelder. Dette er ikke øyeblikkelig pushlevering.

## Feil og sikker drift

- 401: manglende, ugyldig eller tilbakekalt nøkkel.
- 403: lager deaktivert eller nøkkelens avdelingstilgang er borte.
- 404: ordren tilhører ikke integrasjonen eller finnes ikke.
- 409: lagerkonflikt eller samme ordrenummer med annet innhold.
- 413: filen er større enn 256 KiB.
- 422: ugyldige felt, varenummer, mengder, kontaktinformasjon eller summer.
- 429: for mange kall; vent etter Retry-After.
- 503: serverens krypterte datafil er låst.

Feilsvar bruker `detail` og normalt `request_id`. Ikke logg Authorization-headeren
eller komplette kundedata. Nettbutikken må lagre Salsy-ID, stabilt ordrenummer og
returstatus og håndtere tidsavbrudd. Kjøp av SMS-/e-posttjeneste, Vipps-integrasjon,
frakt, automatisk refusjon og generell økonomiintegrasjon inngår ikke her.
