# Zadatak 1: specifikacija sistema

Ovde su sve odluke na kojima stoji dokument za Zadatak 1. Rok predaje je 10.12.2026.

Oznaka [T] znači da pravilo piše u tekstu zadatka. Oznaka [O] znači da je to naša odluka. Svaka [O] stavka u dokumentu ide među pretpostavke, sa obrazloženjem iz kolone Zašto. Ta obrazloženja su i odgovori za usmenu odbranu.

## 0. Cilj

Sistem vodi iznajmljivanje tehničke opreme fakulteta od rezervacije do vraćanja. Rešava tri problema: dvostruko izdavanje iste opreme, nejasan obračun vremena korišćenja i nedostatak dokaza o stanju opreme pri vraćanju.

## 1. Podaci u sistemu

- Nalog: ime, prezime, telefon, email, korisničko ime, lozinka, uloga. Uloge su Korisnik i Administrator.
- Oprema: naziv, tip, opis, cena po satu u dinarima, fotografija, status, QR kod.
- Iznajmljivanje: oprema, korisnik, rezervisani početak i kraj, cena po satu zapamćena pri rezervaciji, stvarni početak, stvarni kraj, iznos, fotografije sa vraćanja, stanje, razlog otkazivanja, napomena administratora pri zatvaranju.
- Prijava problema: iznajmljivanje ili rezervacija iz koje je nastala, prethodno iznajmljivanje te opreme kad prijava nastane pre preuzimanja, opis, fotografija, vreme, stanje, odluka administratora.
- Obaveštenje: korisnik, tekst, vreme, da li je pročitano.
- Promena statusa: oprema, stari i novi status, razlog, vreme, administrator.
- Mesto za preuzimanje i vraćanje: naziv, QR kod.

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
| Rezervisano | korisnik pređe na slobodan primerak istog tipa, pravilo 35 | Rezervisano, na drugom primerku |
| Rezervisano | prođe rezervisani kraj bez preuzimanja, a oprema je bila na raspolaganju | Isteklo |
| Rezervisano | prođe rezervisani kraj, a prethodni korisnik nije vratio opremu | Otkazano, razlog oprema nije vraćena |
| Aktivno | korisnik evidentira vraćanje sa fotografijom | Završeno |
| Aktivno | administrator zatvori iznajmljivanje posle rezervisanog kraja, pravilo 28 | Zatvoreno |

Oprema ima status Dostupna, Na održavanju ili Isključena. Status menja samo administrator. Korisnik u katalogu vidi i rezerviše samo opremu sa statusom Dostupna. Zauzetost nije status, ona se čita iz kalendara. Svaku promenu statusa beleži istorija statusa, po pravilu 26.

Prijava problema je Nova dok je administrator ne obradi. Posle toga je Obrađena, sa jednom od tri odluke: bez mera, na održavanje, isključiti.

## 3. Pravila

### Termini

| # | Pravilo | Izvor | Zašto |
|---|---|---|---|
| 1 | Rezervacija je u celim satima, radnim danima od ponedeljka do petka, unutar jednog dana, između 08:00 i 20:00, najmanje 1 sat. Praznici se ne vode posebno. | [O] | Cena je po satu, a fakultet izdaje opremu u radno vreme. Kalendar postaje mreža od 12 termina po radnom danu. |
| 2 | Početak je u budućnosti, najviše 30 dana unapred. | [O] | Kalendar ima jasan kraj i niko ne blokira opremu mesecima unapred. |
| 3 | Termini iste opreme se ne preklapaju. | [T] | Primer u tekstu zadatka. |
| 4 | Korisnik u kalendaru vidi samo slobodno ili zauzeto, bez imena. | [O] | Privatnost drugih korisnika. |
| 5 | Korisnik može imati najviše 5 predstojećih rezervacija, i različitu opremu u istom terminu. Dok ima iznajmljivanje u prekoračenju, ne može da pravi nove rezervacije. | [O] | Kamera i mikrofon se uzimaju zajedno, ali jedan korisnik ne sme da zauzme svu opremu unapred, a onaj ko kasni ne dobija novu. |

### Preuzimanje i otkazivanje

