# Zadatak 1: Analiza korisničkih zahteva iz ugla razvoja korisničkog interfejsa

- Predmet: Programiranje korisničkih interfejsa, 13M111PKI
- Školska godina: 2026/2027
- Student: Adnan Crnovršanin
- Broj indeksa: ____

## 1. Cilj

Sistem vodi iznajmljivanje tehničke opreme fakulteta od rezervacije do vraćanja. Korisnik preko mobilne aplikacije bira opremu, rezerviše termin, preuzima opremu, prati trajanje i iznos i vraća opremu sa fotografijama. Administrator preko veb aplikacije vodi opremu, prati sva iznajmljivanja i odlučuje o prijavljenim problemima.

Sistem rešava tri problema. Prvi je dvostruko izdavanje iste opreme, koje kalendar sa zabranom preklapanja sprečava. Drugi je nejasan obračun vremena korišćenja, pa sistem sam beleži početak i kraj i računa iznos. Treći je nedostatak dokaza o stanju opreme pri vraćanju, pa je fotografija pri vraćanju obavezna.

## 2. Opseg

U opseg ulazi 27 funkcionalnosti, podeljenih na dve aplikacije.

Mobilna aplikacija, 15 funkcionalnosti za ulogu Korisnik:

1. Registracija
2. Prijava
3. Odjava
4. Izmena profila
5. Promena lozinke
6. Katalog opreme
7. Detalji opreme i kalendar
8. Rezervacija
9. Moje rezervacije i otkazivanje
10. Potvrda preuzimanja
11. Aktivno iznajmljivanje
12. Vraćanje opreme
13. Istorija iznajmljivanja
14. Obaveštenja
15. Prijava problema

Veb aplikacija, 12 funkcionalnosti za ulogu Administrator:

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

Van opsega je osam stavki:

1. Plaćanje kroz aplikaciju. Sistem računa iznos, a korisnik plaća na fakultetu.
2. Oporavak zaboravljene lozinke.
3. Upravljanje korisničkim nalozima od strane administratora.
4. Kazne za kašnjenje i nepreuzimanje.
5. Praćenje statusa prijave od strane korisnika.
6. Email, SMS i push obaveštenja.
7. Čet sa administratorom.
8. LLM predlozi termina i opisa prijave.

## 3. Korisnici i uloge

Sistem ima dve uloge. Svaka ima jednu aplikaciju i nalog jedne uloge ne radi u aplikaciji druge.

Korisnik koristi mobilnu aplikaciju. Registruje se sam. Može da menja svoje podatke i lozinku, da pretražuje katalog dostupne opreme i da vidi kalendar slobodnih i zauzetih termina, bez imena drugih korisnika. Može da rezerviše termin, da otkaže rezervaciju dok nije preuzeta, da potvrdi preuzimanje, da prati aktivno iznajmljivanje, da vrati opremu sa fotografijama i da pregleda istoriju. Čita obaveštenja u aplikaciji i prijavljuje problem iz svog aktivnog ili završenog iznajmljivanja. Ne može da menja opremu, tuđe rezervacije ni status prijava.

Administrator koristi veb aplikaciju. Njegov nalog postoji unapred i ne može se registrovati. Može da menja svoje podatke i lozinku, da dodaje i menja opremu i da menja njen status. Vidi sva iznajmljivanja sa podacima o korisniku, vremenima, konačnim obračunom i fotografijama sa vraćanja. Pregleda kalendar svih rezervacija i donosi odluke o prijavljenim problemima. Ne rezerviše i ne preuzima opremu, ne briše opremu i ne upravlja tuđim nalozima.

## 4. Ograničenja i pretpostavke

### 4.1 Ograničenja

Ograničenja od 1 do 8 dolaze iz teksta zadatka. Ograničenja od 9 do 12 su definicije stanja i provere unosa koje uvodim da bi opisi funkcionalnosti bili precizni.

