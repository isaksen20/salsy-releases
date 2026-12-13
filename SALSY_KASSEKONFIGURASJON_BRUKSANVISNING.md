# Kassekonfigurasjon i Salsy

Veiledning for administrator, leder og IT-ansvarlig. Gjelder fra Salsy 1.2.2.

## Før du begynner

Velg riktig avdeling i Salsy og åpne **Innstillinger → Kassekonfigurasjon**. Oppsettet gjelder avdelingen du har valgt. Du finner innstillingene i Salsy PC, PC-nettklienten, mobilnettklienten og Salsy for Android. Gi eventuelt andre brukere rettigheten **Administrere kassekonfigurasjon** under **Brukere og tilganger**.

Sjekk dette før oppsettet.

- Bedriften har tilgang til leverandørens ordrefunksjon og et testmiljø eller en demokasse.
- Vare- og tjeneste-ID-er, avdeling og MVA-oppsett er avklart med kasseleverandøren.
- Lager eller Arbeidsordre er aktivert, og den som sender ordren har tilgang til modulen.
- API-nøkler legges inn direkte i Salsy. Del dem bare med den som setter opp kassen.

## Duell

1. Velg **Duell** i kassekonfigurasjonen. Finn avtalenummer og API-token under Duell Admin, eller be Duell om tilgang.
2. Fyll inn **Duell-avdelings-ID** og **Duell-standardkunde-ID**. Standardkunden brukes når kunden på Salsy-ordren mangler en kobling.
3. Legg inn én varekobling per linje. `1001=25` betyr at Salsy-varenummer 1001 sendes til Duell-vare-ID 25. Bruk Duells interne ID, som kan avvike fra varenummeret som vises.
4. Legg inn **Duell-tjeneste-ID for utførelse** hvis arbeidsordre har en arbeidspris. Koble kundenumre ved behov, for eksempel `3001=77`.
5. Lagre og velg **Test lagret tilkobling** i web- eller Android-innstillingene. Slå på sending når tilkoblingen er klar og test at begge ordretypene vises i kassen. Avtalen med Duell må dekke modulene bedriften bruker.

[Duell API og brukerstøtte](https://www.duell.no/support/api-dokumentasjon/)

## PCKasse

1. Velg **PCKasse**. Fyll inn **Avdelingsnummer i PCKasse** og **Standardkundenummer i PCKasse**. Legg eventuelt inn varenummeret som skal brukes for arbeidspris.
2. Salsy kan bruke samme varenummer i begge systemer. Hvis numrene er ulike, legg inn en kobling som `1001=25`. Kontroller at varene har samme MVA i Salsy og PCKasse. PCKasse mottar enhetspris ekskl. MVA.
3. Velg **Generer nøkkel for PCKasse** i web- eller Android-innstillingene. Kopier nøkkelen til en sikker plass før lagring. I PC-programmet kan du legge inn en egen tilfeldig nøkkel på minst 32 tegn.
4. Slå på sending og lagre. Kopier henteadressen som vises. Sett opp en favoritt med den fullstendige HTTPS-adressen og nøkkelen i PCKasse.

```text
%%%0<full HTTPS-adresse>,X-Salsy-Checkout-Key <nøkkel>
```

5. Bruk **Send til kasse** i Salsy. Favoritten i PCKasse henter én ordre per trykk, med den eldste først. Test at ordren åpnes med riktig pris, antall og MVA.

Ved nøkkelbytte må nøkkelen oppdateres begge steder. Salsy viser om nøkkel er lagret. Hentenøkkelen kan erstattes hvis den blir borte.

[PCKasse-favoritt for eksterne ordre](https://www.pckasse.no/manuals/Favorittkommando%20for%20henting%20av%20eksterne%20ordre.pdf)

## Front Systems

1. Velg **Front Systems**. Finn **StockId** for butikken som skal ta betalt. Integrasjonsnøkkelen kommer fra **Admin → Integration users** i Front Systems Portal. Abonnementsnøkkelen kommer fra utviklerportalen.
2. Koble hvert Salsy-varenummer til varens GTIN i Front Systems, for eksempel `1001=7622210360104`. Legg også inn GTIN for utførelse hvis arbeidsordre har en arbeidspris.
3. Lagre, test den lagrede tilkoblingen i web- eller Android-innstillingene, og slå på sending. Bestillingen dukker opp i Front Systems som en reservasjon for betaling i butikk. Reservasjonen er satt til sju dager.

[Front Systems utviklerveiledning](https://developer.frontsystems.com/quickstart)

## Send, betal og kontroller

1. Åpne den ferdigpakkede lagerordren, den fullførte direkteordren eller den fullførte arbeidsordren. Trykk **Send til kasse**.
2. Finn ordren i kassen. Søk etter referansen som begynner med `SALSY-` hvis leverandøren viser den i en annen liste. I PCKasse bruker du favoritten før du ser etter ordren.
3. Sammenlign varelinjene, arbeidsprisen, MVA og totalsummen med Salsy. Ta betalt og skriv ut kvittering fra kassen. Avstem betalingen i kassens eget system.
4. Kontroller lagerflyten med en prøveordre før ordinær drift. Salsy trekker de pakkede eller brukte varene fra lageret gjennom den vanlige ordrefullføringen. Sjekk hvordan kassen oppdaterer sitt eget lager.

Aktiv kasseintegrasjon pauser automatisk utsending av nye ordre til ekstern fakturering på e-post i samme avdeling. Forhåndsbetalte nettordre håndteres i nettbutikkens betalingsløp.

## Hvis en ordre stopper

| Status i Salsy | Hva du gjør |
| --- | --- |
| Klar for henting i PCKasse | Trykk favoritten i PCKasse. |
| Utlevert til PCKasse | Kontroller at PCKasse opprettet ordren. Søk etter Salsy-referansen. |
| Sendt til kasse | Åpne ordren og ta betalt i kassen. |
| Kunne ikke bekrefte sending | Søk etter referansen i kassen før noen behandler ordren videre. Kontakt bedriftens kasseansvarlige ved tvil. |
| Mangler varekobling eller nøkkel | Korriger oppsettet og prøv igjen når Salsy tilbyr **Send til kasse**. |

Hvis prisen ikke kan gjengis i kassen, kontroller antall, varepriser, MVA og eventuell avtalt totalsum. Salsys grensesnitt viser om overføringen ble bekreftet. Kassens transaksjonsoversikt viser om ordren ble betalt.

PayPal Point of Sale er foreløpig ikke tilgjengelig for ordreoverføring i Salsy.