| # | Pravilo | Izvor | Zašto |
|---|---|---|---|
| 6 | Korisnik potvrđuje preuzimanje najranije 1 sat pre rezervisanog početka, ali ne pre 08:00, a najkasnije do rezervisanog kraja. | [T] 1 sat, [O] 08:00 i gornja granica | Mesto za preuzimanje i vraćanje je dostupno od 08:00, a gornja granica zatvara rezervaciju koju niko nije preuzeo. |
| 7 | Preuzimanje nije moguće dok prethodni korisnik ne vrati opremu. | [O] | Rano preuzimanje ulazi u tuđi termin, a oprema tada fizički nije tu. |
| 8 | Nepreuzeta rezervacija posle rezervisanog kraja prelazi u Isteklo, bez naplate, ako je oprema bila na raspolaganju. Ako prethodnik nije vratio opremu, prelazi u Otkazano, sa razlogom oprema nije vraćena. | [O] | Naplaćuje se samo korišćenje, kazne su van opsega, a korisnik ne sme da izgleda kriv za tuđe kašnjenje. |
| 9 | Korisnik otkazuje rezervaciju dok je u stanju Rezervisano. Termin se oslobađa. | [O] | Bez otkazivanja bi nepreuzeti termini stajali zauzeti. |

Granični slučaj za odbranu: A ima rok u 15h, a B rezervaciju od 18h. U 15h B dobija upozorenje da oprema kasni i ponudu slobodnih primeraka istog tipa (pravilo 35). Ako A vrati opremu pre 18h, B dobija obaveštenje da je oprema tu. Ako A ne vrati opremu do kraja B-ovog termina, B-ova rezervacija prelazi u Otkazano, sa razlogom oprema nije vraćena. Administrator vidi prekoračenje i broj ugroženih rezervacija, zove A van sistema ili zatvara iznajmljivanje po pravilu 28.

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
| 15 | Vraćanje traži od 1 do 3 fotografije, snimljene kamerom telefona u trenutku vraćanja. Izbor iz galerije nije moguć. Bez fotografije se vraćanje ne završava. | [T] obaveza, [O] broj i kamera | Fotografija iz galerije može biti stara, pa ne bi bila dokaz. Jedna je dovoljna za dokaz, tri pokrivaju opremu iz više uglova. |
| 16 | Problem prijavljuje korisnik iz svog aktivnog ili završenog iznajmljivanja. Opis ima od 10 do 300 znakova, fotografija je jedna, oba su obavezna. | [T] sadržaj, [O] granice | Prijavu podnosi samo neko ko je opremu imao u rukama. |
| 17 | Prijava ne menja status opreme. Odlučuje administrator. | [T] | |

### Oprema

| # | Pravilo | Izvor | Zašto |
|---|---|---|---|
| 18 | Kad administrator promeni status iz Dostupna u Na održavanju ili Isključena, sistem otkazuje sve buduće rezervacije te opreme i obaveštava korisnike. Aktivno iznajmljivanje se završava normalno. | [O] | Inače bi korisnik došao po opremu koje nema. |
| 19 | Oprema se ne briše. Privremeno isključenje iz sistema je status Isključena, a administrator je može vratiti u Dostupna. | [O] | Istorija iznajmljivanja ostaje cela. |

### Nalozi

| # | Pravilo | Izvor | Zašto |
|---|---|---|---|
| 20 | Korisnik se registruje sam, samo sa emailom na domenu etf.bg.ac.rs ili student.etf.bg.ac.rs. Korisničko ime i email su jedinstveni. Korisničko ime se ne menja. | [T] registracija iz primera, [O] domen, jedinstvenost i nepromenljivost | Oprema je za zaposlene i studente fakulteta. Sistem ne potvrđuje da adresa pripada korisniku, jer slanje emaila nije u opsegu. Po korisničkom imenu se nalog prepoznaje u evidenciji, a dva naloga sa istim emailom ne mogu da se razlikuju pri kontaktu. |
| 21 | Administratorski nalog postoji unapred. Registracija administratora ne postoji. | [O] | Administratora postavlja fakultet. |
| 22 | Mobilna aplikacija prima samo naloge sa ulogom Korisnik, veb samo Administrator. | [T] | Tekst traži razdvojena ovlašćenja. |
| 23 | Lozinka ima najmanje 8 znakova. Promena traži trenutnu lozinku. | [O] | |

