# Zadatak 1: specifikacija sistema

Ovde su sve odluke na kojima stoji dokument za Zadatak 1. Rok predaje je 10.12.2026.

Oznaka [T] znači da pravilo piše u tekstu zadatka. Oznaka [O] znači da je to naša odluka. Svaka [O] stavka u dokumentu ide među pretpostavke, sa obrazloženjem iz kolone Zašto. Ta obrazloženja su i odgovori za usmenu odbranu.

## 0. Cilj

Sistem vodi iznajmljivanje tehničke opreme fakulteta od rezervacije do vraćanja. Rešava tri problema: dvostruko izdavanje iste opreme, nejasan obračun vremena korišćenja i nedostatak dokaza o stanju opreme pri vraćanju.

## 1. Podaci u sistemu

- Nalog: ime, prezime, telefon, email, korisničko ime, lozinka, uloga. Uloge su Korisnik i Administrator.
- Oprema: naziv, tip, opis, cena po satu u dinarima, fotografija, status.
- Iznajmljivanje: oprema, korisnik, rezervisani početak i kraj, cena po satu zapamćena pri rezervaciji, stvarni početak, stvarni kraj, iznos, fotografije sa vraćanja, stanje.
- Prijava problema: iznajmljivanje iz kog je nastala, opis, fotografija, vreme, stanje, odluka administratora.
- Obaveštenje: korisnik, tekst, vreme, da li je pročitano.

Rezervacija i iznajmljivanje su isti zapis u različitim stanjima. Kalendar, istorija i obračun tako čitaju sa jednog mesta.

Tip opreme se bira sa liste: kamera, mikrofon, laptop, projektor, stativ, ostalo.

## 2. Stanja

Iznajmljivanje:

| Iz stanja | Događaj | U stanje |
|---|---|---|
| nema | korisnik rezerviše slobodan termin | Rezervisano |
| Rezervisano | korisnik potvrdi preuzimanje | Aktivno |
| Rezervisano | korisnik otkaže | Otkazano |
| Rezervisano | administrator povuče opremu po pravilu 18 | Otkazano |
| Rezervisano | prođe rezervisani kraj bez preuzimanja | Isteklo |
| Aktivno | korisnik evidentira vraćanje sa fotografijom | Završeno |

Oprema ima status Dostupna, Na održavanju ili Isključena. Status menja samo administrator. Korisnik u katalogu vidi i rezerviše samo opremu sa statusom Dostupna. Zauzetost nije status, ona se čita iz kalendara.

Prijava problema je Nova dok je administrator ne obradi. Posle toga je Obrađena, sa jednom od tri odluke: bez mera, na održavanje, isključiti.

## 3. Pravila

### Termini

| # | Pravilo | Izvor | Zašto |
|---|---|---|---|
| 1 | Rezervacija je u celim satima, unutar jednog dana, između 08:00 i 20:00, najmanje 1 sat. | [O] | Cena je po satu, a fakultet izdaje opremu u radno vreme. Kalendar postaje mreža od 12 termina po danu. |
| 2 | Početak je u budućnosti, najviše 30 dana unapred. | [O] | Kalendar ima jasan kraj i niko ne blokira opremu mesecima unapred. |
| 3 | Termini iste opreme se ne preklapaju. | [T] | Primer u tekstu zadatka. |
| 4 | Korisnik u kalendaru vidi samo slobodno ili zauzeto, bez imena. | [O] | Privatnost drugih korisnika. |
| 5 | Korisnik može imati više rezervacija, i različitu opremu u istom terminu. | [O] | Kamera i mikrofon se uzimaju zajedno. |

### Preuzimanje i otkazivanje

| # | Pravilo | Izvor | Zašto |
|---|---|---|---|
| 6 | Korisnik potvrđuje preuzimanje najranije 1 sat pre rezervisanog početka, najkasnije do rezervisanog kraja. | [T] donja granica, [O] gornja | Gornja granica zatvara rezervaciju koju niko nije preuzeo. |
| 7 | Preuzimanje nije moguće dok prethodni korisnik ne vrati opremu. | [O] | Rano preuzimanje ulazi u tuđi termin, a oprema tada fizički nije tu. |
| 8 | Nepreuzeta rezervacija posle rezervisanog kraja prelazi u Isteklo, bez naplate. | [O] | Naplaćuje se samo korišćenje. Kazne su van opsega. |
| 9 | Korisnik otkazuje rezervaciju dok je u stanju Rezervisano. Termin se oslobađa. | [O] | Bez otkazivanja bi nepreuzeti termini stajali zauzeti. |

