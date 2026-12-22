# Salsy Verksted

Salsy Verksted er tilgjengelig på `/app/verksted/` på samme HTTPS-adresse
som Salsy og Warehouse. Bruk Salsy-konto og klientkode. På PC ligger
**Oversikt**, **Verksted-drift** og **Innstillinger** i sidemenyen. På
mobil åpner **Meny** den samme navigasjonen.

Verksted er et internt kvalitetsstyringssystem for PKK. Selve
kontrollinstruksen, personlige godkjenninger og offisiell innrapportering
forvaltes gjennom Statens vegvesens ordninger. [Gjeldende kontrollinstruks][instruks]
og [veiledningen for innrapportering][innrapportering] ligger hos Statens vegvesen.

## Oppsett og tilgang

1. Gi aktuelle brukere **Salsy Verksted – tilgang etter tildeling på
   kontrollorganet** i **Brukere og tilganger** i Salsy PC eller PC-nettklienten.
   På selve serveren gir du samme tilgang under **Brukere → Ny bruker** eller
   **Rediger**. Dette gjelder også serverfanene i Hosting Manager.
2. Brukeradministrator åpner Verksted, velger relevant avdeling og aktiverer
   **Salsy Verksted** under **Innstillinger**. Innstillingen gjelder valgt
   avdeling. En virksomhet uten avdelinger bruker sitt eksisterende hvelv.
3. Opprett kontrollorgan med kategori og faktisk omfang. Åpne **Brukere og
   tilganger** for kontrollorganet og velg fagtilgang for hver bruker.
4. Registrer de faktiske fagrollene under **Organisering og ansvar**.
   Fagrolle i organiseringen, apprettighet og offentlig godkjenningsstatus er
   egne opplysninger. Teknisk tilgang kan gis til teknisk leder eller
   stedfortreder etter virksomhetens godkjenning.

Kontrollører kan lese gjeldende prosedyrer og registrere egne avvik og
habilitetsvurderinger. Utstyrsansvarlige kan følge opp utstyr og journal.
Administrativt ansvarlige kan administrere kontrollorganets dokumentasjon,
og fagtilgangen **Teknisk leder** er påkrevd for å publisere prosedyrer og
lukke avvik. Brukeradministrator kan tilbakekalle fagtilgangen uten å
slette brukerkontoen. Ett kontrollorgan kan ikke lese et annet kontrollorgans
oppføringer eller filer.

## Arbeidsflyt

- **Kompetanse og godkjenninger.** Registrer rollekrav, personlig godkjenning
  og kompetanseplan. Knytt relevante fagbrev eller kurs til godkjenningen
  med referanse til eksisterende Salsy-ID. Bruk datoen i det faktiske
  vedtaket eller kontrollørbeviset. Fullført kurs gir ingen godkjenningsstatus.
- **Prosedyrer og dokumenter.** Start med egen tekst eller velg et av ti utkast
  under **Prosedyremaler**. Tilpass og send til godkjenning. Publisert utgave
  kan leses, eksporteres og bekreftes per bruker. Bruk **Ny revisjon** ved
  endringer. Første publisering og historikk har sporbar bruker og tidspunkt.
- **Intern kvalitetskontroll.** Legg inn en lokal plan med ansvar, metode og
  hyppighet. Opprett kontrollregistrering med kontrollreferanse og
  prosedyreversjon. Velg en annen kvalitetskontrollør enn den som utførte
  arbeidet. Ferdigstill journalen før du oppretter et tilknyttet avvik.
  Korrigering gir en ny, lenket oppføring.
- **Utstyr og kalibrering.** Registrer utstyr og krav basert på godkjennings-
  omfang, utstyrspunkt og metode. For et kalibreringspliktig instrument må
  en bestått journal ha utfylte måledata, vurdering og vedlegg før utstyret
  kan settes i drift. Ved utstyrsfeil settes det ut av drift. Før
  tilbakeføring dokumenterer du reparasjon eller kontroll og vurderer
  berørte kontroller. Fristkalender og varslingsdager hjelper med oppfølging.
