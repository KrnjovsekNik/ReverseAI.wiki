# Kratek povzetek projektnih specifikacij
## 1.1 Opredelitev namena študentskega projekta

Namen našega projekta je razviti programski sistem, ki voznikom pomaga pri varni in natančni vzvratni vožnji. Projekt temelji na uporabi umetne inteligence za zaznavanje ovir in ocenjevanje njihove oddaljenosti. Sistem je posebej namenjen uporabnikom osebnih vozil, ki že imajo v vozilu vgrajen zaslon oziroma infotainment sistem. Ciljna skupina uporabnikov so starejši ljudje, neizkušeni vozniki ter katerikoli vozniki, ki rabijo pomoč pri razni vožnji vzratno. Ti uporabniki pogosto nimajo vgrajenega naprednega sistema za pomoč pri parkiranju ali pa si želijo izboljšati njegovo delovanje.

### Glavne potrebe uporabnikov vključujejo:
 
* Zaznavanje nevarnosti pri vzvratni vožnji, zlasti v omejenih parkirnih prostorih;
* Zmanjšanje tveganja trka s predmeti ali osebami za vozilom;
* Povečanje samozavesti in natančnosti pri manevriranju.

## 1.2 Opis rešitve

Naša rešitev je programski sistem, ki obdeluje video signal zadnje kamere vozila ter s pomočjo umetne inteligence v realnem času zaznava ovire, ljudi in druge predmete v bližini vozila. S pomočjo umetne inteligence oceni razdaljo med vozilom in zaznano oviro ter uporabnika vizualno in/ali zvočno opozori na potencialno nevarnost, če je ovira preblizu.

### Glavne komponente rešitve:
 
* Zajem slike iz kamere, nameščene na zadnjem delu vozila;
* Obdelava slike z modelom umetne inteligence (npr. konvolucijsko nevronsko mrežo za zaznavanje objektov);
* Ocena razdalje do zaznanih objektov z uporabo višine objekta ali stereo vida;
* Uporabniški vmesnik, ki prikazuje sliko z označenimi ovirami in oddaljenostjo ter sproža opozorila.

Sistem trenutno deluje kot samostojna aplikacija na zunanji napravi (npr. tablici ali telefonu).

## 1.3 Funkcionalne zahteve projekta

### Ključne funkcionalnosti:

* Zaznavanje ovir (osebe, avtomobili, predmeti) v realnem času z uporabo slike iz zadnje kamere;
* Prikaz označenih zaznanih objektov in njihove oddaljenosti na ekranu;
* Zvočna ali vizualna opozorila ob premajhni varnostni razdalji;

### Sistemske zahteve:
  
* Strojna podpora za izvajanje umetne inteligence;
* Kamera, nameščena na zadnjem delu vozila;
* Operacijski sistem, ki omogoča delovanje aplikacije;
* Podpora za video zajem v realnem času.
