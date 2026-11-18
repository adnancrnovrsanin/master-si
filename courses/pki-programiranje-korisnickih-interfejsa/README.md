# Programiranje korisničkih interfejsa (13M111PKI)

Master, Softversko inženjerstvo. Fond časova 2+2.

- Sajt: http://ms1pki.etf.rs/ (obaveštenja, predavanja, vežbe, projekat)
- Profesor: prof. dr Marija Punt, maki@etf.bg.ac.rs, kancelarija 37
- Asistent: doc. dr Jelica Cincović, jelica@etf.bg.ac.rs, kancelarija 37
- Mejling lista: 13m111pki@lists.etf.rs
- Raspored: predavanja utorak 16–18h, vežbe utorak 18–20h
- Nastava 2026/27 počinje 27.10.2026. (obaveštenje sa sajta, 6.10.2026.)

## Način polaganja

Potvrđeno sa slajda 7 prezentacije (`materijali/pravilnik/MS1PKIPravila.pdf`; link „Pravilnik" na sajtu vodi na ovu prezentaciju, ne na pravilnik):

- Pismeni deo: 30 poena
- Usmeni deo, odbrana projekta: 35 poena
- Ocene (slajd): 91 ≤ X < 100 → 10, 81 ≤ X < 91 → 9, 71 ≤ X < 81 → 8, 61 ≤ X < 71 → 7, 51 ≤ X < 61 → 6, X < 51 nije položen

Projekat, ukupno 70 poena:

- Zadatak 1, analiza zahteva, 15 p: predispitna obaveza
- Zadatak 2, prototip, 20 p: predispitna obaveza
- Zadatak 3, implementacija, 35 p: brani se usmeno u ispitnom roku, to je usmeni deo

Pretpostavka: 30 (pismeni) + 15 + 20 (predispitne) + 35 (odbrana Zadatka 3) = 100. Tekst to ne kaže eksplicitno, proveriti kod profesora.

## Rokovi (potvrđeno u tekstu zadatka)

- Zadatak 1: **10.12.2026. do 23:59h**, predaja: https://rti.etf.bg.ac.rs/domaci/index.php?servis=PKI_2627_Prva_faza
- Zadatak 2: **31.12.2026. do 23:59h**, predaja: https://rti.etf.bg.ac.rs/domaci/index.php?servis=PKI_2627_Druga_faza
- Zadatak 3: odbrana u ispitnom roku, datum se zakazuje preko mejling liste. Na odbranu doneti proizvode sva tri zadatka.
- Zadatke 1 i 2 nije moguće naknadno predati.

## Materijali (preuzeti skriptom)

Preuzimanje: `scripts/fetch.sh pki`, a fajlovi su u `materijali/` (gitignored).

- `projektni-zadatak/ProjektniZadatak_2026_2027.pdf`: tekst tekuće godine
- `arhiva-projekti/`: tekstovi 2017/18 – 2025/26 i primer 2015 (faze 1 i 2, zip)
- `pravilnik/MS1PKIPravila.pdf`: prezentacija sa uvodom, nastavnicima, programom i načinom polaganja

Nije preuzeto (još uvek):

- Predavanja 2026/27: na sajtu još nisu postavljena (u kodu su zakomentarisana).
- Vežbe 2026/27: na sajtu je samo `vezbe/2025/Prototip.zip`, a React i Android su zakomentarisani.
- Arhive predavanja (2015, 2016, 2018) i vežbi (2020–2023) su na sajtu kao zip, ali nisu preuzete.

## Sajt se učitava dinamički

Sadržaj se ne vidi u HTML-u glavne strane, nego se učitava iz fragmenata:

- `info/obavestenja.html`
- `projekat/projekatInfo.html`
- `predavanja/predavanja.html`
- `vezbe/vezbeInfo.html`

Fragmenti se mogu čitati preko `curl`, pa nije potrebna pregledač.

Beleška o zadatku: `beleske/projekat-2026-27.md`.

Specifikacija za Zadatak 1 (pravila, stanja, 27 funkcionalnosti, pitanja za asistenta): `beleske/zadatak1-specifikacija.md`.