1. Podaci se čuvaju lokalno, bez baze podataka. Sve funkcionalnosti moraju da rade potpuno.
2. Termini iste opreme se ne preklapaju.
3. Korisnik potvrđuje preuzimanje najranije jedan sat pre rezervisanog početka.
4. Vreme korišćenja teče od potvrde preuzimanja do evidentiranja vraćanja.
5. Pri vraćanju opreme korisnik mora da priloži fotografiju. Bez fotografije iznajmljivanje se ne završava.
6. Problem se prijavljuje kratkim opisom i fotografijom. Prijava ne menja status opreme, o tome odlučuje administrator.
7. Mobilna aplikacija prima samo naloge sa ulogom Korisnik, a veb aplikacija samo naloge sa ulogom Administrator.
8. Obaveštenja postoje samo u aplikaciji i stižu za početak i za kraj iznajmljivanja.
9. Rezervacija i iznajmljivanje se vode kao jedna stavka koja menja stanje. Stanja su Rezervisano, Aktivno, Završeno, Otkazano i Isteklo. Rezervisano prelazi u Aktivno, Otkazano ili Isteklo, a Aktivno prelazi u Završeno.
10. Oprema ima status Dostupna, Na održavanju ili Isključena. Status menja samo administrator. Korisnik u katalogu vidi i rezerviše samo opremu sa statusom Dostupna. Zauzetost nije status, ona se čita iz kalendara.
11. Prijava problema je Nova dok je administrator ne obradi, a posle toga Obrađena, sa jednom od tri odluke, bez mera, na održavanje ili isključiti.
12. Provere unosa važe u obe aplikacije. Ime i prezime su obavezni. Telefon ima od 9 do 15 cifara, sa opcionim znakom + na početku. Email ima oblik ime@domen. Korisničko ime ima od 3 do 20 znakova, a dozvoljena su slova, cifre i donja crta. Cena po satu je ceo broj veći od 0. Fotografija je JPG ili PNG.

### 4.2 Pretpostavke

Zadatak je u ovim tačkama nepotpun, pa ih popunjavam sopstvenim odlukama. Uz svaku stoji obrazloženje.

1. Rezervacija je u celim satima, unutar jednog dana, između 08:00 i 20:00, i traje najmanje 1 sat. Razlog je što je cena po satu, a fakultet izdaje opremu u radno vreme, pa svaki dan ima 12 termina od po jedan sat.
2. Početak rezervacije je u budućnosti, najviše 30 dana unapred. Razlog je što kalendar tako ima jasan kraj i niko ne blokira opremu mesecima unapred.
3. Korisnik u kalendaru vidi samo da je termin slobodan ili zauzet, bez imena. Razlog je privatnost drugih korisnika.
4. Korisnik može imati više rezervacija, i to različitu opremu u istom terminu. Razlog je što se kamera i mikrofon obično uzimaju zajedno.
5. Preuzimanje je moguće najkasnije do rezervisanog kraja. Razlog je što se tako zatvara rezervacija koju niko nije preuzeo.
6. Preuzimanje nije moguće dok prethodni korisnik ne vrati opremu. Razlog je što rano preuzimanje ulazi u tuđi termin, a oprema tada fizički nije tu. Ako prethodnik ne vrati opremu do kraja sledećeg termina, ta sledeća rezervacija ističe. Administrator vidi prekoračenje u pregledu iznajmljivanja i reaguje van sistema.
7. Rezervacija koja nije preuzeta do rezervisanog kraja prelazi u stanje Isteklo, bez naplate. Razlog je što se naplaćuje samo korišćenje, a kazne su van opsega.
8. Korisnik otkazuje rezervaciju dok je u stanju Rezervisano, a termin se tada oslobađa. Razlog je što bi bez otkazivanja nepreuzeti termini ostajali zauzeti.
9. Iznos je cena po satu puta broj započetih minuta, podeljeno sa 60, zaokruženo na najbliži ceo dinar. Razlog je što zadatak traži obračun po vremenu korišćenja i prikaz trenutnog iznosa, a minut je najmanja jedinica koju korisnik vidi na satu.
10. Važi cena iz trenutka rezervacije, a kasnija izmena cene ne menja postojeće rezervacije. Razlog je što korisnik plaća cenu koju je video kad je rezervisao.
11. Ako korisnik vrati opremu posle rezervisanog kraja, iznajmljivanje ostaje aktivno i obračun teče. Korisnik i administrator vide oznaku prekoračenja. Razlog je što zadatak vezuje cenu za stvarno, a ne za rezervisano vreme.
12. Ako korisnik vrati opremu ranije, ostatak termina se oslobađa. Razlog je što oprema tada ne stoji prazna.
13. Vraćanje traži od 1 do 3 fotografije. Razlog je što je jedna dovoljna za dokaz, a tri pokrivaju opremu iz više uglova.
14. Problem prijavljuje korisnik iz svog aktivnog ili završenog iznajmljivanja. Opis ima od 10 do 300 znakova, a fotografija je jedna. Oba su obavezna. Razlog je što prijavu podnosi samo neko ko je opremu imao u rukama, a kratak opis ili izostanak fotografije administratoru ne daju ništa za odluku.
15. Kad administrator promeni status opreme iz Dostupna u Na održavanju ili Isključena, sistem otkazuje sve buduće rezervacije te opreme i obaveštava korisnike. Aktivno iznajmljivanje se završava normalno. Razlog je što bi inače korisnik došao po opremu koje nema.
16. Oprema se ne briše, a trajno povlačenje je status Isključena. Razlog je što istorija iznajmljivanja tako ostaje cela.
17. Korisničko ime je jedinstveno i ne menja se. Razlog je što se po korisničkom imenu nalog prepoznaje u evidenciji.
18. Administratorski nalog postoji unapred, a registracija administratora ne postoji. Razlog je što administratora postavlja fakultet.
19. Lozinka ima najmanje 8 znakova, a za promenu je potrebna trenutna lozinka. Razlog je što kratku lozinku lako pogoditi, a tražena trenutna lozinka sprečava da neko sa tuđeg otključanog telefona ili računara promeni lozinku.
20. Korisnik dobija obaveštenje i kad mu se rezervacija otkaže zbog povlačenja opreme. Obaveštenja ostaju u listi. Razlog je što korisnik mora da sazna da mu je rezervacija otkazana.
21. Sistem kreće od pripremljenog početnog skupa podataka, sa opremom, administratorskim nalogom i primerima iznajmljivanja i prijava. Razlog je što administratorski nalog ne nastaje registracijom, a sistem bez opreme i primera ne može da se prikaže ni proveri.

