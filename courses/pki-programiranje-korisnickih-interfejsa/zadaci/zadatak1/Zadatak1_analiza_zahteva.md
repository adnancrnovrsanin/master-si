# Zadatak 1: Analiza korisničkih zahteva iz ugla razvoja korisničkog interfejsa

- Predmet: Programiranje korisničkih interfejsa, 13M111PKI
- Školska godina: 2026/2027
- Student: Adnan Crnovršanin
- Broj indeksa: 3521/26

## 1. Cilj

Sistem vodi iznajmljivanje tehničke opreme fakulteta od rezervacije do vraćanja. Korisnik preko mobilne aplikacije bira opremu, rezerviše termin, preuzima opremu, prati trajanje i iznos i vraća opremu sa fotografijama. Administrator preko veb aplikacije vodi opremu, prati sva iznajmljivanja i odlučuje o prijavljenim problemima.

Sistem rešava tri problema. Prvi je dvostruko izdavanje iste opreme, koje kalendar sa zabranom preklapanja sprečava. Drugi je nejasan obračun vremena korišćenja, pa sistem sam beleži početak i kraj i računa iznos. Treći je nedostatak dokaza o stanju opreme pri vraćanju, pa je fotografija pri vraćanju obavezna.

## 2. Opseg

U opseg ulazi 29 funkcionalnosti, podeljenih na dve aplikacije.

Mobilna aplikacija, 15 funkcionalnosti za ulogu Korisnik:

1. Registracija
2. Prijava
3. Odjava
4. Izmena profila
5. Promena lozinke
6. Katalog opreme
7. Detalji opreme i kalendar
8. Rezervacija
9. Moje rezervacije, otkazivanje i zamena primerka
10. Potvrda preuzimanja
11. Aktivno iznajmljivanje i produženje
12. Vraćanje opreme
13. Istorija iznajmljivanja
14. Obaveštenja
15. Prijava problema

Veb aplikacija, 14 funkcionalnosti za ulogu Administrator:

1. Prijava
2. Odjava
3. Izmena profila
4. Promena lozinke
5. Pregled opreme
6. Dodavanje opreme
7. Izmena opreme
8. Promena statusa opreme
9. Pregled iznajmljivanja
10. Detalj iznajmljivanja
11. Kalendar rezervacija
12. Prijave problema
13. Detalj opreme i istorija statusa
14. Zatvaranje iznajmljivanja

U opseg ulaze i QR potvrda preuzimanja i vraćanja, push obaveštenja sa podsetnicima, produženje iznajmljivanja i pretraga opreme po slobodnom terminu, kao delovi navedenih funkcionalnosti.

Van opsega je dvanaest stavki:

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

## 3. Korisnici i uloge

Sistem ima dve uloge. Svaka ima jednu aplikaciju i nalog jedne uloge ne radi u aplikaciji druge. Obe aplikacije rade nad istim podacima, preko zajedničkog servera sa bazom podataka.

Korisnik koristi mobilnu aplikaciju. Registruje se sam, fakultetskim emailom. Može da menja svoje podatke i lozinku, da pretražuje katalog dostupne opreme, i po slobodnom terminu, i da vidi kalendar slobodnih i zauzetih termina, bez imena drugih korisnika. Može da rezerviše termin, da otkaže rezervaciju dok nije preuzeta, da pređe na drugi primerak kad prethodnik kasni, da potvrdi preuzimanje skeniranjem QR koda sa uređaja, da prati i produži aktivno iznajmljivanje, da vrati opremu na mestu za preuzimanje i vraćanje uz QR kod mesta i fotografije i da pregleda istoriju. Prima obaveštenja i podsetnike i prijavljuje problem iz svog iznajmljivanja, ili pre preuzimanja kad oprema nije na mestu ili je oštećena. Ne može da menja opremu, tuđe rezervacije ni status prijava.

Administrator koristi veb aplikaciju. Njegov nalog postoji unapred i ne može se registrovati. Može da menja svoje podatke i lozinku, da dodaje i menja opremu i da menja njen status. Vidi sva iznajmljivanja sa podacima o korisniku, vremenima, konačnim obračunom i fotografijama sa vraćanja. Pregleda kalendar svih rezervacija i donosi odluke o prijavljenim problemima. Za svaku opremu vidi istoriju promena statusa, a iznajmljivanje koje je prekoračilo kraj može da zatvori, na primer kad je oprema izgubljena. Ne rezerviše i ne preuzima opremu, ne briše opremu i ne upravlja tuđim nalozima.

## 4. Ograničenja i pretpostavke

### 4.1 Ograničenja

Ograničenja od 1 do 8 dolaze iz teksta zadatka. Ograničenja od 9 do 13 su definicije stanja, provere unosa i zahtev za telefon, koje uvodim da bi opisi funkcionalnosti bili precizni.

1. Sve funkcionalnosti sistema moraju da budu potpuno operativne, i u mobilnoj i u veb aplikaciji.
2. Termini iste opreme se ne preklapaju.
3. Korisnik potvrđuje preuzimanje najranije jedan sat pre rezervisanog početka.
4. Vreme korišćenja teče od potvrde preuzimanja do evidentiranja vraćanja.
5. Pri vraćanju opreme korisnik mora da priloži fotografiju. Bez fotografije iznajmljivanje se ne završava.
6. Problem se prijavljuje kratkim opisom i fotografijom. Prijava ne menja status opreme, o tome odlučuje administrator.
7. Mobilna aplikacija prima samo naloge sa ulogom Korisnik, a veb aplikacija samo naloge sa ulogom Administrator.
8. Korisnik dobija obaveštenja unutar aplikacije o početku i o završetku iznajmljivanja.
9. Rezervacija i iznajmljivanje se vode kao jedna stavka koja menja stanje. Stanja su Rezervisano, Aktivno, Završeno, Zatvoreno, Otkazano i Isteklo. Rezervisano prelazi u Aktivno, Otkazano ili Isteklo, a Aktivno u Završeno ili Zatvoreno.
10. Oprema ima status Dostupna, Na održavanju ili Isključena. Status menja samo administrator. Korisnik u katalogu vidi i rezerviše samo opremu sa statusom Dostupna. Zauzetost nije status, ona se čita iz kalendara.
11. Prijava problema je Nova dok je administrator ne obradi, a posle toga Obrađena, sa jednom od tri odluke, bez mera, na održavanje ili isključiti.
12. Provere unosa važe u obe aplikacije. Ime i prezime su obavezni. Telefon ima od 9 do 15 cifara, sa opcionim znakom + na početku. Email ima oblik ime@domen. Korisničko ime ima od 3 do 20 znakova, a dozvoljena su slova, cifre i donja crta. Cena po satu je ceo broj veći od 0. Fotografija koja se bira iz datoteka je JPG ili PNG. Svaka fotografija ima najviše 5 MB. Razlog promene statusa i napomena pri zatvaranju iznajmljivanja imaju od 5 do 200 znakova.
13. Mobilna aplikacija zahteva telefon sa kamerom i internet vezom, jer se preuzimanje i vraćanje potvrđuju QR kodom i fotografijama, a podaci su na serveru.