- **Habilitet.** Registrer ved behov. For ansattes eller overordnedes kjøretøy
  er valgene avvisning eller henvisning til annet kontrollorgan. For
  egne/nærståendes kjøretøy støttes også overføring til en annen habil
  kontrollør der det er lovlig. Virksomhetens interesse krever en publisert
  særprosedyre og dokumenterte objektivitetstiltak.
- **Avvik og forbedring.** Registrer slettet kontrollseddel som eget avvik.
  Saksbehandler fører risiko, berørte kontroller, tiltak og verifisering.
  PKK-data ligger i en avgrenset journal. Ved behov kan en autorisert bruker
  knytte en eksisterende ordinær Salsy-avviks-ID til saken i Verksted.
  Det opprettes ingen PKK-opplysninger i den ordinære HMS-listen.
- **Tilsyn og rapporter.** Velg datoer og eksporter PDF eller PDF med
  originale vedlegg og vedleggsindeks i ZIP. Registrer tilsyn, pålegg,
  frister, svar eller ledelsesgjennomgang. Kontroller innholdet før ekstern
  deling, særlig fritekst og originalvedlegg.

Varsler er synlige i Verksted. Den eksisterende **Beskjeder og varsler**-
tjenesten kan levere fristvarsel til berørte ansatte. Fristene tolkes i
Europe/Oslo. Ved behov kan virksomheten bruke en kortere frist enn
maksfristen for kalibrering.

## Installasjon, sikkerhetskopi og rollback

Oppgrader til en Salsy-server med Verksted-appen. Den offentlige serveren
og Hosting Manager bruker den samme serverkoden. Bruk samme reverse proxy-
oppsett som for øvrige Salsy-nettapper. Da fungerer `/app/verksted/` og de
underliggende adressene over HTTPS. Installer eventuelt som nettapp fra
nettleseren. Den separate serviceworkeren lagrer kun en offentlig
frakoblet-side under Verksteds eget omfang.

Ta en vanlig kryptert Salsy-sikkerhetskopi før oppgradering og ved behov før
rollback. Verksteddata og vedlegg lagres i samme hvelv og følger med når det
sikkerhetskopieres og gjenopprettes. Opprettelse av den første avdelingen
flytter eksisterende avdelingsdata til den opprinnelige avdelingen etter
Salsys ordinære partisjoneringsregler. Ved rollback til en utgave fra før
Verksted må denne utgaven brukes uten tilgang til Verksted, og sikkerhetskopien
fra før oppgraderingen brukes hvis hele installasjonen skal rulles tilbake
til sitt tidligere innhold. Behold en egen sikkerhetskopi av senere arbeid
slik at det kan hentes tilbake når en Verksted-utgave er i drift.

Fastsett arkivering, oppbevaring og personvern lokalt. Feltet under
**Innstillinger** dokumenterer virksomhetens valg. Arkivering bevarer
historikken. Automatisk sletting er ikke aktivert. Registrer bare
nødvendige godkjenningsopplysninger og ikke last opp politiattest.

## Kravmatrise

Grunnlaget er [PKK-forskriften][lov], Statens vegvesens [retningslinjer][veiledning]
og veiledningene om [kontrollorgan][organ], [kontrollør][kontrollor],
[utførelse][instruks] og [rapportering][innrapportering]. Forskriftsteksten
ble kontrollert 22.12.2026. Gjeldende versjon og pilotens vedtak skal verifiseres
av teknisk leder før ordinær bruk.

