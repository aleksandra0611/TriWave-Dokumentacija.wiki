## Kazalo vsebine
1. [Uvod](#uvod)
2. [Predpogoji](#predpogoji)
3. [Namestitev strežnika (backend)](#namestitev-streznika-backend)
4. [Namestitev spletne aplikacije (frontend)](#namestitev-spletne-aplikacije-frontend)
5. [Prijava v sistem](#prijava-v-sistem)
6. [Povezava z Docker in strežniško storitvijo Azure](#povezava-z-Docker-in-strežniško-storitvijo-Azure)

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