### 4.2 Pretpostavke

Zadatak je u ovim tačkama nepotpun, pa ih popunjavam sopstvenim odlukama. Uz svaku stoji obrazloženje.

#### Termini i rezervacije

1. Rezervacija je u celim satima, radnim danima od ponedeljka do petka, unutar jednog dana, između 08:00 i 20:00, i traje najmanje 1 sat. Praznici se ne vode posebno. Razlog je što je cena po satu, a fakultet izdaje opremu u radno vreme, pa svaki radni dan ima 12 termina od po jedan sat.
2. Početak rezervacije je u budućnosti, najviše 30 dana unapred. Razlog je što kalendar tako ima jasan kraj i niko ne blokira opremu mesecima unapred.
3. Korisnik u kalendaru vidi samo da je termin slobodan ili zauzet, bez imena. Razlog je privatnost drugih korisnika.
4. Korisnik može da rezerviše različitu opremu u istom terminu. Razlog je što se kamera i mikrofon obično uzimaju zajedno.
5. Korisnik može imati najviše 5 predstojećih rezervacija. Dok ima iznajmljivanje u prekoračenju, ne može da pravi nove rezervacije. Razlog je što bi jedan korisnik inače mogao da zauzme svu opremu unapred, a onaj ko kasni ne treba da dobija novu opremu.
6. Korisnik otkazuje rezervaciju dok je u stanju Rezervisano, a termin se tada oslobađa. Razlog je što bi bez otkazivanja nepreuzeti termini ostajali zauzeti.
7. Dok prethodni korisnik kasni, korisnik može da prebaci rezervaciju na slobodan primerak istog tipa u istom terminu, po ceni tog primerka u trenutku zamene. Razlog je što korisnik tako ne gubi termin zbog tuđeg kašnjenja.

#### Preuzimanje i vraćanje

8. Preuzimanje je moguće najranije sat pre početka rezervacije, ali ne pre 08:00. Razlog je što je mesto za preuzimanje i vraćanje dostupno tek od 08:00.
9. Preuzimanje je moguće najkasnije do rezervisanog kraja. Razlog je što se tako zatvara rezervacija koju niko nije preuzeo.
10. Preuzimanje nije moguće dok prethodni korisnik ne vrati opremu. Razlog je što rano preuzimanje ulazi u tuđi termin, a oprema tada fizički nije tu. Kad prethodnik kasni, sledeći korisnici te opreme dobijaju upozorenje i mogu da pređu na slobodan primerak istog tipa ili da otkažu. Ako prethodnik ne vrati opremu do kraja sledećeg termina, ta rezervacija prelazi u Otkazano, sa razlogom oprema nije vraćena, a ne u Isteklo, jer korisnik nije kriv.
11. Rezervacija koja nije preuzeta do rezervisanog kraja, iako je oprema bila na raspolaganju, prelazi u stanje Isteklo, bez naplate. Razlog je što se naplaćuje samo korišćenje, a kazne su van opsega.
12. Oprema se čuva na jednom mestu za preuzimanje i vraćanje na fakultetu. Mesto je dostupno u radno vreme i ima pokrivenost mrežom fakulteta. Razlog je što korisnik tako zna gde da ide, a preuzimanje i vraćanje traže vezu sa serverom.
13. Fizička predaja i prijem opreme odvijaju se bez administratora. Preuzimanje se potvrđuje skeniranjem QR nalepnice sa uređaja, a vraćanje skeniranjem QR koda na mestu za preuzimanje i vraćanje na fakultetu i fotografijama. Razlog je što zadatak kaže da korisnik sam potvrđuje preuzimanje i vraćanje, a QR kodovi dokazuju da je korisnik uzeo baš taj uređaj i da je pri vraćanju bio na fakultetu. Aplikacija ne može fizički da spreči krađu, ali uz prijavu sledećeg korisnika uvek se zna ko je opremu poslednji imao.
14. Vraćanje traži od 1 do 3 fotografije, snimljene kamerom telefona u trenutku vraćanja. Izbor iz galerije nije moguć. Razlog je što fotografija iz galerije može biti stara, pa ne bi bila dokaz o stanju opreme. Jedna fotografija je dovoljna za dokaz, a tri pokrivaju opremu iz više uglova.
15. Ako korisnik vrati opremu ranije, ostatak termina se oslobađa. Razlog je što oprema tada ne stoji prazna.
16. Pre rezervisanog kraja korisnik može da produži aktivno iznajmljivanje u celim satima, ako su sledeći sati te opreme slobodni, najkasnije do 20:00. U prekoračenju produženje nije moguće. Razlog je što kome treba više vremena tako ne kasni i ne blokira nikoga, a prekoračenje ne može naknadno da postane produženje.
17. Korisnik može da prijavi problem iz rezervacije pre potvrde preuzimanja, kad oprema nije na mestu ili je oštećena. Prijava se vezuje i za poslednje prethodno iznajmljivanje te opreme. Razlog je što sledeći korisnik prvi vidi da li je prethodnik zaista vratio opremu i u kakvom stanju, a prijava ga štiti od tuđe štete.

#### Obračun

18. Iznos je cena po satu puta broj započetih minuta, podeljeno sa 60, zaokruženo na najbliži ceo dinar. Razlog je što zadatak traži obračun po vremenu korišćenja i prikaz trenutnog iznosa, a minut je najmanja jedinica koju korisnik vidi na satu.
19. Važi cena iz trenutka rezervacije, a kasnija izmena cene ne menja postojeće rezervacije. Razlog je što korisnik plaća cenu koju je video kad je rezervisao.
20. Ako korisnik vrati opremu posle rezervisanog kraja, iznajmljivanje ostaje aktivno i obračun teče. Korisnik i administrator vide oznaku prekoračenja. Razlog je što zadatak vezuje cenu za stvarno, a ne za rezervisano vreme.
21. Kašnjenje se naplaćuje i van radnog vremena, kad mesto za preuzimanje i vraćanje nije dostupno, a podsetnici o kašnjenju se tada ne šalju. Razlog je što cena prati vreme korišćenja, a oprema je kod korisnika i noću i vikendom, dok podsetnik u vreme kad vraćanje nije moguće ništa ne menja.
22. Sve vremenske provere i obračun rade po vremenu servera, a ne po satu telefona. Razlog je što bi korisnik pomeranjem sata na telefonu mogao da preuzme opremu ranije ili da smanji iznos.

#### Oprema