Granični slučaj za odbranu: ako prethodnik ne vrati opremu do kraja sledećeg termina, i ta sledeća rezervacija ističe. Administrator vidi prekoračenje u pregledu iznajmljivanja i reaguje van sistema.

### Obračun

| # | Pravilo | Izvor | Zašto |
|---|---|---|---|
| 10 | Vreme korišćenja teče od potvrde preuzimanja do evidentiranja vraćanja. | [T] | |
| 11 | Iznos je cena po satu puta broj započetih minuta, podeljeno sa 60, zaokruženo na najbliži ceo dinar. | [O] | Tekst traži obračun po vremenu korišćenja i prikaz trenutnog iznosa. Minut je najmanja jedinica koju korisnik vidi na satu. |
| 12 | Važi cena iz trenutka rezervacije. Kasnija izmena cene ne dira postojeće rezervacije. | [O] | Korisnik plaća cenu koju je video kad je rezervisao. |
| 13 | Ako korisnik vrati opremu posle rezervisanog kraja, iznajmljivanje ostaje aktivno i obračun teče. Korisnik i administrator vide oznaku prekoračenja. | [O] | Tekst vezuje cenu za stvarno vreme, ne za rezervisano. |
| 14 | Ako korisnik vrati opremu ranije, ostatak termina se oslobađa. | [O] | Oprema ne stoji prazna. |

Primer: cena 300 din po satu, preuzimanje u 9:40, vraćanje u 12:50. To je 190 minuta, iznos je 300 × 190 / 60 = 950 din.

### Vraćanje i prijave

| # | Pravilo | Izvor | Zašto |
|---|---|---|---|
| 15 | Vraćanje traži od 1 do 3 fotografije. Bez fotografije se ne završava. | [T] obaveza, [O] broj | Jedna je dovoljna za dokaz, tri pokrivaju opremu iz više uglova. |
| 16 | Problem prijavljuje korisnik iz svog aktivnog ili završenog iznajmljivanja. Opis ima od 10 do 300 znakova, fotografija je jedna, oba su obavezna. | [T] sadržaj, [O] granice | Prijavu podnosi samo neko ko je opremu imao u rukama. |
| 17 | Prijava ne menja status opreme. Odlučuje administrator. | [T] | |

### Oprema

| # | Pravilo | Izvor | Zašto |
|---|---|---|---|
| 18 | Kad administrator promeni status iz Dostupna u Na održavanju ili Isključena, sistem otkazuje sve buduće rezervacije te opreme i obaveštava korisnike. Aktivno iznajmljivanje se završava normalno. | [O] | Inače bi korisnik došao po opremu koje nema. |
| 19 | Oprema se ne briše. Trajno povlačenje je status Isključena. | [O] | Istorija iznajmljivanja ostaje cela. |

### Nalozi

| # | Pravilo | Izvor | Zašto |
|---|---|---|---|
| 20 | Korisnik se registruje sam. Korisničko ime je jedinstveno i ne menja se. | [T] registracija iz primera, [O] nepromenljivost | Po korisničkom imenu se nalog prepoznaje u evidenciji. |
| 21 | Administratorski nalog postoji unapred. Registracija administratora ne postoji. | [O] | Administratora postavlja fakultet. |
| 22 | Mobilna aplikacija prima samo naloge sa ulogom Korisnik, veb samo Administrator. | [T] | Tekst traži razdvojena ovlašćenja. |
| 23 | Lozinka ima najmanje 8 znakova. Promena traži trenutnu lozinku. | [O] | |

### Obaveštenja i podaci

| # | Pravilo | Izvor | Zašto |
|---|---|---|---|
| 24 | Obaveštenja postoje samo u aplikaciji. Stižu za početak iznajmljivanja, kraj iznajmljivanja i otkazivanje po pravilu 18. Ostaju u listi. | [T] prva dva, [O] treće | Korisnik mora da sazna da mu je rezervacija otkazana. |
| 25 | Podaci se čuvaju lokalno, bez baze. Sistem kreće od pripremljenog početnog skupa: oprema, administratorski nalog, primeri iznajmljivanja i prijava. | [T] lokalno, [O] početni skup | Vidi pitanje 1 u odeljku 7. |

### Provere unosa

