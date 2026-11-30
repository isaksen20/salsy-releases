# Salsy 1.1.18 – utvidet stempling

- Valgfri **Utvidet stempling** i Innstillinger → Stemplingssystem. Kan bare
  aktiveres når stempling er aktivert. Deaktivering av stempling slår den av.
- Ansatte kan stemple inn på A, B, C og A igjen uten utstempling mellom stedene.
  Én utstempling fra en gyldig plassering avslutter arbeidsperioden.
- Mellomregistreringer vises som plasseringsstemplinger i loggen. Kalender,
  vaktbok og «Bruk stemplingstider» bruker første inn- og siste utstempling.
  Timene telles ikke flere ganger, heller ikke ved arbeid over midnatt.
- Plasseringsstemplinger utløser ikke varsel om sen ankomst. Varsler og
  forklaring for den faktiske inn-/utstemplingen beholdes.
- Historikk og timer beholdes når funksjonen slås av. Tidligere koder brukes
  fortsatt, og besøk på tvers av avdelinger beholder eksisterende tilgangsskille.
- Samme API for PC, PC-nett, mobilnett og Android. Salsy Android 1.0.6.
  Privat serverutgave bruker samme servermotor, versjon 1.1.18+hosting.1.

English: Optional extended time clock records intermediate location check-ins
without restarting the working session. One final checkout closes the session.
Payroll uses the outer session boundaries and retains explicit manager approval.
Historic visits remain when disabled. Desktop, web and Android share the API.

Oppdater server og PC til 1.1.18 og Salsy Android til 1.0.6. Start serveren på
nytt etter installasjon og last nettklientene på nytt. Funksjonen er av som
standard. Se STAFF_TOOLS.md for bruk og avgrensning mot lønnsberegning.

Kontrollert med 39 tester mot kompilerte pakker, to ARM64-tester i QEMU,
faktiske PC-/nettklientflyter, 11 Android-tester og privat serverutgave med
to testbedrifter. Fysisk mobil, fysisk ARM og systemd-oppstart er ikke testet.