23. Svaka stavka opreme je jedan fizički primerak. Više istih uređaja se vode kao posebne stavke, na primer Laptop Dell 1 i Laptop Dell 2. Razlog je što se termin vezuje za konkretan uređaj, pa samo tako zabrana preklapanja ima smisla.
24. Sistem generiše QR kod pri dodavanju opreme, a administrator ga štampa i lepi na uređaj. Mesto za preuzimanje i vraćanje ima jedan stalni QR kod, koji je deo početnog skupa podataka. Razlog je što bez nalepnice nema preuzimanja, pa svaki uređaj mora da je dobije odmah.
25. Kad administrator promeni status opreme iz Dostupna u Na održavanju ili Isključena, sistem otkazuje sve buduće rezervacije te opreme i obaveštava korisnike. Aktivno iznajmljivanje se završava normalno. Razlog je što bi inače korisnik došao po opremu koje nema.
26. Oprema se ne briše. Privremeno isključenje iz sistema je status Isključena, a administrator opremu može da vrati u status Dostupna. Razlog je što istorija iznajmljivanja tako ostaje cela.
27. Svaka promena statusa opreme ima razlog i upisuje se u istoriju statusa te opreme, sa vremenom i administratorom. Prvu stavku istorije upisuje dodavanje opreme. Razlog je što zadatak traži praćenje opreme i tokom održavanja, a sam status ne kaže zašto i koliko dugo je oprema bila van upotrebe.

#### Prijave i kontrola

28. Problem prijavljuje korisnik iz svog aktivnog ili završenog iznajmljivanja. Opis ima od 10 do 300 znakova, a fotografija je jedna. Oba su obavezna. Razlog je što prijavu podnosi samo neko ko je opremu imao u rukama, a kratak opis ili izostanak fotografije administratoru ne daju ništa za odluku.
29. Administrator vidi broj novih prijava problema i broj iznajmljivanja u prekoračenju odmah po prijavi na sistem i pri svakom otvaranju pregleda opreme ili liste prijava. Razlog je što zadatak traži brzu reakciju na prijave, a kašnjenje ugrožava sledeće korisnike.
30. Administrator može da zatvori aktivno iznajmljivanje koje je prekoračilo rezervisani kraj, uz obaveznu napomenu. Obračun tada ide do trenutka zatvaranja, a stanje postaje Zatvoreno. Razlog je što bi bez toga izgubljena ili nevraćena oprema ostala u aktivnom iznajmljivanju zauvek, sa iznosom koji raste bez kraja.

#### Nalozi i pristup

31. Registracija je moguća samo sa emailom na domenu etf.bg.ac.rs ili student.etf.bg.ac.rs, i isto važi pri izmeni emaila. Sistem ne potvrđuje da adresa zaista pripada korisniku, jer slanje emaila nije u opsegu. Razlog je što je oprema namenjena zaposlenima i studentima fakulteta.
32. Korisničko ime i email su jedinstveni, a korisničko ime se ne menja. Razlog je što se po korisničkom imenu nalog prepoznaje u evidenciji, a dva naloga sa istim emailom ne bi mogla da se razlikuju kad se korisnik kontaktira.
33. Administratorski nalog postoji unapred, a registracija administratora ne postoji. Razlog je što administratora postavlja fakultet.
34. Lozinka ima najmanje 8 znakova, a za promenu je potrebna trenutna lozinka. Razlog je što kratku lozinku lako pogoditi, a tražena trenutna lozinka sprečava da neko sa tuđeg otključanog telefona ili računara promeni lozinku.
35. Interfejs je na srpskom jeziku, latinicom. Razlog je što su korisnici studenti i zaposleni fakulteta.

#### Obaveštenja i istorija

36. Svako obaveštenje stiže kao push obaveštenje na telefon i ostaje u listi u aplikaciji. Ako korisnik ne dozvoli push, obaveštenja su samo u listi. Pored obaveštenja o početku i kraju, sistem šalje obaveštenje da je preuzimanje moguće sat pre početka rezervacije, ali ne pre 08:00, podsetnik sat pre njenog kraja uz ponudu produženja i obaveštenje o kašnjenju u trenutku kraja i zatim na svakih 30 minuta kašnjenja, sa trajanjem kašnjenja i trenutnim iznosom. Dok prethodnik kasni, korisnik sa rezervacijom te opreme za danas ili sutra odmah dobija upozorenje, a svaki drugi ga dobija kad mu počne vreme za preuzimanje, umesto obaveštenja da je preuzimanje moguće. Kad prethodnik vrati opremu, oni dobijaju obaveštenje da je oprema tu. Korisnik dobija obaveštenje i o isteku i otkazivanju rezervacije i o zatvaranju iznajmljivanja. Razlog je što korisnik treba da sazna za promenu pre nego što zakasni ili dođe uzalud, a obaveštenje samo u listi ne vidi dok ne otvori aplikaciju. Upozorenje za daleke rezervacije čeka njihov početak, da korisnik ne dobija obaveštenja nedeljama unapred.
37. Istorija korisnika prikazuje i otkazane i istekle rezervacije, sa stanjem, ali bez trajanja i iznosa. Razlog je što bi korisnik kome je rezervacija istekla ili otkazana inače izgubio svaki trag o njoj.

#### Sistem i podaci

38. Sistem ima jedan server sa bazom podataka, a mobilna i veb aplikacija su njegovi klijenti, bez sopstvenih kopija podataka. Razlog je što korisnik i administrator moraju da vide isto stanje iste opreme. Zadatak bazu ne zahteva, ali je i ne zabranjuje.
39. Sistem kreće od pripremljenog početnog skupa podataka, sa opremom, administratorskim nalogom i primerima iznajmljivanja i prijava. Razlog je što administratorski nalog ne nastaje registracijom, a sistem bez opreme i primera ne može da se prikaže ni proveri.
40. Bez veze sa serverom nijedna akcija se ne izvršava, a sistem kaže da veze nema. Razlog je što se tako ništa ne beleži napola, na primer vraćanje bez kraja obračuna.

## 5. Tok korišćenja

### Tok 1, korisnik iznajmljuje kameru

1. Korisnik se prijavi u mobilnu aplikaciju svojim korisničkim imenom i lozinkom. Otvara se katalog.
2. U katalogu filtrira tip kamera i otvara detalje jedne kamere.
3. U kalendaru bira sutrašnji radni dan i vidi slobodne i zauzete termine.
4. Rezerviše termin od 10 do 13. Sistem prikazuje procenu cene, za kameru od 300 din po satu to je 900 din, i dodaje rezervaciju u listu njegovih rezervacija u stanju Rezervisano.
5. Sutradan u 9:00 korisnik dobija obaveštenje da je preuzimanje moguće.
6. U 9:40 dolazi po kameru, u listi rezervacija bira rezervaciju i skenira QR nalepnicu sa kamere. Prethodni korisnik je kameru već vratio.
7. Sistem beleži početak u 9:40, stanje postaje Aktivno i korisnik dobija obaveštenje o početku iznajmljivanja.
8. Tokom korišćenja korisnik otvara aktivno iznajmljivanje i vidi trajanje i trenutni iznos.
9. U 12:00 stiže podsetnik da do kraja termina ima još sat vremena, uz ponudu produženja. Korisniku ne treba više vremena, pa produženje ne koristi.
10. U 12:50 korisnik donosi kameru na mesto za preuzimanje i vraćanje, bira vraćanje, skenira QR kod mesta i kamerom snima dve fotografije.
11. Sistem beleži kraj u 12:50. Korišćenje je trajalo 190 minuta, pa je konačan iznos 300 × 190 / 60 = 950 din. Stanje postaje Završeno.
12. Sistem prikazuje konačan iznos od 950 din i šalje obaveštenje o završetku iznajmljivanja.
13. Iznajmljivanje se pojavljuje u istoriji sa trajanjem 3 h 10 min i ukupnom cenom 950 din.