- Ime i prezime su obavezni.
- Telefon ima od 9 do 15 cifara, sa opcionim znakom + na početku.
- Email ima oblik ime@domen.
- Korisničko ime ima od 3 do 20 znakova: slova, cifre i donja crta.
- Cena po satu je ceo broj veći od 0.
- Fotografija je JPG ili PNG.

## 4. Funkcionalnosti

Ukupno 27. U dokumentu svaka dobija format Funkcionalnost, Podaci, Opis. Kolone Uspeh i Greške su građa za Opis.

### Mobilna aplikacija, uloga Korisnik

| # | Funkcionalnost | Podaci | Uspeh | Greške |
|---|---|---|---|---|
| M1 | Registracija | ime, prezime, telefon, email, korisničko ime, lozinka, potvrda lozinke | sistem kreira nalog i otvara prijavu | prazno polje, neispravan email ili telefon, zauzeto korisničko ime, kratka lozinka, lozinke se razlikuju |
| M2 | Prijava | korisničko ime, lozinka | otvara se katalog | prazno polje, pogrešni podaci, nalog administratora |
| M3 | Odjava | nema | otvara se prijava | nema |
| M4 | Izmena profila | ime, prezime, telefon, email | sistem čuva izmene i potvrđuje | prazno ili neispravno polje |
| M5 | Promena lozinke | trenutna lozinka, nova, potvrda nove | sistem čuva novu lozinku | pogrešna trenutna, kratka nova, potvrda se razlikuje |
| M6 | Katalog opreme | pretraga po nazivu, filter po tipu | lista sa fotografijom i nazivom | nema rezultata, sistem to kaže |
| M7 | Detalji opreme i kalendar | izabrani dan | tip, opis, cena po satu, slobodni i zauzeti termini tog dana | nema |
| M8 | Rezervacija | dan, početni i krajnji sat | sistem zauzima termin, prikazuje procenu cene i dodaje rezervaciju u listu | termin u prošlosti, termin zauzet, oprema u međuvremenu povučena |
| M9 | Moje rezervacije i otkazivanje | izabrana rezervacija | lista predstojećih rezervacija, otkazivanje uz potvrdu oslobađa termin | nema |
| M10 | Potvrda preuzimanja | izabrana rezervacija | sistem beleži početak, stanje je Aktivno, stiže obaveštenje | prerano, oprema još nije vraćena |
| M11 | Aktivno iznajmljivanje | nema | oprema, početak, trajanje, trenutni iznos, rezervisani kraj, oznaka prekoračenja | nema |
| M12 | Vraćanje opreme | 1 do 3 fotografije | sistem beleži kraj, računa konačan iznos, stanje je Završeno, stiže obaveštenje | nema fotografije |
| M13 | Istorija iznajmljivanja | nema | lista sa datumom, trajanjem i ukupnom cenom, detalj sa fotografijama | prazna istorija, sistem to kaže |
| M14 | Obaveštenja | nema | lista, nepročitana su označena | nema |
| M15 | Prijava problema | opis, fotografija | sistem čuva prijavu i potvrđuje | kratak opis, nema fotografije |

### Veb aplikacija, uloga Administrator

| # | Funkcionalnost | Podaci | Uspeh | Greške |
|---|---|---|---|---|
| V1 | Prijava | korisničko ime, lozinka | otvara se pregled opreme | prazno polje, pogrešni podaci, nalog korisnika |
| V2 | Odjava | nema | otvara se prijava | nema |
| V3 | Izmena profila | ime, prezime, telefon, email | sistem čuva izmene i potvrđuje | prazno ili neispravno polje |
| V4 | Promena lozinke | trenutna lozinka, nova, potvrda nove | sistem čuva novu lozinku | pogrešna trenutna, kratka nova, potvrda se razlikuje |
| V5 | Pregled opreme | pretraga po nazivu, filter po tipu i statusu | tabela sve opreme sa statusom | nema rezultata |
| V6 | Dodavanje opreme | naziv, tip, opis, cena po satu, fotografija | oprema ulazi u sistem sa statusom Dostupna | prazno polje, neispravna cena, pogrešan format fotografije |
| V7 | Izmena opreme | isti podaci kao V6 | sistem čuva izmene, nova cena važi za nove rezervacije | iste kao V6 |
| V8 | Promena statusa opreme | novi status | sistem pre potvrde prikaže koliko rezervacija otkazuje, zatim menja status | nema |
| V9 | Pregled iznajmljivanja | filter po stanju, opremi i korisniku | tabela: korisnik, oprema, početak, kraj, iznos, stanje, prekoračenje | nema rezultata |
| V10 | Detalj iznajmljivanja | izabrano iznajmljivanje | podaci korisnika, vremena, konačan obračun, fotografije sa vraćanja, povezane prijave | nema |
| V11 | Kalendar rezervacija | dan ili nedelja, filter po opremi | sve rezervacije i iznajmljivanja u vremenskoj mreži | nema |
| V12 | Prijave problema | izabrana prijava, odluka | nove prijave su na vrhu liste, detalj ima opis i fotografiju, odluka zatvara prijavu i po potrebi menja status opreme po pravilu 18 | nema |

