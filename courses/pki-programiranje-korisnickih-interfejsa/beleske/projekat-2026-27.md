# Projekat 2026/27: šta traži zadatak

Izvor: `materijali/projektni-zadatak/ProjektniZadatak_2026_2027.pdf`. Nije potvrđena nijedna dodatna pretpostavka sa predavanja (predavanja 2026/27 još nisu na sajtu).

## Sistem u jednoj rečenici

Iznajmljivanje tehničke opreme na fakultetu (kamere, mikrofoni, laptopovi). Dve aplikacije: **mobilna za Korisnika** i **veb za Administratora**. Baza nije obavezna, ali je dozvoljena. Odluka: server sa bazom, a obe aplikacije su njegovi klijenti (`zadatak1-specifikacija.md`, pravilo 25).

## Uloge i funkcije

**Korisnik** (mobilna):
- Registracija, prijava, izmena ličnih podataka i lozinke
- Katalog opreme (fotografija + naziv), detalji (tip, opis, cena po satu), kalendar zauzetosti
- Rezervacija termina (sistem proverava dostupnost, zauzima termin)
- Preuzimanje: potvrda najranije 1h pre početka rezervacije, od tada teče aktivno iznajmljivanje
- Tokom iznajmljivanja: trenutno trajanje i ukupan iznos
- Vraćanje: beleži se kraj, konačan obračun, **obavezna fotografija opreme**
- Istorija (datum, trajanje, ukupna cena), obaveštenja u aplikaciji o početku i kraju
- Prijava problema: kratak opis + fotografija

**Administrator** (veb):
- Upravljanje opremom: dodavanje, izmena, promena statusa (dostupnost, ispravnost)
- Uvid u sva iznajmljivanja: korisnik, početak i kraj, konačan obračun
- Pregled fotografija iz vraćanja
- Kalendar svih rezervacija
- Na osnovu prijava i fotografija: slanje na održavanje ili privremeno isključivanje opreme

## Tri zadatka

| Zadatak | Poena | Rok | Šta se predaje |
|---|---|---|---|
| 1. Analiza korisničkih zahteva iz ugla UI | 15 | **10.12.2026. 23:59** | dokument |
| 2. Prototip (web i mobilna) | 20 | **31.12.2026. 23:59** | Figma/InVision/Pencil ili video do 5 min ili papirni prototip uživo |
| 3. Implementacija (web + mobilna) | 35 | ispitni rok, usmena odbrana | kod i aplikacije, sva tri zadatka na odbranu |

### Zadatak 1: obavezna struktura dokumenta

1. **Cilj**: svrha sistema i problem koji rešava
2. **Opseg**: šta ulazi, i **najmanje 3 funkcionalnosti van opsega**
3. **Korisnici i uloge**: ovlašćenja za Korisnika i Administratora, uz naznaku mobilna / veb
4. **Ograničenja i pretpostavke**: **najmanje 5 stavki**
5. **Tok korišćenja**: **dva uspešna scenarija**
6. **Opis funkcionalnosti**, za svaku ovaj format:
   - `Funkcionalnost: naziv`
   - `Podaci:` šta korisnik unosi ili sistem koristi
   - `Opis:` način korišćenja, ponašanje u uspehu i u grešci

Dokument opisuje **šta korisnik radi, koje podatke unosi i kako izvršava akcije**, bez opisa vizuelnog izgleda i rasporeda elemenata. Storyboard je dozvoljen uz tekst.

### Zadatak 2

- Interaktivni prototip, i za web i za mobilnu aplikaciju
- Odabrati alat ili snimiti video (najviše 5 min) ili papirni prototip (može uživo, uz dogovor sa nastavnicima)

### Zadatak 3

- Sve funkcije potpuno operativne, u web i mobilnoj aplikaciji
- Lokalno čuvanje podataka dozvoljeno; treba da omogući osnovnu konzistentnost i dostupnost tokom rada

## Pravila iz teksta zadatka

- Ako nešto nije precizno ili su zahtevi kontradiktorni: uvesti razumne pretpostavke, **temeljno ih obrazložiti**, i na njima graditi dalje.
- Zadaci 1 i 2 su predispitna obaveza i ne mogu se predati naknadno.

## Ključne odluke koje treba doneti (pretpostavke)

Ovo su pitanja koja tekst ostavlja otvorenim. Odluke su donete 18.11.2026. i stoje u `zadatak1-specifikacija.md`, odeljak 3.

- **Stanja rezervacije i iznajmljivanja**: npr. rezervisano → preuzeto (aktivno) → vraćeno (završeno), plus otkazano / istekla rezervacija. Šta se dešava ako korisnik ne preuzme u roku?
- **Obračun cene**: cena po satu × vreme, kako se zaokružuje, da li se naplaćuje minimalni period
- **Preklapanje termina**: tekst kaže da nije dozvoljeno za istu opremu (to je pravilo iz primera, potvrđeno)
- **Status opreme**: dostupna / na održavanju / isključena (predlog), i ko može da menja
- **Prijava problema**: da li oprema ostaje dostupna dok je problem otvoren
- **Obaveštenja u aplikaciji**: samo za početak i kraj, bez email/SMS (van opsega po primeru)
- **Autentifikacija i uloge**: kako se razlikuje Korisnik od Administratora pri prijavi, ko kreira admin nalog
- **Fotografije**: format, veličina, gde se čuvaju lokalno

## Van opsega (primer iz teksta, koristiti kao polazište)

- Čet sa administratorom
- LLM za predlog termina ili za generisanje opisa problema
- Automatski email/SMS podsetnici o rezervaciji

## Otvorena pitanja za profesora / asistenta

1. Da li je prihvatljiv papirni prototip za Zadatak 2 ili je obavezan digitalni?
2. Koje su tačno raspodele 30 (pismeni) + 15 + 20 (predispitne) + 35 (odbrana), i da li su predispitne bodove zbirno uračunate?
3. Tehnologija za mobilnu i veb aplikaciju: nije navedena, slobodan izbor?
4. Da li se Zadatak 3 može raditi u paru ili je samostalan? (Na sajtu piše „samostalna izrada".)