### Obaveštenja i podaci

| # | Pravilo | Izvor | Zašto |
|---|---|---|---|
| 24 | Svako obaveštenje stiže kao push obaveštenje na telefon i ostaje u listi u aplikaciji. Ako korisnik ne dozvoli push, obaveštenja su samo u listi. Vrste: početak i kraj iznajmljivanja; preuzimanje je moguće, sat pre početka, ali ne pre 08:00; podsetnik sat pre kraja, uz ponudu produženja; kašnjenje u trenutku kraja i zatim na svakih 30 minuta, u radno vreme, sa trajanjem kašnjenja i trenutnim iznosom; oprema kasni i oprema je vraćena, za korisnike sa kasnijom rezervacijom te opreme; istek; otkazivanje po pravilu 8 ili 18; zatvaranje po pravilu 28. Dok prethodnik kasni, korisnik sa rezervacijom te opreme za danas ili sutra odmah dobija upozorenje, a svaki drugi ga dobija kad mu počne vreme za preuzimanje, umesto obaveštenja da je preuzimanje moguće. Kad prethodnik vrati opremu, oni dobijaju obaveštenje da je oprema tu. | [T] početak i kraj, [O] ostalo | Korisnik treba da sazna za promenu pre nego što zakasni ili dođe uzalud, a obaveštenje samo u listi ne vidi dok ne otvori aplikaciju. Upozorenje za daleke rezervacije čeka njihov početak, da korisnik ne dobija obaveštenja nedeljama unapred. |
| 25 | Sistem ima jedan server sa bazom podataka. Mobilna i veb aplikacija su klijenti tog servera, rade preko njegovog API-ja i nemaju sopstvene kopije podataka. Sistem kreće od pripremljenog početnog skupa: oprema, administratorski nalog, primeri iznajmljivanja i prijava. | [O] | Zadatak kaže da baza nije neophodna, što znači da je dozvoljena. Sa jednim serverom korisnik i administrator vide isto stanje iste opreme. |

### Praćenje i kontrola