## 5. Tok korišćenja

### Tok 1, korisnik iznajmljuje kameru

1. Korisnik se prijavi u mobilnu aplikaciju svojim korisničkim imenom i lozinkom. Otvara se katalog.
2. U katalogu filtrira tip kamera i otvara detalje jedne kamere.
3. U kalendaru bira sutrašnji dan i vidi slobodne i zauzete termine.
4. Rezerviše termin od 10 do 13. Sistem prikazuje procenu cene, za kameru od 300 din po satu to je 900 din, i dodaje rezervaciju u listu njegovih rezervacija u stanju Rezervisano.
5. Sutradan u 9:40 korisnik otvara svoje rezervacije i potvrđuje preuzimanje. Preuzimanje je dozvoljeno od 9:00, sat pre početka termina, a prethodni korisnik je kameru već vratio.
6. Sistem beleži početak u 9:40, stanje postaje Aktivno i korisnik dobija obaveštenje o početku iznajmljivanja.
7. Tokom korišćenja korisnik otvara aktivno iznajmljivanje i vidi trajanje i trenutni iznos.
8. U 12:50 korisnik bira vraćanje opreme i prilaže dve fotografije.
9. Sistem beleži kraj u 12:50. Korišćenje je trajalo 190 minuta, pa je konačan iznos 300 × 190 / 60 = 950 din. Stanje postaje Završeno.
10. Sistem prikazuje konačan iznos od 950 din i šalje obaveštenje o završetku iznajmljivanja.
11. Iznajmljivanje se pojavljuje u istoriji sa trajanjem 3 h 10 min i ukupnom cenom 950 din.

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

**Opis:** Korisnik koji nema nalog bira opciju za registraciju na početku aplikacije, unosi tražene podatke i potvrđuje. Sistem proverava da li su sva polja popunjena, da li telefon ima od 9 do 15 cifara sa opcionim znakom + na početku i da li email ima oblik ime@domen. Proverava i da korisničko ime ima od 3 do 20 znakova, od slova, cifara i donje crte, i da nije već zauzeto. Lozinka mora imati najmanje 8 znakova i mora se poklapati sa potvrdom.