### Tok 2, administrator šalje mikrofon na održavanje

1. Administrator se prijavi u veb aplikaciju. Otvara se pregled opreme.
2. Otvara prijave problema. Nove prijave su prve u listi.
3. Otvara novu prijavu za mikrofon, čita opis i gleda fotografiju.
4. Iz prijave otvara povezano iznajmljivanje i pregleda fotografije sa vraćanja.
5. Za prijavu bira odluku na održavanje.
6. Sistem prikazuje da će otkazati 2 buduće rezervacije tog mikrofona.
7. Administrator potvrđuje.
8. Mikrofon dobija status Na održavanju, a prijava postaje Obrađena.
9. Obe rezervacije prelaze u stanje Otkazano, a oba korisnika dobijaju obaveštenje o otkazivanju.

## 6. Opis funkcionalnosti

### Mobilna aplikacija, uloga Korisnik

#### Funkcionalnost: Registracija

**Podaci:** Ime, prezime, telefon, email, korisničko ime, lozinka, potvrda lozinke.

**Opis:** Korisnik koji nema nalog bira opciju za registraciju na početku aplikacije, unosi tražene podatke i potvrđuje. Sistem proverava da li su sva polja popunjena, da li telefon ima od 9 do 15 cifara sa opcionim znakom + na početku i da li email ima oblik ime@domen, na domenu etf.bg.ac.rs ili student.etf.bg.ac.rs. Proverava i da korisničko ime ima od 3 do 20 znakova, od slova, cifara i donje crte, i da ni korisničko ime ni email ne koristi drugi nalog. Lozinka mora imati najmanje 8 znakova i mora se poklapati sa potvrdom.

U slučaju uspeha, sistem kreira nalog sa ulogom Korisnik, obaveštava korisnika da je nalog kreiran i otvara prijavu. Korisničko ime se posle toga ne menja.

Za svaku grešku sistem prikazuje poruku koja kaže šta nije u redu. Greške su prazno polje, neispravan email ili telefon, email van fakultetskog domena, zauzeto korisničko ime, email koji već koristi drugi nalog, kratka lozinka i različite lozinke. Nalog se ne kreira, a unos ostaje da se ispravi.

#### Funkcionalnost: Prijava

**Podaci:** Korisničko ime, lozinka.

**Opis:** Pri pokretanju aplikacije korisnik unosi korisničko ime i lozinku i potvrđuje prijavu. Sistem proverava da su oba polja popunjena, da nalog postoji i da lozinka odgovara. Proverava i ulogu naloga, jer mobilna aplikacija prima samo nalog sa ulogom Korisnik.

U slučaju uspeha, sistem otvara katalog opreme i korisniku su dostupne sve funkcionalnosti uloge Korisnik.

Ako je polje prazno, sistem to kaže. Ako su korisničko ime ili lozinka pogrešni, sistem prikazuje poruku o pogrešnim podacima bez navođenja koji je pogrešan. Ako je to nalog administratora, sistem ne dozvoljava prijavu i kaže da se taj nalog koristi u veb aplikaciji. U svim slučajevima greške korisnik može ponovo da unese podatke.

#### Funkcionalnost: Odjava

**Podaci:** Nema.

**Opis:** Prijavljeni korisnik bira opciju za odjavu. U slučaju uspeha, sistem prekida sesiju i otvara prijavu. Aktivno iznajmljivanje, rezervacije i obaveštenja ostaju sačuvani i ponovo su dostupni posle sledeće prijave. Ako nema veze sa serverom, sistem kaže da odjava nije izvršena, a korisnik ostaje prijavljen.

#### Funkcionalnost: Izmena profila

**Podaci:** Ime, prezime, telefon, email.

**Opis:** Korisnik otvara svoj profil, menja jedno ili više polja i potvrđuje. Korisničko ime se prikazuje, ali se ne može menjati. Sistem proverava da su ime i prezime popunjeni, da telefon ima od 9 do 15 cifara sa opcionim znakom + na početku, da je email oblika ime@domen na fakultetskom domenu i da ga ne koristi drugi nalog.

U slučaju uspeha, sistem čuva izmene i potvrđuje da su sačuvane.

Ako je neko polje prazno ili neispravno, ako email nije na fakultetskom domenu ili ga već koristi drugi nalog, sistem prikazuje poruku koja navodi to polje i ne čuva ništa dok se unos ne ispravi.

#### Funkcionalnost: Promena lozinke

**Podaci:** Trenutna lozinka, nova lozinka, potvrda nove lozinke.

**Opis:** Korisnik u profilu bira promenu lozinke, unosi trenutnu lozinku, novu i potvrdu nove, pa potvrđuje. Sistem proverava da trenutna lozinka odgovara, da nova ima najmanje 8 znakova i da se poklapa sa potvrdom.

U slučaju uspeha, sistem čuva novu lozinku i potvrđuje promenu. Od sledeće prijave važi nova lozinka.

Ako je trenutna lozinka pogrešna, nova prekratka ili se potvrda razlikuje, sistem prikazuje odgovarajuću poruku, a lozinka ostaje stara.

#### Funkcionalnost: Katalog opreme

**Podaci:** Pretraga po nazivu, filter po tipu, filter po terminu: dan, početni i krajnji sat.

**Opis:** Posle prijave korisnik vidi katalog. Svaka stavka ima fotografiju i naziv. Katalog sadrži samo opremu sa statusom Dostupna. Korisnik može da unese deo naziva za pretragu, da izabere tip sa liste, a to su kamera, mikrofon, laptop, projektor, stativ i ostalo, i da zada termin. Kad je termin zadat, katalog prikazuje samo opremu koja je slobodna u celom tom terminu, pa korisnik ne otvara redom kalendar svakog primerka. Pretraga i filteri mogu da se kombinuju. U slučaju uspeha, sistem prikazuje listu opreme koja odgovara pretrazi i filterima. Izborom stavke otvaraju se detalji opreme, a ako je termin zadat, rezervacija tog termina je odmah pripremljena.

Za zadati termin važe ista pravila kao pri rezervaciji: radni dan, celi sati između 08:00 i 20:00, najviše 30 dana unapred. Ako termin ne poštuje ta pravila, sistem kaže šta nije u redu. Ako nijedna oprema ne odgovara pretrazi i filterima, sistem to kaže i korisnik može da promeni uslove. Ako nema veze sa serverom, sistem to kaže i katalog se ne prikazuje.

