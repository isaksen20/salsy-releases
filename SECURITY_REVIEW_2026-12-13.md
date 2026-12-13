# Sikkerhetsgjennomgang av Salsy 1.2.2

## Kontrollert

Gjennomgangen omfattet kasseoppsett, kasseoverføring, avdelingsskille, roller, nøkkellagring og faktureringsbeskyttelse. Den omfattet også regresjoner for økter, avdelinger, EHF og filopplasting, samt Androids oppdateringssjekk og de faktiske pakkene. Trafikk til kasseleverandørene ble simulert med testdata.

## Rettelser

- PCKasse-henting krever HTTPS og avdelingens hentenøkkel. Nye hentenøkler lagres som SHA-256-hash. Ved lagring av et eldre oppsett overføres en tidligere lagret hentenøkkel til samme format.
- Salsy behandler `25` og `25.00` som samme MVA-sats ved overføring. Dette bevarer riktig fordeling på varelinjene.
- Androids metadataforespørsel for appoppdatering stopper omdirigeringer på det faste GitHub-endepunktet. APK-nedlasting håndteres separat og har fortsatt kontroll av fil, pakkenavn og signatur.
- Kasseflyten sperrer ny sending når en overføring er uavklart, og sperrer integrert fakturering når kassen følger opp ordren. PCKasse får én ordre per henting med fast referanse. Henting bekrefter at API-et utleverte ordren. Kassens transaksjonsoversikt bekrefter betalingen.

## Avhengigheter og avgrensning

Pip-audit fant ingen kjente treff i de 49 medfølgende Python-avhengighetene i Linux-serveren. Den bredere utviklingsinstallasjonen rapporterte treff i `filelock`, som ikke inngår i serverens eller PC-klientens pakkeliste. Statisk analyse ble fulgt opp mot relevante kodebaner. Eksterne kassers faktiske ordrebilde, vareoppsett og betalingsflyt må bekreftes med leverandørens testmiljø før bruk til salg.