U slučaju uspeha, sistem kreira nalog sa ulogom Korisnik, obaveštava korisnika da je nalog kreiran i otvara prijavu. Korisničko ime se posle toga ne menja.

Za svaku grešku sistem prikazuje poruku koja kaže šta nije u redu. Greške su prazno polje, neispravan email ili telefon, zauzeto korisničko ime, kratka lozinka i različite lozinke. Nalog se ne kreira, a unos ostaje da se ispravi.

#### Funkcionalnost: Prijava

**Podaci:** Korisničko ime, lozinka.

**Opis:** Pri pokretanju aplikacije korisnik unosi korisničko ime i lozinku i potvrđuje prijavu. Sistem proverava da su oba polja popunjena, da nalog postoji i da lozinka odgovara. Proverava i ulogu naloga, jer mobilna aplikacija prima samo nalog sa ulogom Korisnik.

U slučaju uspeha, sistem otvara katalog opreme i korisniku su dostupne sve funkcionalnosti uloge Korisnik.

Ako je polje prazno, sistem to kaže. Ako su korisničko ime ili lozinka pogrešni, sistem prikazuje poruku o pogrešnim podacima bez navođenja koji je pogrešan. Ako je to nalog administratora, sistem ne dozvoljava prijavu i kaže da se taj nalog koristi u veb aplikaciji. U svim slučajevima greške korisnik može ponovo da unese podatke.

#### Funkcionalnost: Odjava

**Podaci:** Nema.

**Opis:** Prijavljeni korisnik bira opciju za odjavu. Sistem prekida sesiju i otvara prijavu. Aktivno iznajmljivanje, rezervacije i obaveštenja ostaju sačuvani i ponovo su dostupni posle sledeće prijave. Greške nema.

#### Funkcionalnost: Izmena profila

**Podaci:** Ime, prezime, telefon, email.

**Opis:** Korisnik otvara svoj profil, menja jedno ili više polja i potvrđuje. Korisničko ime se prikazuje, ali se ne može menjati. Sistem proverava da su ime i prezime popunjeni, da telefon ima od 9 do 15 cifara sa opcionim znakom + na početku i da email ima oblik ime@domen.

U slučaju uspeha, sistem čuva izmene i potvrđuje da su sačuvane.

Ako je neko polje prazno ili neispravno, sistem prikazuje poruku koja navodi to polje i ne čuva ništa dok se unos ne ispravi.

#### Funkcionalnost: Promena lozinke

**Podaci:** Trenutna lozinka, nova lozinka, potvrda nove lozinke.

**Opis:** Korisnik u profilu bira promenu lozinke, unosi trenutnu lozinku, novu i potvrdu nove, pa potvrđuje. Sistem proverava da trenutna lozinka odgovara, da nova ima najmanje 8 znakova i da se poklapa sa potvrdom.

U slučaju uspeha, sistem čuva novu lozinku i potvrđuje promenu. Od sledeće prijave važi nova lozinka.

Ako je trenutna lozinka pogrešna, nova prekratka ili se potvrda razlikuje, sistem prikazuje odgovarajuću poruku, a lozinka ostaje stara.

#### Funkcionalnost: Katalog opreme

**Podaci:** Pretraga po nazivu, filter po tipu.

**Opis:** Posle prijave korisnik vidi katalog. Svaka stavka ima fotografiju i naziv. Katalog sadrži samo opremu sa statusom Dostupna. Korisnik može da unese deo naziva za pretragu i da izabere tip sa liste, a to su kamera, mikrofon, laptop, projektor, stativ i ostalo. Pretraga i filter mogu da se kombinuju. Izborom stavke otvaraju se detalji opreme.

Ako nijedna oprema ne odgovara pretrazi i filteru, sistem to kaže i korisnik može da promeni uslove.

#### Funkcionalnost: Detalji opreme i kalendar

**Podaci:** Izabrani dan.

