# Kolokvijumi — jesenji semestar 2026/27

## NOVO (17.12.2026.): PP1 drugi kolokvijum

Servis, „Kolokvijumi 2 СИ 2026/27" (prijava 5.12., period 20–26.12.):

| Predmet | Šifra | Datum | Termin |
|---|---|---|---|
| Programski prevodioci 1 | 13С114ПП1 (nast. grupa 1) | **23.12.2026. (sreda)** | **19:00** |

- Do kolokvijuma je **6 dana** od danas.
- **Gradivo K2 nije potvrđeno.** Pretpostavka: ono što nije bilo u K od 28.11., tj. top-down (P6/V6, FIRST/FOLLOW, LL(1), rekurzivni spust), verovatno i sintaksno-upravljano prevođenje. Pitati asistente (Mihajlo) pre nego što krenem da učim.
- **Šifra je 13S (SI), ne 13E (IR)** kako piše u `courses/pp1-.../README.md`. Zato za vežbanje važe i `13S114PP1_K2` i stari `*_k2_*` fajlovi iz `materijali/kolokvijumi/`, ne samo IR varijanta.
- Beleška 07 (FIRST/FOLLOW/LL(1)/rekurzivni spust) je već napisana, a ranije je bila preskočena sa Z10.
- Lokacija nije u servisu (kolona „Poruka" prazna). Proveriti.

### Šta je istorijski bilo na SI K2 (8 pročitanih: 2012, 2015–2019, nadoknada 2021)

Uvek isto: **top-down (FIRST/FOLLOW/SELECT, LL(1), rekurzivni spust, često i obrnuto: iz koda parsera u gramatiku)**, **atributivna gramatika kao tekstualni zadatak** i **jedan LR zadatak** (LR(0)/SLR/LALR). Novije proverio na SI Wiki: **K2 2019** (parser→gramatika, LR(0)/SLR/LALR sa predikcionim skupovima, atributi za najdužu neopadajuću sekvencu), **K2 jan 2021** (lista identifikatora: gramatika, LL(1), atributi; LR(0)/SLR), **K2 2022** (LR(0) tabele→automat→gramatika→FOLLOW; dopuna rekurzivnog spusta i LL(1) transformacija; atributi za širinu binarnog stabla na nivou). K 2023 je bio jedan kolokvijum (PDA, regex + metoda pozicija, LALR). Mikrojava, tabela simbola, JFlex/CUP pisanje i generisanje koda se ni na jednom nisu pojavili. **LR je dakle bio na svakom proverenom K2 i jedan je od tri stuba, ne osiguranje.** Projekat 2026/27 (postavljen 2.12.2026.) je kompajler za Mikrojavu, ali nijedan stari K2 nije tražio gradivo koje se uči kroz projekat. Moguće je da ove godine profesor to menja, ali nema dokaza.

### Plan 17–23.12. (radni dani ~1–1.5h, vikend je glavno vreme, ukupno ~14h)

Realna raspoloživost: čet i pet skoro ništa, **sub i ned su glavni dani**, pon–sre kratko. Tri stuba su top-down, atributi i LR. CUP/AST i Mikrojava ispadaju.

| Dan | Vreme | Šta | Izvor |
|---|---|---|---|
| čet 17.12. | 0–30 min | Samo pogledati, ako stigneš: prelistati `beleske/07`. Asistente ne pitamo, radimo po istorijskom obrascu | `beleske/07` |
| pet 18.12. | ~1h | Top-down 1: FIRST/FOLLOW/SELECT na jednoj gramatici, na papiru | Z10 iz `zadaci/vezbanje.md` |
| **sub 19.12.** | ~5h | **Top-down 2:** leva rekurzija, faktorizacija, provera LL(1), rekurzivni spust iz gramatike i obrnuto (iz koda u gramatiku). Posle pauze: **atributi 1:** S/L-atributi, atributno stablo, dodavanje atributa gramatici | `PP1_P08.pdf`, K2 2019/20 zad. 1, K2 2015/16 zad. 1–2, `PP1_P07.pdf` |
| **ned 20.12.** | ~5h | **Atributi + rekurzivni spust zajedno:** preimenovanje atributa, parser sa atributima, provera L-atributivnosti. Pisanje `beleske/08` ide uz ovo. Na kraju prvi pokušaj celog K2 zadatka na vreme | `PP1_P07a.pdf`, `ATGramatike.rar`, K2 2012/13 zad. 1, K2 2017/18 zad. 1 |
| pon 21.12. | ~1.5h | **LR:** jedan zadatak iz gramatike (SLR i LALR tabela) i jedan obrnuto, iz tabele nazad u automat i gramatiku (kao K2 2022) | `beleske/05`, K2 2019/20 zad. 2, K2 jan 2021 zad. 2, K2 2022 zad. 1 |
| uto 22.12. | ~1.5h | Ponoviti grešaka iz nedeljnog pokušaja, najslabiju temu. Ne počinjati nove | |
| sre 23.12. | ≤30 min | Samo cheatsheet recepata. **K2 u 19:00** | |

Ako ispadne vikend (nema 5+5h), seče se dubina: prvo atributi uz rekurzivni spust (ostaje dodavanje atributa i atributno stablo). Sva tri stuba ostaju, jer su na svakom proverenom K2. LR je već rađen za K1 (`beleske/05`), pa je tu najmanje novog posla.

Pravilo isto kao pre: prvo na papiru bez beleški, pa uporedi. Gradivo K2 ostaje pretpostavka (nije potvrđeno), a plan ne zavisi od potvrde.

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