#### Funkcionalnost: Detalji opreme i kalendar

**Podaci:** Izabrani dan.

**Opis:** Kad korisnik izabere opremu u katalogu, sistem prikazuje tip, opis i cenu po satu. Korisnik bira dan, od danas do 30 dana unapred. Za radni dan sistem prikazuje svih 12 satnih termina između 08:00 i 20:00 kao slobodne ili zauzete. Za subotu i nedelju sistem kaže da je neradni dan i ne nudi termine. Zauzeti termin ne otkriva ko ga je rezervisao. Termini koji su već prošli u današnjem danu nisu slobodni za rezervaciju. Iz detalja korisnik prelazi na rezervaciju.

U slučaju uspeha, sistem prikazuje termine izabranog dana, a radni dan bez ijedne rezervacije prikazuje sve termine kao slobodne. Ako nema veze sa serverom, sistem to kaže i termine ne prikazuje.

#### Funkcionalnost: Rezervacija

**Podaci:** Dan, početni sat, krajnji sat.

**Opis:** Iz detalja opreme korisnik bira dan, početni i krajnji sat i potvrđuje rezervaciju. Sistem proverava da je dan radni, od ponedeljka do petka, da je termin u celim satima, unutar jednog dana, između 08:00 i 20:00 i da traje najmanje 1 sat. Proverava i da početak nije u prošlosti i da nije dalje od 30 dana, da se termin ne preklapa ni sa jednom drugom rezervacijom ili iznajmljivanjem te opreme i da oprema još ima status Dostupna. Proverava i da korisnik nema već 5 predstojećih rezervacija i da ne kasni sa vraćanjem neke opreme. Server proverava preklapanje u trenutku potvrde, pa kad dva korisnika istovremeno potvrde isti termin, rezervaciju dobija samo prvi. Isti korisnik može da rezerviše različitu opremu u istom terminu.

U slučaju uspeha, sistem zauzima termin, pamti cenu po satu iz tog trenutka i prikazuje procenu cene, a to je cena po satu puta broj sati. Rezervacija ulazi u listu korisnikovih rezervacija u stanju Rezervisano.

Ako je dan neradni, termin u prošlosti, zauzet ili van dozvoljenog raspona, sistem odbija rezervaciju i kaže razlog. Ako je oprema u međuvremenu povučena, sistem to kaže i rezervacija se ne pravi. Ako korisnik već ima 5 predstojećih rezervacija, sistem kaže da prvo mora neku da iskoristi ili otkaže. Ako korisnik kasni sa vraćanjem, sistem kaže da nova rezervacija nije moguća dok ne vrati opremu. Korisnik zatim bira drugi termin ili drugu opremu.

#### Funkcionalnost: Moje rezervacije, otkazivanje i zamena primerka

**Podaci:** Izabrana rezervacija, izabrani zamenski primerak.

**Opis:** Korisnik otvara listu svojih predstojećih rezervacija, to jest onih u stanju Rezervisano. Za svaku vidi opremu, dan i sate. Ako prethodni korisnik kasni sa vraćanjem te opreme, uz rezervaciju stoji upozorenje da oprema kasni. Izborom rezervacije nudi mu se otkazivanje, koje traži potvrdu. U slučaju uspeha, posle potvrde sistem prebacuje rezervaciju u stanje Otkazano i oslobađa termin, pa ga drugi korisnici mogu rezervisati.

Dok oprema kasni, korisniku se nudi i zamena primerka. Sistem prikazuje slobodne primerke istog tipa za isti termin. Kad korisnik izabere jedan i potvrdi, sistem u istom koraku oslobađa stari termin i zauzima novi, sa cenom po satu novog primerka iz tog trenutka. Rezervacija ostaje u stanju Rezervisano.

Ako nema slobodnog primerka istog tipa, sistem to kaže, a korisnik može da sačeka ili da otkaže. Ako je izabrani primerak u međuvremenu zauzeo neko drugi, sistem to kaže i nudi ostale. Ako korisnik odustane, rezervacija ostaje kakva je bila. Rezervacija koja se više ne može otkazati, jer je preuzeta ili istekla, ne nalazi se u ovoj listi. Ako nema veze sa serverom, sistem to kaže i ništa se ne menja. Otkazane i istekle rezervacije korisnik nalazi u istoriji.

#### Funkcionalnost: Potvrda preuzimanja

**Podaci:** Izabrana rezervacija, QR kod sa uređaja.

**Opis:** Kad dođe vreme za preuzimanje, korisnik na mestu za preuzimanje i vraćanje u listi rezervacija bira rezervaciju i kamerom skenira QR nalepnicu sa uređaja. Sistem po vremenu servera proverava da je trenutno vreme najranije 1 sat pre rezervisanog početka, ali ne pre 08:00, i najkasnije rezervisani kraj. Proverava i da je prethodni korisnik te opreme vratio, to jest da nema iznajmljivanja iste opreme koje je još Aktivno, i da skenirani kod pripada baš opremi iz rezervacije.

U slučaju uspeha, sistem beleži vreme servera kao stvarni početak, prebacuje stanje u Aktivno i obračun počinje od tog trenutka. Korisnik dobija obaveštenje o početku iznajmljivanja. Ako preuzme ranije, na primer u 9:40 za termin od 10:00, obračun teče od 9:40.

Ako uređaj nije na mestu ili je oštećen, korisnik pre potvrde prijavljuje problem, kako je opisano u prijavi problema. Ako je kod sa drugog uređaja ili ga sistem ne prepoznaje, sistem to kaže i preuzimanje se ne beleži. Ako je prerano, sistem kaže od kog sata preuzimanje postaje moguće. Ako oprema još nije vraćena, sistem to kaže i nudi zamenu primerka. Ako aplikacija nema dozvolu za kameru ili nema veze sa serverom, sistem to kaže. U svim ovim slučajevima rezervacija ostaje Rezervisano.

Ako rezervisani kraj prođe bez preuzimanja, a oprema je bila na raspolaganju, rezervacija prelazi u Isteklo, bez naplate, i korisnik dobija obaveštenje o isteku. Ako je razlog to što prethodni korisnik nije vratio opremu, rezervacija prelazi u Otkazano, sa razlogom oprema nije vraćena, i korisnik dobija obaveštenje o tome.

#### Funkcionalnost: Aktivno iznajmljivanje i produženje

**Podaci:** Novi kraj, pri produženju.

**Opis:** Korisnik otvara aktivno iznajmljivanje i vidi opremu, stvarni početak, trajanje koje se stalno osvežava, trenutni iznos, rezervisani kraj i, kad je rezervisani kraj prošao, oznaku prekoračenja. Trenutni iznos se računa po istoj formuli kao konačni, pa u svakom trenutku odgovara iznosu koji bi korisnik platio da vrati opremu tada. Ako korisnik ima više aktivnih iznajmljivanja, bira jedno iz liste. Odavde prelazi na vraćanje opreme i na prijavu problema.

