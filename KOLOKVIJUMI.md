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

## Plan pripreme za K (8–28.11.)

Sve teme, ne samo tri najverovatnije — vremena sada ima.

### Nedelja 1 (8–15.11., ~15h) — leksika i automati

| Dan | Šta |
|---|---|
| ned 8. | `01` beleška, sekcija 2 (algoritmi) |
| pon 9. | Z1: (c) DKA, (d) minimizacija |
| uto 10. | Z2 (Tompson + NKA→DKA + minimizacija) |
| sre 11. | Z3 (zvezdasto zatvaranje DKA) |
| čet 12. | Z4 (gramatike) |
| pet 13. | Z11 (konačni procesor) |
| sub 14. | ponovi Z1–Z4 bez gledanja rešenja |
| ned 15. | Z12 (suvišni neterminali) + `K1-cheatsheet.md` §1–3 |

### Nedelja 2 (16–22.11., ~15h) — potisni automati i LR

| Dan | Šta |
|---|---|
| pon 16. | `04` beleška: rad automata + projektovanje |
| uto 17. | Z5 (PDA za `aⁿbᵐcᵏ`, m=n+k) |
| sre 18. | Z6 (PDA sa negacijama, suma = 0) |
| čet 19. | `05` beleška: LR(0), closure, goto |
| pet 20. | Z7 (rekonstrukcija LR(0) iz tabela, SLR(1)) |
| sub 21. | Z8 (SLR(1) vs LALR(1)) |
| ned 22. | ponovi Z5–Z8, pa `K1-cheatsheet.md` §4–5 |

### Nedelja 3 (23–27.11., ~8h) — top-down, oporavak, provere

| Dan | Šta |
|---|---|
| pon 23. | `07` + Z10 (FIRST/FOLLOW, LL(1), rekurzivni spust) |
| uto 24. | `06` + Z9 (panic mode, običan i poboljšani) |
| sre 25. | **probni K #1** (Z1, Z4, Z7) na 90 min + analiza |
| čet 26. | **probni K #2** (Z2, Z6, Z8) na 90 min + analiza |
| pet 27. | **probni K #3** (Z3, Z5, Z10) na 90 min + ceo `K1-cheatsheet.md` |
| sub 28. | **PP1 K** |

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
- [ ] Pitati profesora/asistente za projekat u januarskom roku
- [ ] Proveriti u servisu: IS/PS bez kolokvijuma
- [ ] Satnica PP1 K
- [ ] PP1: Z1–Z12 + tri probna kolokvijuma
- [ ] Decembar: alati za projekat (JFlex, CUP, AST-CUP, Mikrojava)