| # | Pravilo | Izvor | Zašto |
|---|---|---|---|
| 26 | Svaka promena statusa opreme ima razlog i ulazi u istoriju statusa te opreme, sa vremenom, starim i novim statusom i administratorom. Prvu stavku upisuje dodavanje opreme. Kad status menja odluka o prijavi, razlog je ta prijava. | [O] | Tekst traži praćenje opreme tokom održavanja, a sam status ne kaže zašto i koliko dugo je oprema bila van upotrebe. |
| 27 | Administrator vidi broj novih prijava i broj iznajmljivanja u prekoračenju odmah po prijavi na sistem i pri svakom otvaranju pregleda opreme ili liste prijava. Uz svako prekoračenje vidi koliko kasnijih rezervacija te opreme ono ugrožava. | [O] | Tekst traži brzu reakciju na prijave, a kašnjenje ugrožava sledeće korisnike. |
| 28 | Administrator može da zatvori aktivno iznajmljivanje koje je prekoračilo rezervisani kraj, uz obaveznu napomenu. Obračun ide do trenutka zatvaranja, a stanje postaje Zatvoreno, bez fotografija. | [O] | Izgubljena ili nevraćena oprema bi inače ostala u aktivnom iznajmljivanju zauvek, sa iznosom koji raste bez kraja. |
| 29 | Svaka stavka opreme je jedan fizički primerak. Više istih uređaja su posebne stavke, npr. Laptop Dell 1 i Laptop Dell 2. | [O] | Termin se vezuje za konkretan uređaj, pa samo tako zabrana preklapanja ima smisla. |
| 30 | Fizička predaja i prijem su bez administratora. Preuzimanje se potvrđuje skeniranjem QR nalepnice sa uređaja, a vraćanje skeniranjem QR koda na mestu za preuzimanje i vraćanje i fotografijama. | [T] korisnik sam potvrđuje, [O] QR kodovi | QR uređaja dokazuje da je korisnik uzeo baš taj primerak, a QR mesta da je pri vraćanju bio na fakultetu. Aplikacija ne može fizički da spreči krađu, ali uz pravilo 34 uvek se zna ko je opremu poslednji imao. |
| 31 | Sve vremenske provere i obračun rade po vremenu servera, a ne po satu telefona. | [O] | Pomeranjem sata na telefonu korisnik bi mogao da preuzme ranije ili da smanji iznos. |
| 32 | Istorija korisnika prikazuje i Otkazano i Isteklo, sa stanjem, bez trajanja i iznosa. | [O] | Korisnik kome je rezervacija istekla ili otkazana inače nema nikakav trag o njoj. |
| 33 | Sistem generiše QR kod pri dodavanju opreme, a administrator ga štampa i lepi na uređaj. Mesto za preuzimanje i vraćanje ima jedan stalni QR kod iz početnog skupa podataka. | [O] | Bez nalepnice nema preuzimanja, pa je svaki uređaj dobija odmah. |
| 34 | Korisnik može da prijavi problem iz rezervacije pre potvrde preuzimanja, kad oprema nije na mestu ili je oštećena. Prijava se vezuje i za poslednje prethodno iznajmljivanje te opreme. Posle prijave oštećenja korisnik može da preuzme opremu, a ako oprema nije na mestu, otkazuje bez posledica. | [O] | Sledeći korisnik prvi vidi da li je prethodnik zaista vratio opremu, a prijava ga štiti od tuđe štete. |
| 35 | Dok prethodni korisnik kasni, korisnik može da prebaci rezervaciju na slobodan primerak istog tipa u istom terminu, po ceni tog primerka u trenutku zamene. Stari termin se oslobađa, a novi zauzima u istom koraku. | [O] | Korisnik ne gubi termin zbog tuđeg kašnjenja. |
| 36 | Mesto za preuzimanje i vraćanje je dostupno u radno vreme. Kašnjenje se naplaćuje i van radnog vremena, a podsetnici o kašnjenju se tada ne šalju. | [O] | Cena prati vreme korišćenja, a oprema je kod korisnika i noću i vikendom. Podsetnik u vreme kad vraćanje nije moguće ništa ne menja. |
| 37 | Oprema se čuva na jednom mestu za preuzimanje i vraćanje na fakultetu. Mesto je dostupno u radno vreme i ima pokrivenost mrežom fakulteta. | [O] | Korisnik zna gde da ide, a preuzimanje i vraćanje traže vezu sa serverom. |
| 38 | Bez veze sa serverom nijedna akcija se ne izvršava, a sistem kaže da veze nema. | [O] | Ništa se ne beleži napola, na primer vraćanje bez kraja obračuna. |
| 39 | Pre rezervisanog kraja korisnik može da produži aktivno iznajmljivanje u celim satima, ako su sledeći sati te opreme slobodni, najkasnije do 20:00. U prekoračenju produženje nije moguće. | [O] | Kome treba više vremena ne kasni i ne blokira nikoga, a prekoračenje ne može naknadno da postane produženje. |
| 40 | Interfejs je na srpskom jeziku, latinicom. | [O] | Korisnici su studenti i zaposleni fakulteta. Višejezičnost je van opsega. |
| 41 | Mobilna aplikacija zahteva telefon sa kamerom i internet vezom. | [O] | Preuzimanje i vraćanje se potvrđuju QR kodom i fotografijama. |

### Provere unosa

- Ime i prezime su obavezni.
- Telefon ima od 9 do 15 cifara, sa opcionim znakom + na početku.
- Email ima oblik ime@domen.
- Korisničko ime ima od 3 do 20 znakova: slova, cifre i donja crta.
- Cena po satu je ceo broj veći od 0.
- Fotografija koja se bira iz datoteka je JPG ili PNG. Fotografije pri vraćanju se snimaju kamerom. Svaka fotografija ima najviše 5 MB.
- Razlog promene statusa i napomena pri zatvaranju imaju od 5 do 200 znakova.

## 4. Funkcionalnosti

Ukupno 29. U dokumentu svaka dobija format Funkcionalnost, Podaci, Opis. Kolone Uspeh i Greške su građa za Opis.

### Mobilna aplikacija, uloga Korisnik

