# Salsy Warehouse 0.11.11 – tilkobling og appoppdatering

Oppdatert 02.12.2026. Server og PC beholdes på 1.1.21; ingen serveroppdatering kreves for disse rettelsene.

- **Velg / Bytt tilkoblingsfil** finnes både ved innlogging og i **Innstillinger**. Filvelgeren viser også JSON-filer som Android har merket med en annen filtype.
- En ny fil valideres lokalt før tilkoblingen erstattes. Avbrutt filvalg og ugyldige filer beholder gjeldende tilkobling. Ved bytte til en gyldig fil må brukernavn og klientkode fylles inn på nytt; biometri settes opp igjen.
- **Reset app** ber om bekreftelse, fjerner lokalt oppsett og biometri, avslutter den gamle økten og viser filvalg igjen. Bedriftsdata slettes ikke.
- **Innstillinger og appoppdatering** kan åpnes uten innlogging. Appen sjekker offisielle GitHub-utgivelser i bakgrunnen og viser et lite nedlastingsikon når en nyere Warehouse-versjon finnes.
- **Se etter oppdateringer** og **Last ned oppdatering** finnes i innstillingene. Nettleseren laster ned APK-en, og Android ber om bekreftelse før installasjon.
- Rettet henting av supportopplysninger fra innstillingene.

APK-en er signert med samme utgivelsessertifikat som 0.11.10 og kan installeres over den eksisterende appen. Den første oppgraderingen kan også lastes ned direkte fra GitHub.

[Last ned Warehouse 0.11.11](https://github.com/isaksen20/salsy-releases/releases/download/v1.1.21/salsy-warehouse-0.11.11.apk)

Kontrollert med 27 Python-tester, to Android-grensesnittester og signert release-bygg. APK-versjon, versjonskode, signatur og begge prosessorarkitekturer er kontrollert. Ingen fysisk Android-enhet var tilkoblet; kamera, biometri og installasjonsdialog må fortsatt kontrolleres på en telefon.

English: Replace/reset the saved connection without getting stuck, including JSON documents with an unexpected MIME type. Settings and official update checks/downloads are available before login; an update badge opens Settings. Invalid/canceled file selection preserves the connection. A valid replacement clears old account/client-code/biometric credentials. The signed APK uses the existing release certificate. No server update required. 29 automated tests passed; no physical-device testing.