| Kilde | Type | Støtte i Verksted | Kontroll og virksomhetens oppfølging |
| --- | --- | --- | --- |
| §§ 10, 13 og 14 a | Krav | Organprofil, vedtak som vedlegg, rolleperioder, instrukser og ansvar. | API-test av rolleoppføring, profil- og avdelingsgrenser. Avklar vedtaksomfang, godkjent teknisk leder og stedfortreder eller dokumentert unntak. |
| §§ 11, 12, 12 a og 14 b | Krav | Rollekrav, plan, fagbrev, kursreferanser, dokumenterte godkjenninger og utløpsstatus. | API-test av fagbrevreferanse, kurstilknytning, utløp og varsler. Teknisk leder kontrollerer faktiske vedtak og personlig utløpsdato. |
| §§ 14 c og 17–19 | Krav | Tilpassbare prosedyreutkast for kontroll, etterkontroll og innrapportering. | Nettlesertest av utkast, publisering og PDF. Tilpass kontrollinstruks, dataflyt og OBFCM til godkjenningsomfanget. Offisiell innrapportering gjøres separat. |
| §§ 13 og 14 d | Krav | Plan, journal, konkret prosedyreversjon, forskjellig kontrollør og kvalitetskontrollør, avvik og korrigering. | API-test av ferdigstilling og eget arbeid. Metode og hyppighet fastsettes i bedriftens plan. |
| §§ 8 og 14 e | Krav | Journal, kalibreringsmetode, sertifikat, måleområde, toleranse, driftsstans og tilbakeføring. | API-test av manglende dokumentasjon, driftsstans og fristberegning. Kompetent person klassifiserer instrumentet og vurderer måleresultatene. |
| §§ 12 c og 14 f | Krav | Habilitetsutfall, avvisning/overføring og særprosedyre for virksomhetens interesse. | API-test av ulovlig overføring mellom kolleger. Manuell vurdering av habiliteten og objektivitet er fortsatt nødvendig. |
| § 14 g og Vegvesenets rapporteringsveiledning | Krav | PKK-avvik, slettet kontrollseddel, tiltak, verifisering og gjenåpning. | API-test av gjennomgående avvik, historikk og fravær i ordinær HMS-liste. |
| §§ 13, 15 og 23 | Krav og tilsyn | Lesbare prosedyrer, revisjoner, filtilgang, tilsynsoppfølging og pakke per organ/periode. | API-test av PDF/ZIP, rolle- og vedleggsgrenser og gjenoppretting. Kontroller fritekst og vedlegg før deling. |
| Lesebekreftelser, 90/30/7 dager og ledelsesgjennomgang | Anbefaling / lokalt valg | Valgfri lesebekreftelse, justerbare varsler og ledelsesgjennomgang i tilsynsfanen. | API-test av egen lesekvittering og deduplisert varsel. Velg lokal frekvens og bruk. |

## Før pilot

Legg inn Evenes Autocenters faktiske kontrollorgankategorier, vedtak og
eventuelle særvilkår når de er avklart. Bekreft prosedyrer, navngitte
fagroller, utstyr og dokumenterte kompetansebevis med teknisk leder.
Vanlig verkstedarbeid utenfor PKK vurderes separat.

[lov]: https://lovdata.no/dokument/SF/forskrift/2009-05-13-591
[veiledning]: https://www.vegvesen.no/globalassets/kjoretoy/verkstedbransjenkontrollorgan/eksterne-retningslinjer-til-forskrift-om-periodisk-kontroll.pdf?v=48d969#page=13
[organ]: https://www.vegvesen.no/kjoretoy/eie-og-vedlikeholde/for-verkstedbransjen/for-kontrollorgan/sok-godkjenning-kontrollorgan/
[kontrollor]: https://www.vegvesen.no/kjoretoy/eie-og-vedlikeholde/for-verkstedbransjen/for-kontrollorgan/kontrollorer-teknisk-leder/sok-om-godkjenning-kontrollor/
[instruks]: https://www.vegvesen.no/kjoretoy/eie-og-vedlikeholde/for-verkstedbransjen/for-kontrollorgan/godkjente-kontrollorgan/utfore-periodisk-kjoretoykontroll/
[innrapportering]: https://www.vegvesen.no/kjoretoy/eie-og-vedlikeholde/for-verkstedbransjen/for-kontrollorgan/godkjente-kontrollorgan/meld-inn-periodisk-kontroll/