| # | Funkcionalnost | Podaci | Uspeh | Greške |
|---|---|---|---|---|
| M1 | Registracija | ime, prezime, telefon, email, korisničko ime, lozinka, potvrda lozinke | sistem kreira nalog i otvara prijavu | prazno polje, neispravan email ili telefon, email van fakultetskog domena, zauzeto korisničko ime ili email, kratka lozinka, lozinke se razlikuju |
| M2 | Prijava | korisničko ime, lozinka | otvara se katalog | prazno polje, pogrešni podaci, nalog administratora |
| M3 | Odjava | nema | otvara se prijava | nema |
| M4 | Izmena profila | ime, prezime, telefon, email | sistem čuva izmene i potvrđuje | prazno ili neispravno polje, email van fakultetskog domena, email koji koristi drugi nalog |
| M5 | Promena lozinke | trenutna lozinka, nova, potvrda nove | sistem čuva novu lozinku | pogrešna trenutna, kratka nova, potvrda se razlikuje |
| M6 | Katalog opreme | pretraga po nazivu, filter po tipu, filter po terminu | lista sa fotografijom i nazivom; uz termin samo oprema slobodna u celom terminu | termin ne poštuje pravila 1 i 2, nema rezultata |
| M7 | Detalji opreme i kalendar | izabrani dan | tip, opis, cena po satu, slobodni i zauzeti termini tog dana; subota i nedelja nemaju termine | nema |
| M8 | Rezervacija | dan, početni i krajnji sat | sistem zauzima termin, prikazuje procenu cene i dodaje rezervaciju u listu | neradni dan, termin u prošlosti, termin zauzet, i kad ga drugi korisnik potvrdi istovremeno, oprema u međuvremenu povučena, već 5 predstojećih rezervacija, korisnik kasni sa vraćanjem |
| M9 | Moje rezervacije, otkazivanje i zamena primerka | izabrana rezervacija, izabrani zamenski primerak | lista predstojećih rezervacija sa upozorenjem kad oprema kasni; otkazivanje uz potvrdu oslobađa termin; zamena prebacuje rezervaciju na slobodan primerak istog tipa | nema slobodnog primerka, primerak je u međuvremenu zauzet |
| M10 | Potvrda preuzimanja | izabrana rezervacija, QR kod sa uređaja | sistem beleži početak, stanje je Aktivno, stiže obaveštenje | prerano, oprema još nije vraćena, kod drugog uređaja ili neprepoznat kod, nema dozvole za kameru, nema veze sa serverom |
| M11 | Aktivno iznajmljivanje i produženje | novi kraj pri produženju | oprema, početak, trajanje, trenutni iznos, rezervisani kraj, oznaka prekoračenja; produženje pomera rezervisani kraj | sledeći sat je zauzet, kraj posle 20:00, iznajmljivanje je već u prekoračenju |
| M12 | Vraćanje opreme | QR kod mesta za preuzimanje i vraćanje, 1 do 3 fotografije snimljene kamerom | sistem beleži kraj, računa konačan iznos, stanje je Završeno, stiže obaveštenje; korisnici sa ugroženom rezervacijom dobijaju obaveštenje da je oprema vraćena | kod nije kod mesta za preuzimanje i vraćanje, nema fotografije, nema dozvole za kameru |
| M13 | Istorija iznajmljivanja | nema | sve stavke koje nisu u toku, sa stanjem; Završeno i Zatvoreno sa datumom, trajanjem i cenom, Otkazano i Isteklo sa rezervisanim terminom | prazna istorija, sistem to kaže |
| M14 | Obaveštenja | nema | push obaveštenja i lista u aplikaciji, sve vrste iz pravila 24, nepročitana su označena | nema dozvole za push, obaveštenja su samo u listi |
| M15 | Prijava problema | opis, fotografija | sistem čuva prijavu, vezuje je za iznajmljivanje ili rezervaciju i za prethodno iznajmljivanje, potvrđuje | kratak opis, nema fotografije |

### Veb aplikacija, uloga Administrator