**Opis:** Kad korisnik izabere opremu u katalogu, sistem prikazuje tip, opis i cenu po satu. Korisnik bira dan, od danas do 30 dana unapred, a sistem za taj dan prikazuje svih 12 satnih termina između 08:00 i 20:00 kao slobodne ili zauzete. Zauzeti termin ne otkriva ko ga je rezervisao. Termini koji su već prošli u današnjem danu nisu slobodni za rezervaciju. Iz detalja korisnik prelazi na rezervaciju.

Greške nema, a dan bez ijedne rezervacije prikazuje sve termine kao slobodne.

#### Funkcionalnost: Rezervacija

**Podaci:** Dan, početni sat, krajnji sat.

**Opis:** Iz detalja opreme korisnik bira dan, početni i krajnji sat i potvrđuje rezervaciju. Sistem proverava da je termin u celim satima, unutar jednog dana, između 08:00 i 20:00 i da traje najmanje 1 sat. Proverava i da početak nije u prošlosti i da nije dalje od 30 dana, da se termin ne preklapa ni sa jednom drugom rezervacijom ili iznajmljivanjem te opreme i da oprema još ima status Dostupna. Isti korisnik može imati više rezervacija, i različitu opremu u istom terminu.

U slučaju uspeha, sistem zauzima termin, pamti cenu po satu iz tog trenutka i prikazuje procenu cene, a to je cena po satu puta broj sati. Rezervacija ulazi u listu korisnikovih rezervacija u stanju Rezervisano.

Ako je termin u prošlosti, zauzet ili van dozvoljenog raspona, sistem odbija rezervaciju i kaže razlog. Ako je oprema u međuvremenu povučena, sistem to kaže i rezervacija se ne pravi. Korisnik zatim bira drugi termin ili drugu opremu.

#### Funkcionalnost: Moje rezervacije i otkazivanje

**Podaci:** Izabrana rezervacija.

**Opis:** Korisnik otvara listu svojih predstojećih rezervacija, to jest onih u stanju Rezervisano. Za svaku vidi opremu, dan i sate. Izborom rezervacije nudi mu se otkazivanje, koje traži potvrdu. Posle potvrde sistem prebacuje rezervaciju u stanje Otkazano i oslobađa termin, pa ga drugi korisnici mogu rezervisati. Otkazivanje ne šalje obaveštenje. Rezervacija koja se više ne može otkazati, jer je preuzeta ili istekla, ne nalazi se u ovoj listi.

Greške nema. Ako korisnik odustane na potvrdi, rezervacija ostaje kakva je bila.

#### Funkcionalnost: Potvrda preuzimanja

**Podaci:** Izabrana rezervacija.

**Opis:** Kad dođe vreme za preuzimanje, korisnik u listi rezervacija bira rezervaciju i potvrđuje da je preuzeo opremu. Sistem proverava da je trenutno vreme najranije 1 sat pre rezervisanog početka i najkasnije rezervisani kraj. Proverava i da je prethodni korisnik te opreme vratio, to jest da nema iznajmljivanja iste opreme koje je još Aktivno.

U slučaju uspeha, sistem beleži trenutno vreme kao stvarni početak, prebacuje stanje u Aktivno i obračun počinje od tog trenutka. Korisnik dobija obaveštenje o početku iznajmljivanja. Ako preuzme ranije, na primer u 9:40 za termin od 10:00, obračun teče od 9:40.

Ako je prerano, sistem kaže od kog sata preuzimanje postaje moguće. Ako oprema još nije vraćena, sistem to kaže i korisnik pokušava ponovo kasnije. U oba slučaja rezervacija ostaje Rezervisano. Ako rezervisani kraj prođe bez preuzimanja, rezervacija prelazi u Isteklo, bez naplate, i preuzimanje više nije moguće.

#### Funkcionalnost: Aktivno iznajmljivanje

**Podaci:** Nema.

**Opis:** Korisnik otvara aktivno iznajmljivanje i vidi opremu, stvarni početak, trajanje koje se stalno osvežava, trenutni iznos, rezervisani kraj i, kad je rezervisani kraj prošao, oznaku prekoračenja. Trenutni iznos se računa po istoj formuli kao konačni, pa u svakom trenutku odgovara iznosu koji bi korisnik platio da vrati opremu tada. Ako korisnik ima više aktivnih iznajmljivanja, bira jedno iz liste. Odavde prelazi na vraćanje opreme i na prijavu problema.