Pre rezervisanog kraja korisnik može da produži iznajmljivanje. Bira novi kraj u celim satima, a sistem proverava da su svi sati do novog kraja slobodni za tu opremu i da novi kraj nije posle 20:00. U slučaju uspeha, sistem pomera rezervisani kraj, a obračun ostaje po istoj ceni. Produženje nudi i podsetnik sat pre kraja.

Ako je neki od sledećih sati zauzet, sistem kaže do kog sata je produženje moguće. Ako je novi kraj posle 20:00, sistem to ne dozvoljava. Kad je iznajmljivanje već u prekoračenju, produženje nije moguće. Prekoračenje ne prekida iznajmljivanje, ono ostaje aktivno i obračun teče dok se oprema ne vrati.

#### Funkcionalnost: Vraćanje opreme

**Podaci:** QR kod mesta za preuzimanje i vraćanje, 1 do 3 fotografije snimljene kamerom.

**Opis:** Korisnik donosi opremu na mesto za preuzimanje i vraćanje na fakultetu. Iz aktivnog iznajmljivanja bira vraćanje i prvo kamerom skenira QR kod mesta za preuzimanje i vraćanje. Zatim snima od 1 do 3 fotografije opreme ostavljene na tom mestu i potvrđuje vraćanje. Izbor fotografije iz galerije nije moguć, jer fotografija treba da pokaže stanje opreme u trenutku vraćanja.

U slučaju uspeha, sistem beleži vreme servera kao stvarni kraj i računa konačan iznos. Iznos je cena po satu zapamćena pri rezervaciji puta broj započetih minuta, podeljeno sa 60, zaokruženo na najbliži ceo dinar. Na primer, za 300 din po satu i 190 minuta iznos je 950 din. Stanje postaje Završeno, fotografije se čuvaju kao evidencija o stanju opreme, a korisnik vidi konačan iznos i dobija obaveštenje o završetku. Ako je vraćanje ranije od rezervisanog kraja, ostatak termina se oslobađa. Ako je kasnije, korisnik plaća stvarno vreme, a korisnici čiju je rezervaciju kašnjenje ugrozilo dobijaju obaveštenje da je oprema vraćena.

Ako skenirani kod nije kod mesta za preuzimanje i vraćanje, sistem kaže da se oprema vraća na mestu za preuzimanje i vraćanje i ne nastavlja. Ako korisnik nije snimio nijednu fotografiju, sistem ne završava iznajmljivanje i kaže da je fotografija obavezna. Posle treće fotografije sistem ne nudi snimanje nove. Ako aplikacija nema dozvolu za kameru, sistem kaže da je dozvola potrebna za vraćanje. Ako nema veze sa serverom, sistem kaže da vraćanje nije zabeleženo. U svim ovim slučajevima iznajmljivanje ostaje Aktivno, a obračun nastavlja da teče.

#### Funkcionalnost: Istorija iznajmljivanja

**Podaci:** Nema.

**Opis:** Korisnik otvara istoriju. U slučaju uspeha, sistem prikazuje sve njegove stavke koje više nisu u toku, svaku sa stanjem. Za Završeno i Zatvoreno prikazuju se datum, trajanje i ukupna cena. Za Otkazano i Isteklo prikazuju se datum i rezervisani termin, bez trajanja i iznosa, jer korišćenja nije bilo. Izborom završenog iznajmljivanja otvara se detalj sa fotografijama koje je korisnik snimio pri vraćanju, a iz detalja može da prijavi problem sa tom opremom. Za zatvoreno iznajmljivanje detalj prikazuje napomenu administratora.

Ako korisnik još nema nijednu stavku u istoriji, sistem kaže da je istorija prazna. Ako nema veze sa serverom, sistem to kaže i istoriju ne prikazuje.

#### Funkcionalnost: Obaveštenja

**Podaci:** Nema.

**Opis:** Svako obaveštenje stiže kao push obaveštenje na telefon i ostaje u listi obaveštenja u aplikaciji. Korisnik dobija obaveštenja:

- o početku i o završetku iznajmljivanja;
- sat pre rezervisanog početka, ali ne pre 08:00, da je preuzimanje moguće;
- sat pre rezervisanog kraja, kao podsetnik sa ponudom produženja;
- u trenutku rezervisanog kraja ako oprema nije vraćena, i zatim na svakih 30 minuta kašnjenja, sa trajanjem kašnjenja i trenutnim iznosom, dok se oprema ne vrati ili administrator ne zatvori iznajmljivanje. Ovi podsetnici stižu samo u radno vreme, jer van njega opremu nije moguće vratiti;
- kad prethodni korisnik kasni sa opremom koju korisnik ima rezervisanu. Za rezervaciju danas ili sutra upozorenje stiže odmah, a za kasniju kad počne vreme za preuzimanje, umesto obaveštenja da je preuzimanje moguće. Korisnik dobija obaveštenje i kad prethodnik vrati opremu;
- o isteku rezervacije, o otkazivanju zbog povlačenja opreme ili zbog nevraćene opreme i o zatvaranju iznajmljivanja od strane administratora.

Svako obaveštenje ima tekst i vreme, a nepročitana su označena. Kad korisnik otvori obaveštenje, ono se označava kao pročitano. Obaveštenja ostaju u listi i posle čitanja.

U slučaju uspeha, nova obaveštenja stižu u listu i kao push. Ako korisnik nije dozvolio push obaveštenja, ona stižu samo u listu u aplikaciji. Ako obaveštenja još nema, sistem prikazuje praznu listu. Ako nema veze sa serverom, lista se ne osvežava, a sistem to kaže.

#### Funkcionalnost: Prijava problema

**Podaci:** Opis, fotografija.

**Opis:** Korisnik prijavljuje problem iz svog aktivnog ili završenog iznajmljivanja, ili iz rezervacije pre nego što potvrdi preuzimanje, u vremenu kad je preuzimanje moguće. Drugi slučaj služi kad oprema nije na mestu ili je zatečena oštećena. Korisnik bira iznajmljivanje ili rezervaciju, unosi opis, dodaje jednu fotografiju i potvrđuje. Sistem proverava da opis ima od 10 do 300 znakova, da je fotografija priložena, da je JPG ili PNG i da ima najviše 5 MB.

U slučaju uspeha, sistem čuva prijavu u stanju Nova, povezuje je sa tim iznajmljivanjem ili rezervacijom, beleži vreme i potvrđuje da je prijava poslata. Prijava iz rezervacije se vezuje i za poslednje prethodno iznajmljivanje te opreme, pa administrator vidi ko je opremu poslednji imao i fotografije sa njegovog vraćanja. Posle prijave oštećenja korisnik može da preuzme opremu, a prijava dokazuje da oštećenje nije njegovo. Ako oprema nije na mestu, korisnik može da otkaže rezervaciju bez posledica. Prijava ne menja status opreme. O daljim koracima odlučuje administrator, a korisnik njen status ne prati.