| # | Funkcionalnost | Podaci | Uspeh | Greške |
|---|---|---|---|---|
| V1 | Prijava | korisničko ime, lozinka | otvara se pregled opreme, uz broj novih prijava i broj iznajmljivanja u prekoračenju | prazno polje, pogrešni podaci, nalog korisnika |
| V2 | Odjava | nema | otvara se prijava | nema |
| V3 | Izmena profila | ime, prezime, telefon, email | sistem čuva izmene i potvrđuje | prazno ili neispravno polje, email koji koristi drugi nalog |
| V4 | Promena lozinke | trenutna lozinka, nova, potvrda nove | sistem čuva novu lozinku | pogrešna trenutna, kratka nova, potvrda se razlikuje |
| V5 | Pregled opreme | pretraga po nazivu, filter po tipu i statusu | tabela sve opreme sa statusom | nema rezultata |
| V6 | Dodavanje opreme | naziv, tip, opis, cena po satu, fotografija | oprema ulazi u sistem sa statusom Dostupna, sistem generiše QR kod za štampu | prazno polje, neispravna cena, pogrešan format fotografije |
| V7 | Izmena opreme | isti podaci kao V6 | sistem čuva izmene, nova cena važi za nove rezervacije | iste kao V6 |
| V8 | Promena statusa opreme | novi status, razlog | sistem pre potvrde prikaže koliko rezervacija otkazuje, zatim menja status i upisuje promenu u istoriju | razlog nije unet ili je van dužine |
| V9 | Pregled iznajmljivanja | filter po stanju, opremi i korisniku | korisnik, oprema, početak, kraj, iznos, stanje, prekoračenje i broj ugroženih rezervacija | nema rezultata |
| V10 | Detalj iznajmljivanja | izabrano iznajmljivanje | podaci korisnika, vremena, konačan obračun, fotografije sa vraćanja, povezane prijave | nema |
| V11 | Kalendar rezervacija | dan ili nedelja, filter po opremi | sve rezervacije i iznajmljivanja u vremenskoj mreži | nema |
| V12 | Prijave problema | izabrana prijava, odluka | broj novih prijava je vidljiv odmah, nove prijave su prve u listi, odluka zatvara prijavu i po potrebi menja status opreme po pravilu 18, sa prijavom kao razlogom | nema |
| V13 | Detalj opreme i istorija statusa | izabrana oprema | podaci, trenutni status, sve promene statusa sa razlogom, prijave za tu opremu, QR kod za ponovnu štampu | nema |
| V14 | Zatvaranje iznajmljivanja | izabrano iznajmljivanje, napomena | stanje Zatvoreno, obračun do trenutka zatvaranja, korisnik dobija obaveštenje | iznajmljivanje nije prekoračilo kraj, napomena nije uneta ili je van dužine |

## 5. Van opsega

Dokument traži najmanje 3. Stavke 6, 7 i 8 su iz primera u tekstu zadatka, pa su prve četiri jače jer su naše.

1. Plaćanje kroz aplikaciju. Sistem računa iznos, a korisnik plaća na fakultetu. Sistem ne vodi evidenciju da li je iznos plaćen.
2. Oporavak zaboravljene lozinke.
3. Upravljanje korisničkim nalozima od strane administratora.
4. Kazne za kašnjenje i nepreuzimanje.
5. Praćenje statusa prijave od strane korisnika.
6. Email i SMS obaveštenja.
7. Čet sa administratorom.
8. LLM predlozi termina i opisa prijave.
9. Brisanje sopstvenog naloga.
10. Planirano održavanje unapred. Administrator menja status kad oprema stvarno ide na održavanje.
11. Izmena termina rezervacije. Termin se menja otkazivanjem i novom rezervacijom.
12. Višejezičnost interfejsa.

## 6. Dva toka za dokument

Tok 1, korisnik iznajmljuje kameru. Korisnik se prijavi, u katalogu filtrira tip kamera i otvori detalje. U kalendaru izabere sutrašnji radni dan i rezerviše od 10 do 13. Sutradan u 9:00 dobije obaveštenje da je preuzimanje moguće. U 9:40 skenira QR nalepnicu sa kamere i dobije obaveštenje o početku. Tokom korišćenja prati trajanje i iznos, a u 12:00 dobije podsetnik da ima još sat vremena, uz ponudu produženja. U 12:50 na mestu za preuzimanje i vraćanje skenira QR kod mesta i snimi dve fotografije. Sistem prikaže konačan iznos od 950 din i pošalje obaveštenje o završetku. Iznajmljivanje je u istoriji sa trajanjem 3 h 10 min.

