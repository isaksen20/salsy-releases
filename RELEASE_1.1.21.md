# Salsy 1.1.21 – lager, arbeidsordre og nettbutikk-API

- Varer og mengder på arbeidsordre i PC, PC-nett, mobilnett og Android. Manglende varer merkes «Må bestilles»; behovslinjene trekker ikke lager automatisk.
- Når disponibelt lager dekker et ventende behov får leder en hendelse og tildelte ansatte en beskjed i eksisterende Android-varslingsflyt.
- Lager-API med egne roterbare og tilbakekallbare nøkler per integrasjon/avdeling, lagerstatus, JSON Schema og idempotent innlesing av nettordrefiler.
- Ordrebundet kundekopi, Vipps-betaling rapportert av nettbutikken og klikk og hent. Nettbutikken må verifisere betalingen selv. Reserverte varer beskyttes også mot andre lageruttak.
- Pakking i vanlig lagerflyt, e-post-/SMS-utkast for henting, registrering av henting og avbryting før første plukk. Ingen automatisk SMS-/e-postsending, frakt eller refusjon.
- «Eksporter API-oppsett (TXT)» i PC og PC-nett: privat fil med faktisk serveradresse, separat API-nøkkel og ferdig integrasjonsoppdrag til Codex. Eksisterende nøkler beholdes.
- Egen PDF-dokumentasjon: `Salsy-lager-API.pdf`, med kopierbare JSON- og HTTP-eksempler.
- Redigerbar dokumentasjon: `SALSY_LAGER_API.md`, også tilgjengelig fra Nettbutikk-API-vinduet.
- Android 1.0.9 og Salsy Lager Android 0.11.10. Privat serverutgave følger felles server 1.1.21.
- Inkluderer foregående lokale arbeid med avtalemaler og brukeropprettelse (1.1.20).

English: Work-order product requirements and arrival notifications; a dedicated, documented, department-scoped webshop API with rotating credentials, stock availability and idempotent JSON order import. Stock reservations, order-only customer details and existing warehouse packing support externally paid Vipps pickup orders. Pickup messages open email/SMS drafts, with no automated delivery claim. Shared desktop/server parity and private packaging retained.
