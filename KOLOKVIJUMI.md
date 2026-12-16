# Kolokvijumi — jesenji semestar 2026/27

## Situacija (od 8.11.2026.)

**PP1 je dopunski ispit.** Dok se PP1 ne položi, ne mogu se polagati ostali predmeti sa mastera — ni njihovi kolokvijumi.

Zato:

- **Ostaje jedan kolokvijum: PP1, 28.11.2026. (subota).**
- **IS (25.11.) i PS (26.11.) su parkirani** — ne uče se u novembru, vraćamo se na njih posle PP1 (najverovatnije kao redovni predmeti sa kolokvijumima).
- PP1 se **ne polaže kolokvijumom**: kolokvijum je 30 poena, a predmet se polaže završnim ispitom, za koji je uslov **odbranjen projekat**.

## PKI — projekat 2026/27 (dodato 18.11.2026.)

Predmet: Programiranje korisničkih interfejsa (13M111PKI). Nastava je počela 27.10. Predispitne obaveze, bez kojih nema ispita:

| Rok | Šta | Poena |
|---|---|---|
| **10.12.2026. 23:59** | Zadatak 1: analiza zahteva iz ugla UI | 15 |
| **31.12.2026. 23:59** | Zadatak 2: interaktivni prototip (web + mobilna) | 20 |
| ispitni rok | Zadatak 3: implementacija, usmena odbrana | 35 |

Detalji i tekst: `courses/pki-programiranje-korisnickih-interfejsa/`.

Predavanja su utorkom (24.11., 1.12., 8.12.).

### Raspored do 10.12.

- **18–27.11.:** PP1 ima prioritet. Za PKI samo nabrojati funkcije i otvorene odluke, bez pisanja.
- **29.11–3.12.:** pretpostavke i opis funkcionalnosti (glavni deo).
- **4–7.12.:** cilj, opseg, uloge, tokovi, provera da svaka funkcija ima Podatke i Opis.
- **8–9.12.:** čitanje po listi iz zadatka, predaja najkasnije **9.12.**

### Zadatak 1: obavezno u dokumentu

- [ ] Cilj
- [ ] Opseg, najmanje 3 funkcionalnosti van opsega
- [ ] Korisnici i uloge (mobilna / veb)
- [ ] Ograničenja i pretpostavke, najmanje 5
- [ ] Dva uspešna toka korišćenja
- [ ] Opis funkcionalnosti u formatu Funkcionalnost / Podaci / Opis, sa uspehom i greškom
- [ ] Bez opisa izgleda ekrana i rasporeda elemenata

Zadatak 2 planiramo posle 10.12, jer zavisi od zahteva iz Zadatka 1.

## Kalendar

| Datum | Šta | Napomena |
|---|---|---|
| 8–27.11. | priprema za PP1 K | ~38–40h, sve na jednom predmetu |
| **28.11.2026. (sub)** | **PP1 K** — 30 poena | satnica još nije objavljena |
| decembar | PP1: alati + priprema za projekat | vidi „Projekat" |
| ~31.12.2026. | očekivana postavka projekta za jan. rok | prošle godine objavljena 31.12.2025. |
| januar 2027. | odbrana projekta + završni ispit | **pravi cilj** |
| 23.1.2027. | alternativni termin PP1 K | ne ide se ako se polaže 28.11. |
| februar 2027. | IS i PS — **samo ako je moguće bez kolokvijuma** | vidi matematiku ispod |

## Zašto je PP1 jedini prioritet

- **Opportunity cost je nula.** Sat uložen u IS ili PS u novembru je bačen, jer se ne mogu polagati.
- **20 dana, ~38–40h, jedan predmet.** Procena za solidan PP1 je 25–40h — dakle prvi put ima dovoljno vremena.
- **Nedelja 23–27.11. je oslobođena** (ranije su to bili IS/PS ispitni dani) → još ~7h za PP1.

## PP1: šta nosi poene

| Deo | Poena | Uslov |
|---|---|---|
| Kolokvijum K (28.11.) | 30 | nije uslov; loš rezultat se odbacuje formulom |
| **Projekat** | 40 | **obavezan, min. 20 → uslov za izlazak na ispit** |
| Završni ispit | 60 | januar/februar |

Formula: bolja od `P + K + ispit/2` i `P + ispit`. Za prolaz: K+ispit ≥ 31 i ukupno ≥ 51.

K je dakle **opcija sa nultim downside-om**, ali pošto se ionako ide na ispit u januaru — vredi ga uzeti.

## Zvanični obim (asistent Mihajlo, 20.11.2026.)

**Predavanja:** P1, P2, P2a, P3, P3a, P4, P5, P5a.
**Vežbe:** V1, V3 + dodatak, V4.