Tok 2, administrator šalje mikrofon na održavanje. Administrator se prijavi na veb i otvori prijave problema. Otvori novu prijavu za mikrofon, pročita opis i pogleda fotografiju. Iz prijave otvori povezano iznajmljivanje i fotografije sa vraćanja. Izabere odluku na održavanje. Sistem prikaže da otkazuje 2 buduće rezervacije. Administrator potvrdi. Mikrofon dobija status Na održavanju, prijava postaje Obrađena, a oba korisnika dobijaju obaveštenje o otkazivanju.

## 7. Odluke potvrđene bez asistenta

1. **Obračun po minutu** (pravila 11 i 13) ostaje. Iznos je cena po satu puta sati, samo preciznije, pa je zaokruživanje po minutu prihvatljivo.
2. **Tehnologija je slobodna.** Mobilna i veb aplikacija mogu biti šta god izaberemo, pod uslovom da se obrazloži na odbrani.
3. **Server sa bazom podataka** (pravilo 25). Radimo standardnu arhitekturu: jedan server sa bazom, a veb i mobilna aplikacija su njegovi klijenti.

## 8. Šta je promenjeno u odnosu na prvi predlog

- Rok za preuzimanje je rezervisani kraj, a ne 30 minuta posle početka. Sa 30 minuta bi rezervacija istekla korisniku kome prethodnik kasni sa vraćanjem.
- Novo pravilo 7. Rano preuzimanje i susedna rezervacija su se sudarali.
- Novo pravilo 12 o zapamćenoj ceni i pravilo 18 o budućim rezervacijama povučene opreme.
- Status Zauzeta je izbačen, zauzetost se čita iz kalendara.
- Termini su celi sati u radno vreme. Prvi predlog nije rekao kakav je oblik termina, a od toga zavisi ceo kalendar.
- Katalog prikazuje samo opremu sa statusom Dostupna, jer tekst kaže da korisnik pregleda dostupnu opremu.
- Dodat je spisak svih 27 funkcionalnosti sa podacima i greškama.

Dopuna od 19.11.2026: prvo tumačenje teksta je bilo da se podaci čuvaju lokalno, bez baze. Tekst kaže samo da baza nije neophodna, pa je dozvoljena. Pravilo 25 sada uvodi server sa bazom.

Dopuna od 19.11.2026, posle pregleda graničnih slučajeva: pravila 26 do 32, izmene pravila 1, 15, 20 i 24, novo stanje Zatvoreno i funkcionalnosti V13 i V14.

Dopuna od 20.11.2026: QR kod uređaja pri preuzimanju i QR kod mesta pri vraćanju, upozorenje i zamena primerka kad prethodnik kasni, podsetnici pre kraja i tokom kašnjenja kao push obaveštenja, prijava problema pre preuzimanja. Pravila 33 do 36, izmene pravila 8, 24, 27 i 30.

Dopuna od 20.11.2026, posle drugog pregleda: jedno mesto za preuzimanje i vraćanje, preuzimanje ne pre 08:00, upozorenje i za rezervacije narednih dana, rad bez veze, produženje, filter po terminu, najviše 5 rezervacija, fakultetski email, jezik, telefon sa kamerom, fotografija do 5 MB. Pravila 37 do 41, izmene pravila 5, 6, 20 i 24, četiri nove stavke van opsega.

## 9. Gde šta ide u dokumentu

| Celina dokumenta | Građa |
|---|---|
| Cilj | odeljak 0 |
| Opseg | nazivi iz odeljka 4, zatim odeljak 5 |
| Korisnici i uloge | odeljak 4 po ulogama, pravila 20 do 22 |
| Ograničenja i pretpostavke | sva pravila sa oznakom [O], sa obrazloženjem |
| Tok korišćenja | odeljak 6 |
| Opis funkcionalnosti | odeljak 4, uz pravila iz odeljka 3 i provere unosa |