Ako je opis kraći od 10 znakova, duži od 300, nema fotografije ili je fotografija pogrešnog formata ili veća od 5 MB, sistem prikazuje poruku i ne čuva prijavu dok se unos ne ispravi.

### Veb aplikacija, uloga Administrator

#### Funkcionalnost: Prijava

**Podaci:** Korisničko ime, lozinka.

**Opis:** Administrator unosi korisničko ime i lozinku i potvrđuje prijavu. Sistem proverava da su oba polja popunjena, da nalog postoji i da lozinka odgovara. Proverava i ulogu, jer veb aplikacija prima samo nalog sa ulogom Administrator. Administratorski nalog postoji unapred, a registracije nema.

U slučaju uspeha, sistem otvara pregled opreme i prikazuje broj novih prijava problema i broj iznajmljivanja u prekoračenju.

Ako je polje prazno ili su podaci pogrešni, sistem prikazuje poruku o grešci. Ako je to nalog korisnika, sistem ne dozvoljava prijavu i kaže da se taj nalog koristi u mobilnoj aplikaciji. U svim slučajevima administrator može ponovo da unese podatke.

#### Funkcionalnost: Odjava

**Podaci:** Nema.

**Opis:** Administrator bira opciju za odjavu. U slučaju uspeha, sistem prekida sesiju i otvara prijavu. Ako nema veze sa serverom, sistem kaže da odjava nije izvršena, a administrator ostaje prijavljen.

#### Funkcionalnost: Izmena profila

**Podaci:** Ime, prezime, telefon, email.

**Opis:** Administrator otvara svoj profil, menja jedno ili više polja i potvrđuje. Korisničko ime se prikazuje, ali se ne može menjati. Sistem proverava da su ime i prezime popunjeni, da telefon ima od 9 do 15 cifara sa opcionim znakom + na početku, da email ima oblik ime@domen i da ga ne koristi drugi nalog.

U slučaju uspeha, sistem čuva izmene i potvrđuje da su sačuvane.

Ako je neko polje prazno ili neispravno, ili email već koristi drugi nalog, sistem prikazuje poruku koja navodi to polje i ne čuva ništa dok se unos ne ispravi.

#### Funkcionalnost: Promena lozinke

**Podaci:** Trenutna lozinka, nova lozinka, potvrda nove lozinke.

**Opis:** Administrator u profilu bira promenu lozinke, unosi trenutnu lozinku, novu i potvrdu nove, pa potvrđuje. Sistem proverava da trenutna lozinka odgovara, da nova ima najmanje 8 znakova i da se poklapa sa potvrdom.

U slučaju uspeha, sistem čuva novu lozinku i potvrđuje promenu.

Ako je trenutna lozinka pogrešna, nova prekratka ili se potvrda razlikuje, sistem prikazuje odgovarajuću poruku, a lozinka ostaje stara.

#### Funkcionalnost: Pregled opreme

**Podaci:** Pretraga po nazivu, filter po tipu i statusu.

**Opis:** Posle prijave sistem u slučaju uspeha prikazuje administratoru spisak sve opreme, bez obzira na status, sa nazivom, tipom i statusom. Može da unese deo naziva za pretragu i da filtrira po tipu i po statusu, a to su Dostupna, Na održavanju i Isključena. Iz spiska otvara dodavanje nove opreme, detalj opreme sa istorijom statusa, izmenu postojeće i promenu statusa.

Ako nijedna oprema ne odgovara pretrazi i filterima, sistem to kaže. Ako nema veze sa serverom, sistem to kaže i spisak se ne prikazuje.

#### Funkcionalnost: Dodavanje opreme

**Podaci:** Naziv, tip, opis, cena po satu, fotografija.

**Opis:** Administrator bira dodavanje opreme, unosi naziv, bira tip sa liste, unosi opis, cenu po satu u dinarima i dodaje fotografiju, pa potvrđuje. Sistem proverava da su sva polja popunjena, da je cena ceo broj veći od 0 i da je fotografija JPG ili PNG, najviše 5 MB.

U slučaju uspeha, oprema ulazi u sistem sa statusom Dostupna i odmah se pojavljuje u katalogu i u pregledu opreme. U istoriju statusa se upisuje prva stavka, sa razlogom dodavanje opreme. Sistem generiše QR kod te opreme, koji administrator štampa i lepi na uređaj.

Ako je neko polje prazno, cena neispravna, format fotografije pogrešan ili je fotografija veća od 5 MB, sistem prikazuje poruku koja navodi to polje i ne dodaje opremu dok se unos ne ispravi.

#### Funkcionalnost: Izmena opreme

**Podaci:** Naziv, tip, opis, cena po satu, fotografija.

**Opis:** Administrator iz pregleda opreme bira stavku i menja bilo koji od ovih podataka. Postojeće vrednosti su unapred popunjene, a fotografija ostaje ista ako se ne izabere nova. Posle potvrde sistem proverava ista pravila kao pri dodavanju, to jest popunjena polja, cenu kao ceo broj veći od 0 i fotografiju JPG ili PNG do 5 MB. Status se ne menja ovde, nego u promeni statusa.

U slučaju uspeha, sistem čuva izmene. Nova cena važi samo za nove rezervacije, a postojeće rezervacije zadržavaju cenu iz trenutka rezervacije.

Greške su iste kao pri dodavanju. Sistem prikazuje poruku i ne čuva izmene dok se unos ne ispravi.

#### Funkcionalnost: Promena statusa opreme

**Podaci:** Novi status, razlog promene.

**Opis:** Administrator iz pregleda ili detalja opreme bira stavku i novi status, Dostupna, Na održavanju ili Isključena, i upisuje razlog promene, na primer "servis objektiva" ili "vraćeno sa servisa". Oprema se ne briše. Privremeno isključenje iz sistema je status Isključena, a oprema može da se vrati u status Dostupna. Ako menja status iz Dostupna u Na održavanju ili Isključena, sistem pre potvrde prikazuje koliko budućih rezervacija te opreme će otkazati. Administrator potvrđuje ili odustaje.

U slučaju uspeha, posle potvrde, sistem menja status i u istoriju statusa te opreme upisuje vreme, stari i novi status, razlog i administratora. Otkazuje sve buduće rezervacije te opreme, koje prelaze u stanje Otkazano, i šalje obaveštenje svakom pogođenom korisniku. Aktivno iznajmljivanje te opreme se završava normalno. Povlačenje iz kataloga važi odmah, jer korisnik vidi samo opremu sa statusom Dostupna. Ako se status menja u Dostupna ili između Na održavanju i Isključena, nema rezervacija za otkazivanje, pa sistem samo menja status i upisuje promenu u istoriju.