## 5. Van opsega

Dokument traži najmanje 3. Stavke 6, 7 i 8 su iz primera u tekstu zadatka, pa su prve četiri jače jer su naše.

1. Plaćanje kroz aplikaciju. Sistem računa iznos, a korisnik plaća na fakultetu.
2. Oporavak zaboravljene lozinke.
3. Upravljanje korisničkim nalozima od strane administratora.
4. Kazne za kašnjenje i nepreuzimanje.
5. Praćenje statusa prijave od strane korisnika.
6. Email, SMS i push obaveštenja.
7. Čet sa administratorom.
8. LLM predlozi termina i opisa prijave.

## 6. Dva toka za dokument

Tok 1, korisnik iznajmljuje kameru. Korisnik se prijavi, u katalogu filtrira tip kamera i otvori detalje. U kalendaru izabere sutrašnji dan i rezerviše od 10 do 13. Sutradan u 9:40 potvrdi preuzimanje i dobije obaveštenje o početku. Tokom korišćenja prati trajanje i iznos. U 12:50 evidentira vraćanje sa dve fotografije. Sistem prikaže konačan iznos od 950 din i pošalje obaveštenje o završetku. Iznajmljivanje je u istoriji sa trajanjem 3 h 10 min.

Tok 2, administrator šalje mikrofon na održavanje. Administrator se prijavi na veb i otvori prijave problema. Otvori novu prijavu za mikrofon, pročita opis i pogleda fotografiju. Iz prijave otvori povezano iznajmljivanje i fotografije sa vraćanja. Izabere odluku na održavanje. Sistem prikaže da otkazuje 2 buduće rezervacije. Administrator potvrdi. Mikrofon dobija status Na održavanju, prijava postaje Obrađena, a oba korisnika dobijaju obaveštenje o otkazivanju.

## 7. Pitanja za asistenta, do 1.12.

1. Da li mobilna i veb aplikacija moraju da dele podatke? Ako svaka čuva svoje lokalno, administrator ne vidi stvarne rezervacije sa telefona, nego početni skup. Dokument za Zadatak 1 ostaje isti u oba slučaja, ali Zadatak 3 nije.
2. Da li je obračun po minutu prihvatljiv, ili očekuju zaokruživanje na ceo sat?
3. Da li je izbor tehnologije slobodan? Tekst iz 2024/25 je to izričito dozvoljavao, ovogodišnji ga ne pominje.

## 8. Šta je promenjeno u odnosu na prvi predlog

- Rok za preuzimanje je rezervisani kraj, a ne 30 minuta posle početka. Sa 30 minuta bi rezervacija istekla korisniku kome prethodnik kasni sa vraćanjem.
- Novo pravilo 7. Rano preuzimanje i susedna rezervacija su se sudarali.
- Novo pravilo 12 o zapamćenoj ceni i pravilo 18 o budućim rezervacijama povučene opreme.
- Status Zauzeta je izbačen, zauzetost se čita iz kalendara.
- Termini su celi sati u radno vreme. Prvi predlog nije rekao kakav je oblik termina, a od toga zavisi ceo kalendar.
- Katalog prikazuje samo opremu sa statusom Dostupna, jer tekst kaže da korisnik pregleda dostupnu opremu.
- Dodat je spisak svih 27 funkcionalnosti sa podacima i greškama.

## 9. Gde šta ide u dokumentu

| Celina dokumenta | Građa |
|---|---|
| Cilj | odeljak 0 |
| Opseg | nazivi iz odeljka 4, zatim odeljak 5 |
| Korisnici i uloge | odeljak 4 po ulogama, pravila 20 do 22 |
| Ograničenja i pretpostavke | sva pravila sa oznakom [O], sa obrazloženjem |
| Tok korišćenja | odeljak 6 |
| Opis funkcionalnosti | odeljak 4, uz pravila iz odeljka 3 i provere unosa |
