# Salsy 1.2.2

- **Kassekonfigurasjon** under Innstillinger gir avdelingsvis oppsett for Duell, PCKasse og Front Systems. Bruk **Send til kasse** på ferdigpakkede lagerordre, fullførte direkteordrer og arbeidsordrer. Betaling og kvittering håndteres i kassen.
- Kasseoverføringen bevarer vareprisen når samme MVA-sats har ulik lagret presisjon. Salsy sperrer ny sending ved uavklart overføring og sperrer fakturering av tilknyttede ordre som allerede følges opp i kassen.
- PCKasse-henting krever HTTPS, og Salsy lagrer nye hentenøkler som hash. Androids oppdateringssjekk avviser omdirigeringer fra det faste endepunktet.
- Last ned den separate PDF-veiledningen **Kassekonfigurasjon i Salsy** fra utgivelsen.

Salsy for Android er versjon 1.0.18, og Warehouse for Android er versjon 1.0.5. Nettappene følger serverpakken. De eksterne integrasjonene er kontrollert med simulerte svar og må bekreftes i bedriftens kassamiljø før de brukes til salg.