Greške nema. Prekoračenje ne prekida iznajmljivanje, ono ostaje aktivno i obračun teče dok se oprema ne vrati.

#### Funkcionalnost: Vraćanje opreme

**Podaci:** 1 do 3 fotografije.

**Opis:** Iz aktivnog iznajmljivanja korisnik bira vraćanje, dodaje od 1 do 3 fotografije opreme i potvrđuje. Sistem proverava da je priložena bar jedna fotografija, da ih nema više od tri i da je svaka JPG ili PNG.

U slučaju uspeha, sistem beleži trenutno vreme kao stvarni kraj i računa konačan iznos. Iznos je cena po satu zapamćena pri rezervaciji puta broj započetih minuta, podeljeno sa 60, zaokruženo na najbliži ceo dinar. Na primer, za 300 din po satu i 190 minuta iznos je 950 din. Stanje postaje Završeno, fotografije se čuvaju kao evidencija o stanju opreme, a korisnik vidi konačan iznos i dobija obaveštenje o završetku. Ako je vraćanje ranije od rezervisanog kraja, ostatak termina se oslobađa. Ako je kasnije, korisnik plaća stvarno vreme.

Ako nema nijedne fotografije, sistem ne završava iznajmljivanje i kaže da je fotografija obavezna. Isto važi za fotografiju u pogrešnom formatu i za četvrtu fotografiju, koje sistem ne prihvata. Iznajmljivanje ostaje Aktivno, a obračun nastavlja da teče.

#### Funkcionalnost: Istorija iznajmljivanja

**Podaci:** Nema.

**Opis:** Korisnik otvara istoriju i vidi svoja završena iznajmljivanja, svako sa datumom, trajanjem i ukupnom cenom. Izborom stavke otvara se detalj sa fotografijama koje je priložio pri vraćanju. Iz detalja može da prijavi problem sa tom opremom.

Ako korisnik još nema nijedno završeno iznajmljivanje, sistem kaže da je istorija prazna.

#### Funkcionalnost: Obaveštenja

**Podaci:** Nema.

**Opis:** Korisnik otvara listu obaveštenja unutar aplikacije. Obaveštenja stižu za početak iznajmljivanja, kraj iznajmljivanja i otkazivanje rezervacije zbog povlačenja opreme. Svako ima tekst i vreme, a nepročitana su označena. Kad korisnik otvori obaveštenje, ono se označava kao pročitano. Obaveštenja ostaju u listi i posle čitanja.

Greške nema. Ako obaveštenja još nema, sistem prikazuje praznu listu.

#### Funkcionalnost: Prijava problema

**Podaci:** Opis, fotografija.

**Opis:** Korisnik prijavljuje problem iz svog aktivnog ili završenog iznajmljivanja. Bira to iznajmljivanje, unosi opis, dodaje jednu fotografiju i potvrđuje. Sistem proverava da opis ima od 10 do 300 znakova, da je fotografija priložena i da je JPG ili PNG.

U slučaju uspeha, sistem čuva prijavu u stanju Nova, povezuje je sa tim iznajmljivanjem, beleži vreme i potvrđuje da je prijava poslata. Prijava ne menja status opreme. O daljim koracima odlučuje administrator, a korisnik njen status ne prati.

Ako je opis kraći od 10 znakova, duži od 300 ili nema fotografije, sistem prikazuje poruku i ne čuva prijavu dok se unos ne ispravi.

### Veb aplikacija, uloga Administrator

#### Funkcionalnost: Prijava

**Podaci:** Korisničko ime, lozinka.

**Opis:** Administrator unosi korisničko ime i lozinku i potvrđuje prijavu. Sistem proverava da su oba polja popunjena, da nalog postoji i da lozinka odgovara. Proverava i ulogu, jer veb aplikacija prima samo nalog sa ulogom Administrator. Administratorski nalog postoji unapred, a registracije nema.

U slučaju uspeha, sistem otvara pregled opreme.

Ako je polje prazno ili su podaci pogrešni, sistem prikazuje poruku o grešci. Ako je to nalog korisnika, sistem ne dozvoljava prijavu i kaže da se taj nalog koristi u mobilnoj aplikaciji. U svim slučajevima administrator može ponovo da unese podatke.