| Materijal | Tema |
|---|---|
| P1 | Uvod |
| P2, P2a | Leksička analiza, algoritam pozicija |
| P3 | Konačni procesori |
| P3a | Sintaksna analiza (gramatike) |
| P4, P5 | Parsiranje od dna ka vrhu (LR) |
| P5a | Oporavak od grešaka |
| V1 | Leksička analiza (+ dodatak) |
| V3 | Sintaksna analiza — gramatike (+ dodatak) |
| V4 | Parsiranje od dna ka vrhu / potisni automati |

**Nije u obimu:** P6 (parsiranje od vrha ka dnu), P7/P7a, P8a–P11a, V2 (JFlex), V5 (CUP), V6, V7–V12.

→ **Z10 (FIRST/FOLLOW, LL(1), rekurzivni spust) se preskače** — ranija pretpostavka „do P8, V1–V6" bila je preširoka.

## Plan (20–28.11., ~18h)

| Dan | Šta | Vreme |
|---|---|---|
| pet 20. | Z3 — zvezdasto zatvaranje DKA | 1.5h |
| sub 21. | **Z4 + Z12** — gramatike, suvišni neterminali, dvosmislenost | 4.5h |
| ned 22. | **Z7** — LR(0) automat, SLR(1) tabela, rad parsera | 4.5h |
| pon 23. | Z8 — LALR(1), razlika SLR vs LALR | 1.5h |
| uto 24. | Z5 + Z6 — potisni automati | 1.5h |
| sre 25. | Z9 — panic mode (običan i poboljšani) | 1.5h |
| čet 26. | **probni K** (Z1, Z4, Z7) na 90 min + analiza | 1.5h |
| pet 27. | analiza grešaka, najslabija tema, ceo `K1-cheatsheet.md` | 1.5h |
| sub 28. | **PP1 K** | |

Z11 (konačni procesor) — samo ako ostane vremena; **prvi na odsecanje**, pa Z9.

Pravilo: svaki zadatak prvo na papiru bez beleški, pa uporedi sa `vezbanje-resenja.md`. Provere se rade na vreme (90 min), ne u delovima.

## Projekat (PP1) — pravi cilj

- Postavka za januarski rok prošle godine izašla je **31.12.**; odbrana je posle roka predaje, preko veb forme.
- Odbranjen projekat je **uslov za polaganje predmeta**; odbrane se organizuju u svakom ispitnom roku.
- **Decembar = alati, ne kod:** JFlex, CUP, AST-CUP, raspakuj `PrimerDomaceg_*AST.zip` i `calc.zip`, pročitaj specifikaciju MikroJave. Kad postavka izađe, ne trošiš prve večeri na instalaciju.

## Parkirano: IS i PS

Ne dirati do decembra. Beleške ostaju u `courses/`, ništa se ne gubi.

Matematika poena (proveriti u studentskom servisu):

| Predmet | Bez kolokvijuma | Zaključak |
|---|---|---|
| **IS** | `ispit 30 + projekat 20 = 50`, a prolaz je **min. 51** | **nemoguće položiti** bez bar jednog kolokvijuma |
| **PS** | `ispit 30 + projekat 30 = 60` → ocena 6; bez projekta 42.8 → pad | moguće samo sa projektom i samo za 6 |

Zato je realnije da se IS i PS upišu ponovo sa kolokvijumima, nego da se polažu u februaru bez njih.

## Otvorena pitanja (profesor / studentski servis)

1. **Projekat:** može li se predati i braniti u januarskom roku s obzirom na status dopunskog ispita? Kako se prijavljujem ako nema redovne prijave? *(najvažnije — pita se u novembru, ne u januaru)*
2. **IS/PS:** da li se mogu polagati u februaru bez kolokvijuma i šta se dešava sa tih 40–50% poena?
3. **K od 28.11.:** priznaje li se ako ispit polažem u januaru? *(po pravilima da — isti ili naredni rok)*
4. **Satnica K** — kolona „Termin" u servisu je prazna.

## Checklist

- [x] Datumi i dani u nedelji provereni (PP1 subota 28.11.)
- [x] Istraženi rokovi projekata (nijedan pre kolokvijuma)
- [x] Novi plan: jedan kolokvijum, sve PP1 teme
- [x] Zvanični obim od asistenta (20.11.) — P6/Z10 otpada
- [ ] Pitati profesora/asistente za projekat u januarskom roku
- [ ] Proveriti u servisu: IS/PS bez kolokvijuma
- [ ] Satnica PP1 K
- [ ] PP1: Z1, Z2 ✅ · Z3, Z4, Z5, Z6, Z7, Z8, Z9, Z12 · Z11 ako ostane
- [ ] Decembar: alati za projekat (JFlex, CUP, AST-CUP, Mikrojava)
