# Salsy 1.1.23 – ordre i retur

- Hel- og delretur på ferdigpakkede/leverte ordre og tidligere direkteordre i PC, PC-nett, lager-nett og Warehouse Android.
- Velg returantall og hylle, oppgi årsak og bekreft at varene fysisk er lagt tilbake på hyllen. Beholdningen økes først ved vellykket registrering.
- Returgrense per ordrelinje, duplikatsikring, atomiske lagerbevegelser og sporbar returhistorikk. Deaktiverte varer kan tas i retur til en aktiv hylle.
- Ufakturerte mengder reduseres med returen. Utstedte fakturaer og sendte ordregrunnlag beholdes. Kreditnota, Vipps-refusjon og korrigering i ekstern fakturatjeneste håndteres separat; leder dokumenterer oppfølgingen med en referanse eller begrunnelse.
- Returstatus følger også nettbutikkens ordrestatus-API. Ingen penger flyttes og ingen reture-post sendes automatisk.
- Server/PC **1.1.23**, Warehouse Android **0.11.13**. Privat serveradministrasjon følger samme servermotor og bygges lokalt, uten offentlig publisering. Øvrige apper videreføres.

Oppdater server/PC og Warehouse Android. Nettklientene leveres av serveren;
last dem på nytt etter oppdatering. Ingen ny Caddyfile kreves.
Se **WAREHOUSE_ORDER_BILLING.md** for retur og økonomisk oppfølging.

Testdata er syntetiske; ingen ekte refusjoner eller kundemeldinger er utført.
Fysiske Android-/ARM-enheter og faktisk systemd-omstart er ikke testet.

English: Confirmed shelf restocking for full/partial order returns, quantity
limits, request deduplication and immutable history. Unbilled quantities are
reduced. Issued invoices and sent emails stay unchanged. Credit notes, external
corrections and payment refunds remain separate manual tasks with a recorded
follow-up reference. No automatic refund or return email. Server/desktop 1.1.23
and Warehouse Android 0.11.13; other apps are carried forward.