#### Funkcionalnost: Odjava

**Podaci:** Nema.

**Opis:** Administrator bira opciju za odjavu. Sistem prekida sesiju i otvara prijavu. Greške nema.

#### Funkcionalnost: Izmena profila

**Podaci:** Ime, prezime, telefon, email.

**Opis:** Administrator otvara svoj profil, menja jedno ili više polja i potvrđuje. Korisničko ime se prikazuje, ali se ne može menjati. Sistem proverava da su ime i prezime popunjeni, da telefon ima od 9 do 15 cifara sa opcionim znakom + na početku i da email ima oblik ime@domen.

U slučaju uspeha, sistem čuva izmene i potvrđuje da su sačuvane.

Ako je neko polje prazno ili neispravno, sistem prikazuje poruku koja navodi to polje i ne čuva ništa dok se unos ne ispravi.

#### Funkcionalnost: Promena lozinke

**Podaci:** Trenutna lozinka, nova lozinka, potvrda nove lozinke.

**Opis:** Administrator u profilu bira promenu lozinke, unosi trenutnu lozinku, novu i potvrdu nove, pa potvrđuje. Sistem proverava da trenutna lozinka odgovara, da nova ima najmanje 8 znakova i da se poklapa sa potvrdom.

U slučaju uspeha, sistem čuva novu lozinku i potvrđuje promenu.

Ako je trenutna lozinka pogrešna, nova prekratka ili se potvrda razlikuje, sistem prikazuje odgovarajuću poruku, a lozinka ostaje stara.

#### Funkcionalnost: Pregled opreme

**Podaci:** Pretraga po nazivu, filter po tipu i statusu.

**Opis:** Posle prijave administrator vidi spisak sve opreme, bez obzira na status, sa nazivom, tipom i statusom. Može da unese deo naziva za pretragu i da filtrira po tipu i po statusu, a to su Dostupna, Na održavanju i Isključena. Iz spiska otvara dodavanje nove opreme, izmenu postojeće i promenu statusa.

Ako nijedna oprema ne odgovara pretrazi i filterima, sistem to kaže.

#### Funkcionalnost: Dodavanje opreme

**Podaci:** Naziv, tip, opis, cena po satu, fotografija.

**Opis:** Administrator bira dodavanje opreme, unosi naziv, bira tip sa liste, unosi opis, cenu po satu u dinarima i dodaje fotografiju, pa potvrđuje. Sistem proverava da su sva polja popunjena, da je cena ceo broj veći od 0 i da je fotografija JPG ili PNG.

U slučaju uspeha, oprema ulazi u sistem sa statusom Dostupna i odmah se pojavljuje u katalogu i u pregledu opreme.

Ako je neko polje prazno, cena neispravna ili format fotografije pogrešan, sistem prikazuje poruku koja navodi to polje i ne dodaje opremu dok se unos ne ispravi.

#### Funkcionalnost: Izmena opreme

**Podaci:** Naziv, tip, opis, cena po satu, fotografija.

**Opis:** Administrator iz pregleda opreme bira stavku i menja bilo koji od ovih podataka. Postojeće vrednosti su unapred popunjene, a fotografija ostaje ista ako se ne izabere nova. Posle potvrde sistem proverava ista pravila kao pri dodavanju, to jest popunjena polja, cenu kao ceo broj veći od 0 i format fotografije JPG ili PNG. Status se ne menja ovde, nego u promeni statusa.

U slučaju uspeha, sistem čuva izmene. Nova cena važi samo za nove rezervacije, a postojeće rezervacije zadržavaju cenu iz trenutka rezervacije.

Greške su iste kao pri dodavanju. Sistem prikazuje poruku i ne čuva izmene dok se unos ne ispravi.

#### Funkcionalnost: Promena statusa opreme

**Podaci:** Novi status.

**Opis:** Administrator iz pregleda opreme bira stavku i novi status, Dostupna, Na održavanju ili Isključena. Oprema se ne briše, a trajno povlačenje je status Isključena. Ako menja status iz Dostupna u Na održavanju ili Isključena, sistem pre potvrde prikazuje koliko budućih rezervacija te opreme će otkazati. Administrator potvrđuje ili odustaje.

