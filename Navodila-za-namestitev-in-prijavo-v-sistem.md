## Kazalo vsebine
1. [Uvod](#1-uvod)
2. [Predpogoji](#2-predpogoji)
3. [Namestitev strežnika (backend)](#3-namestitev-strežnika-backend)
4. [Namestitev spletne aplikacije (frontend)](#4-namestitev-spletne-aplikacije-frontend)
5. [Prijava v sistem](#5-prijava-v-sistem)
6. [Povezava z Docker in strežniško storitvijo Azure](#6-povezava-z-Docker-in-strežniško-storitvijo-Azure)
7. [Domensko specifičen jezik TriWave](#7-domensko-specifičen-jezik-triwave)
8. [Namizna aplikacija](#8-namizna-aplikacija)

## 1. Uvod
Ta navodila opisujejo, kako namestiti in zagnati spletno aplikacijo TriWave ter se prijaviti v sistem. Namenjena so novim uporabnikom, ki želijo poslušati radijske postaje ali uporabljati funkcije, kot so integracija s Spotifyjem in upravljanje priljubljenih postaj.

## 2. Predpogoji
Pred namestitvijo TriWave potrebujete:
- **Node.js** (različica 16 ali novejša): Prenesite in namestite z [nodejs.org](https://nodejs.org).
- **npm** (priložen z Node.js): Za upravljanje odvisnosti.
- **Git**: Za kloniranje repozitorija, prenesite z [git-scm.com](https://git-scm.com).
- **Spletni brskalnik**: Chrome, Firefox ali Safari (novejše različice).
- **MongoDB** (če je uporabljen v strežniku): Namestite lokalno ali uporabite storitev, kot je MongoDB Atlas.
- **Spotify račun** (opcijsko): Za uporabo funkcij integracije s Spotifyjem.

## 3. Namestitev strežnika (backend)
**Opomba**: Ta navodila predvidevajo, da obstaja strežnik Node.js/Express. Če imate dodatne podrobnosti o strežniku, jih posredujte za natančnejša navodila.

1. **Klonirajte repozitorij**:
   ```bash
   git clone <URL-repozitorija-streznika>
   cd triwave-backend
   ```
2. **Namestite odvisnosti**:
   ```bash
   npm install
   ```
3. **Nastavite okoljske spremenljivke**:
   - Ustvarite datoteko `.env` v korenski mapi strežnika.
   - Dodajte naslednje spremenljivke (prilagodite glede na vaše nastavitve):
     ```
     PORT=5000
     MONGODB_URI=<vaša-MongoDB-povezava>
     JWT_SECRET=<vaš-JWT-ključ>
     SPOTIFY_CLIENT_ID=<vaš-Spotify-ID>
     SPOTIFY_CLIENT_SECRET=<vaš-Spotify-ključ>
     ```
4. **Zaženite strežnik**:
   ```bash
   npm start
   ```
   Strežnik bo tekel na `http://localhost:5000`.

## 4. Namestitev spletne aplikacije (frontend)
1. **Klonirajte repozitorij**:
   ```bash
   git clone <URL-repozitorija-frontend>
   cd radio-metadata-ui
   ```
2. **Namestite odvisnosti**:
   ```bash
   npm install
   ```
3. **Nastavite okoljske spremenljivke**:
   - Ustvarite datoteko `.env` v korenski mapi projekta.
   - Dodajte:
     ```
     REACT_APP_API_URL=http://localhost:5000
     ```
4. **Zaženite aplikacijo**:
   ```bash
   npm start
   ```
   Aplikacija bo dostopna na `http://localhost:3000`.

## 5. Prijava v sistem
1. **Odprite aplikacijo**:
   - V brskalniku pojdite na `http://localhost:3000`.
2. **Registracija**:
   - Kliknite povezavo »Create one here« na strani za prijavo.
   - Izpolnite obrazec z uporabniškim imenom (vsaj 3 znake, samo črke, številke in podčrtaji), e-poštnim naslovom in geslom (vsaj 6 znakov, z veliko/malo črko in številko).
   - Kliknite »Create Account«.
   - Po uspešni registraciji boste preusmerjeni na stran za prijavo.
3. **Prijava**:
   - Na strani `http://localhost:3000/login` vnesite uporabniško ime in geslo.
   - Kliknite »Sign In«.
   - Po uspešni prijavi boste preusmerjeni na stran z radijskimi postajami (`/stations`).
4. **Naslednji koraki**:
   - Po prijavi lahko iščete postaje, poslušate radio, povežete Spotify račun ali upravljate priljubljene postaje.

## 6. Povezava z Docker in strežniško storitvijo Azure
Navodila za namestitev in uporabo za povezavo z Docker aplikacijo in strežniško storitvijo Azure se nahajajo na naslednjem linku --> [Navodila](https://github.com/aleksandra0611/TriWave-Dokumentacija/blob/main/Sistemska%20Administracija/Projektna%20naloga%20Azure/Porocilo.markdown#1-namestitev-aplikacije-v-docker-okolju)

## 7. Domensko specifičen jezik TriWave
Za začetek dela s projektom sledite spodnjim korakom:

1. **Prenos projektne kode**
   - Obiščite GitHub repozitorij, kjer je shranjena projektna koda.
   - Prenesite repozitorij z uporabo ukaza git clone:
git clone https://github.com/aleksandra0611/TriWave-PrevajanjeProgJez

2. **Namestitev potrebnih odvisnosti**
   - Prepričajte se, da imate nameščeno okolje Java Development Kit (JDK) in IntelliJ IDEA.
   - Odprite projekt v IntelliJ IDEA:
   Kliknite na File -> Open in izberite preneseni imenik projekta.
   - Po odprtju projekta IntelliJ IDEA običajno samodejno zazna in namesti vse potrebne odvisnosti. Če se to ne zgodi, uporabite build.gradle datoteko (odvisno od vašega projekta) za ročno namestitev odvisnosti.

3. **Zagon glavnega programa**
   - Poiščite glavni vhodni razred (main class) v vašem projektu. Običajno se nahaja v mapi src/main/kotlin ali src/main/java.
   - Zaženite glavni program.
   - Glavni program bo prebral vhodne podatke in jih pretvoril v želene oblike v GeoJSON formatu.

4. **Preverjanje delovanja**
   - Preverite, ali se podatki pravilno pretvorijo v GeoJSON format.
   - Za dodatno preverjanje uporabite priložene testne primere ali dodajte svoje testne primere.

5. **Uporaba pridobljenih podatkov v geojson.io**
   - Pridobljene GeoJSON podatke lahko uporabite in preizkusite na spletni strani [geojson.io](https://geojson.io/#map=2/0/20).
   - Obiščite spletno stran, prilepite GeoJSON podatke in preverite njihov prikaz na zemljevidu.

S temi koraki boste lahko uspešno začeli z delom na projektu. 

## 8. Namizna Aplikacija
1. **Kloniranje repozitorija**
   - Najprej klonirajte repozitorij iz GitHub-a na vaš lokalni računalnik. V terminalu zaženite naslednji ukaz:
 git clone https://github.com/aleksandra0611/TriWave-PrincipiProgJez/tree/development



2. **Namestitev potrebne programske opreme**
   - Preden zaženete scraper, boste morali namestiti nekaj programske opreme:
      - JDK (Java Development Kit): Prepričajte se, da imate nameščen JDK 8 ali novejši. Lahko ga prenesete in namestite iz uradne strani [Oracle JDK](https://www.oracle.com/java/technologies/javase-downloads.html) ali uporabite alternativni JDK, kot je [OpenJDK](https://openjdk.java.net/).
      - Gradle: Projekt uporablja Gradle za gradnjo in upravljanje odvisnosti. Gradle lahko namestite z 
prenesitve namestitvenega programa iz uradne spletne strani [Gradle](https://gradle.org/install/).
      - MongoDB: Podatki se shranjujejo v MongoDB bazo podatkov. Prepričajte se, da imate nameščen MongoDB strežnik. Navodila za namestitev so na voljo na uradni [MongoDB strani](https://docs.mongodb.com/manual/installation/).

3. **Konfiguracija**
   - Preden zaženete scraper, preverite konfiguracijo in prilagodite, če je potrebno.
   - Nastavitve MongoDB
      - Prepričajte se, da je MongoDB strežnik zagnan in deluje na privzetem naslovu (localhost:27017). Če MongoDB deluje na drugem naslovu ali portu, posodobite ustrezne nastavitve v kodi.
   - Odvisnosti projekta
      - Projektne odvisnosti so določene v datoteki build.gradle. Gradle bo samodejno prenesel potrebne knjižnice ob prvem zagonu projekta.

4. **Zagon scraperja**
   - Ko so vse zgornje zahteve izpolnjene, lahko zaženete scraper.

5. **Opombe**
   - Če naletite na težave, preverite, ali so vse odvisnosti pravilno nameščene in ali je MongoDB strežnik zagnan.
   - Za podrobnejše informacije o uporabi Gradle-a in odpravljanju napak obiščite [Gradle dokumentacijo](https://docs.gradle.org/current/userguide/userguide.html).