Ako razlog nije unet ili ima manje od 5 ili više od 200 znakova, sistem prikazuje poruku i ne menja status. Ako administrator odustane, ništa se ne menja.

#### Funkcionalnost: Pregled iznajmljivanja

**Podaci:** Filter po stanju, opremi i korisniku.

**Opis:** Administrator otvara pregled svih iznajmljivanja. U slučaju uspeha, sistem za svako prikazuje korisnika, opremu, početak, kraj, iznos, stanje i oznaku prekoračenja. Može da filtrira po stanju, po opremi i po korisniku. Za aktivno iznajmljivanje iznos je trenutni, za završeno i zatvoreno konačan, a za rezervaciju koja još nije preuzeta prikazuje se rezervisani termin bez iznosa. Oznaka prekoračenja stoji uz iznajmljivanje koje traje ili je završeno posle rezervisanog kraja. Tako administrator vidi i slučaj kad prethodni korisnik nije vratio opremu pa sledeća rezervacija ističe, i na to reaguje van sistema. Uz svako iznajmljivanje u prekoračenju sistem prikazuje koliko kasnijih rezervacija te opreme ono ugrožava, pa administrator zna koga da zove van sistema i da li treba da zatvori iznajmljivanje. Izborom stavke otvara se detalj iznajmljivanja.

Ako nijedno iznajmljivanje ne odgovara filterima, sistem to kaže. Ako nema veze sa serverom, sistem to kaže i pregled se ne prikazuje.

#### Funkcionalnost: Detalj iznajmljivanja

**Podaci:** Izabrano iznajmljivanje.

**Opis:** Administrator iz pregleda iznajmljivanja, ili iz prijave problema, otvara jedno iznajmljivanje. U slučaju uspeha, sistem prikazuje podatke korisnika, rezervisano i stvarno vreme početka i kraja, konačan obračun, fotografije koje je korisnik priložio pri vraćanju i prijave problema vezane za to iznajmljivanje. Iz prijave se može otvoriti njen detalj. Za iznajmljivanje koje još traje, obračun je trenutni, a fotografija nema dok se oprema ne vrati. Za iznajmljivanje koje je zatvorio administrator sistem prikazuje i njegovu napomenu. Za aktivno iznajmljivanje koje je prekoračilo rezervisani kraj odavde se pokreće zatvaranje iznajmljivanja.

Ako nema veze sa serverom, sistem to kaže i detalj se ne prikazuje.

#### Funkcionalnost: Kalendar rezervacija

**Podaci:** Dan ili nedelja, filter po opremi.

**Opis:** Administrator bira prikaz za jedan dan ili celu nedelju i po želji filtrira po opremi. U slučaju uspeha, sistem prikazuje sve rezervacije i iznajmljivanja po satima, od 08:00 do 20:00, sa opremom, korisnikom i stanjem. Otkazane i istekle rezervacije se ne prikazuju, jer ne zauzimaju termin. Završeno i zatvoreno iznajmljivanje zauzimaju vreme do stvarnog kraja, a aktivno iznajmljivanje koje je prekoračilo kraj zauzima vreme do trenutnog sata. Subota i nedelja nemaju termine. Kalendar služi samo za uvid u zauzetost opreme.

Ako u izabranom periodu nema nijedne rezervacije, sistem to kaže. Ako nema veze sa serverom, sistem to kaže i kalendar se ne prikazuje.

#### Funkcionalnost: Prijave problema

**Podaci:** Izabrana prijava, odluka.

**Opis:** Administrator vidi broj novih prijava odmah po prijavi na sistem i svaki put kad otvori pregled opreme ili listu prijava, pa novu prijavu primećuje bez traženja. U listi su nove prijave prve, a obrađene dolaze posle njih. Izborom prijave vidi opis, fotografiju, vreme, korisnika i povezano iznajmljivanje, iz kog otvara fotografije sa vraćanja. Za novu prijavu bira jednu od tri odluke, bez mera, na održavanje ili isključiti. Prijava sama ne menja status opreme, nego tek ova odluka.

U slučaju uspeha, ako izabere bez mera, prijava postaje Obrađena, a status opreme ostaje isti. Ako izabere na održavanje ili isključiti, sistem pre potvrde prikazuje koliko budućih rezervacija te opreme će biti otkazano. Posle potvrde oprema dobija status Na održavanju, odnosno Isključena, a u istoriju statusa se upisuje promena sa prijavom kao razlogom. Rezervacije prelaze u Otkazano, pogođeni korisnici dobijaju obaveštenje, a prijava postaje Obrađena. Aktivno iznajmljivanje se završava normalno. Ako oprema već nema status Dostupna, nema šta da se otkaže, pa sistem samo postavlja izabrani status.

Ako nema veze sa serverom, sistem to kaže i odluka se ne beleži. Ako administrator odustane pre potvrde, prijava ostaje Nova. Obrađena prijava se ne menja.

#### Funkcionalnost: Detalj opreme i istorija statusa

**Podaci:** Izabrana oprema.

**Opis:** Administrator iz pregleda opreme otvara jednu stavku. U slučaju uspeha, sistem prikazuje njene podatke i trenutni status, istoriju svih promena statusa sa vremenom, starim i novim statusom, razlogom i administratorom, kao i sve prijave problema za tu opremu. Tako administrator vidi koliko je puta i zašto oprema bila na održavanju. Iz detalja prelazi na izmenu opreme i na promenu statusa, a može i ponovo da odštampa QR kod uređaja.

Ako nema veze sa serverom, sistem to kaže i detalj se ne prikazuje. Istorija nikad nije prazna, jer prvu stavku upisuje dodavanje opreme.

#### Funkcionalnost: Zatvaranje iznajmljivanja

**Podaci:** Izabrano iznajmljivanje, napomena.

**Opis:** Ova funkcionalnost rešava slučaj kad korisnik ne vrati opremu, na primer jer je izgubljena ili ukradena. Administrator iz detalja aktivnog iznajmljivanja koje je prekoračilo rezervisani kraj bira zatvaranje i upisuje napomenu o razlogu. Sistem proverava da je iznajmljivanje Aktivno, da je rezervisani kraj prošao i da napomena ima od 5 do 200 znakova.

U slučaju uspeha, sistem beleži vreme servera kao stvarni kraj, računa konačan iznos po istoj formuli kao pri vraćanju i prebacuje stanje u Zatvoreno, bez fotografija. Korisnik dobija obaveštenje da je administrator zatvorio iznajmljivanje, sa napomenom. Ako oprema više neće biti dostupna, administrator posle zatvaranja menja njen status u Na održavanju ili Isključena, čime se otkazuju i buduće rezervacije.

Ako iznajmljivanje nije prekoračilo kraj, sistem ne nudi zatvaranje. Ako napomena nije uneta ili je van dozvoljene dužine, sistem prikazuje poruku i ne zatvara iznajmljivanje. Ako administrator odustane, iznajmljivanje ostaje Aktivno.