U slučaju potvrde, sistem menja status. Otkazuje sve buduće rezervacije te opreme, koje prelaze u stanje Otkazano, i šalje obaveštenje svakom pogođenom korisniku. Aktivno iznajmljivanje te opreme se završava normalno. Povlačenje iz kataloga važi odmah, jer korisnik vidi samo opremu sa statusom Dostupna. Ako se status menja u Dostupna ili između Na održavanju i Isključena, nema rezervacija za otkazivanje i sistem samo menja status.

Greške nema. Ako administrator odustane, ništa se ne menja.

#### Funkcionalnost: Pregled iznajmljivanja

**Podaci:** Filter po stanju, opremi i korisniku.

**Opis:** Administrator otvara pregled svih iznajmljivanja i za svako vidi korisnika, opremu, početak, kraj, iznos, stanje i oznaku prekoračenja. Može da filtrira po stanju, po opremi i po korisniku. Za aktivno iznajmljivanje iznos je trenutni, za završeno konačan, a za rezervaciju koja još nije preuzeta prikazuje se rezervisani termin bez iznosa. Oznaka prekoračenja stoji uz iznajmljivanje koje traje ili je završeno posle rezervisanog kraja. Tako administrator vidi i slučaj kad prethodni korisnik nije vratio opremu pa sledeća rezervacija ističe, i na to reaguje van sistema. Izborom stavke otvara se detalj iznajmljivanja.

Ako nijedno iznajmljivanje ne odgovara filterima, sistem to kaže.

#### Funkcionalnost: Detalj iznajmljivanja

**Podaci:** Izabrano iznajmljivanje.

**Opis:** Administrator iz pregleda iznajmljivanja, ili iz prijave problema, otvara jedno iznajmljivanje. Sistem prikazuje podatke korisnika, rezervisano i stvarno vreme početka i kraja, konačan obračun, fotografije koje je korisnik priložio pri vraćanju i prijave problema vezane za to iznajmljivanje. Iz prijave se može otvoriti njen detalj. Za iznajmljivanje koje još traje, obračun je trenutni, a fotografija nema dok se oprema ne vrati.

Greške nema.

#### Funkcionalnost: Kalendar rezervacija

**Podaci:** Dan ili nedelja, filter po opremi.

**Opis:** Administrator bira prikaz za jedan dan ili celu nedelju i po želji filtrira po opremi. Sistem prikazuje sve rezervacije i iznajmljivanja po satima, od 08:00 do 20:00, sa opremom, korisnikom i stanjem. Otkazane i istekle rezervacije se ne prikazuju, jer ne zauzimaju termin. Završeno iznajmljivanje zauzima samo vreme do stvarnog kraja. Kalendar služi samo za uvid u zauzetost opreme.

Greške nema. Ako u izabranom periodu nema nijedne rezervacije, sistem to kaže.

#### Funkcionalnost: Prijave problema

**Podaci:** Izabrana prijava, odluka.

**Opis:** Administrator otvara listu prijava. Nove prijave su prve, a obrađene dolaze posle njih. Izborom prijave vidi opis, fotografiju, vreme, korisnika i povezano iznajmljivanje, iz kog otvara fotografije sa vraćanja. Za novu prijavu bira jednu od tri odluke, bez mera, na održavanje ili isključiti. Prijava sama ne menja status opreme, nego tek ova odluka.

Ako izabere bez mera, prijava postaje Obrađena, a status opreme ostaje isti. Ako izabere na održavanje ili isključiti, sistem pre potvrde prikazuje koliko budućih rezervacija te opreme će biti otkazano. Posle potvrde oprema dobija status Na održavanju, odnosno Isključena, rezervacije prelaze u Otkazano, pogođeni korisnici dobijaju obaveštenje, a prijava postaje Obrađena. Aktivno iznajmljivanje se završava normalno. Ako oprema već nema status Dostupna, nema šta da se otkaže i sistem samo postavlja izabrani status.

Greške nema. Ako administrator odustane pre potvrde, prijava ostaje Nova. Obrađena prijava se ne menja.
