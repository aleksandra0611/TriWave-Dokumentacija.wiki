# Projektne specifikacije (SRS) - TriWave

## Kazalo vsebine
1. [Uvod](#uvod)

   1.1 [Namen](#namen)

   1.2 [Ciljna publika](#ciljna-publika)

   1.3 [Namen uporabe](#namen-uporabe)

   1.4 [Obseg izdelka](#obseg-izdelka)

   1.5 [Definicije in kratice](#definicije-in-kratice)

2. [Splošen opis](#splosen-opis)

   2.1 [Potrebe uporabnikov](#potrebe-uporabnikov)

   2.2 [Predpostavke in odvisnosti](#predpostavke-in-odvisnosti)

3. [Značilnosti in zahteve sistema](#znacilnosti-in-zahteve-sistema)

   3.1 [Funkcionalne zahteve](#funkcionalne-zahteve)

   3.2 [Zahteve za zunanje vmesnike](#zahteve-za-zunanje-vmesnike)

   3.3 [Značilnosti sistema](#znacilnosti-sistema)

   3.4 [Nefunkcionalne zahteve](#nefunkcionalne-zahteve)

## 1. Uvod

### 1.1 Namen
TriWave je spletna platforma za iskanje, poslušanje in upravljanje radijskih postaj v Sloveniji z dodatnimi funkcionalnostmi, kot so integracija s Spotifyjem, prikaz metapodatkov trenutno predvajane pesmi in interaktivni zemljevid lokacij postaj. Namen projekta je omogočiti uporabnikom enostaven dostop do globalnih radijskih postaj, prilagojeno izkušnjo poslušanja in možnost shranjevanja pesmi v Spotifyjeve sezname predvajanja.

### 1.2 Ciljna publika
- **Primarni uporabniki**:
  - Poslušalci radia: Posamezniki, ki želijo odkrivati in poslušati radijske postaje v Sloveniji.
  - Ljubitelji glasbe: Uporabniki, ki želijo shraniti trenutno predvajane pesmi v Spotifyjeve sezname predvajanja.
- **Sekundarni uporabniki**:
  - Administratorji: Uporabniki, ki upravljajo podatke o radijskih postajah in analizirajo statistiko poslušanosti.

### 1.3 Namen uporabe
Platforma TriWave omogoča:
- Iskanje in filtriranje radijskih postaj po imenu, žanru ali jeziku.
- Poslušanje radijskih postaj z dinamičnim prikazom metapodatkov (izvajalec, naslov pesmi) in besedil pesmi.
- Prikaz lokacij radijskih postaj na interaktivnem zemljevidu.
- Integracijo s Spotifyjem za shranjevanje pesmi v sezname predvajanja.
- Upravljanje priljubljenih postaj in zgodovine poslušanja.
- Administratorske funkcije za uvoz podatkov o postajah in analizo poslušanosti.

### 1.4 Obseg izdelka
TriWave vključuje:
- Spletno aplikacijo z interaktivnim vmesnikom za poslušanje radia.
- Integracijo z zunanjimi API-ji (Spotify, Lyrics.ovh, radio-browser.info).
- Namizna aplikacija za pridobivanje radio postaje in upravljanje z bazo
- Administratorski vmesnik za upravljanje postaj in analitiko.

### 1.5 Definicije in kratice
- **API**: Application Programming Interface (vmesnik za programiranje aplikacij).
- **JWT**: JSON Web Token (standard za avtentikacijo).
- **GIS**: Geographic Information System (sistem za geografsko informiranje).

## 2. Splošen opis

### 2.1 Potrebe uporabnikov
#### 2.1.1 Primarni uporabniki
- **Poslušalci radia**: Želijo enostavno odkrivati in poslušati radijske postaje, filtrirati po žanru ali jeziku, shranjevati priljubljene postaje in videti lokacije postaj na zemljevidu.
- **Ljubitelji glasbe**: Želijo shraniti trenutno predvajane pesmi v Spotifyjeve sezname predvajanja in videti besedila pesmi.

#### 2.1.2 Sekundarni uporabniki
- **Administratorji**: Želijo uvoziti podatke o radijskih postajah, izbrisati obstoječe podatke in analizirati statistiko poslušanosti.

### 2.2 Predpostavke in odvisnosti
#### 2.2.1 Predpostavke
- Uporabniki imajo dostop do interneta in sodobnega spletnega brskalnika.
- Uporabniki, ki uporabljajo Spotifyjeve funkcije, imajo veljaven Spotify račun.
- Administratorji bodo redno posodabljali podatke o radijskih postajah.

#### 2.2.2 Odvisnosti
- Sistem je odvisen od zunanjega API-ja Lyrics.ovh za pridobivanje besedil pesmi.
- Integracija s Spotifyjem je odvisna od Spotify Web API-ja.
- Interaktivni zemljevid zahteva storitve GIS (Leaflet).

## 3. Značilnosti in zahteve sistema

### 3.1 Funkcionalne zahteve
- Uporabnik lahko išče in filtrira radijske postaje po imenu, žanru ali jeziku.
- Uporabnik lahko posluša radijske postaje z zvočnim predvajalnikom.
- Uporabnik lahko vidi metapodatke (izvajalec, naslov) trenutno predvajane pesmi.
- Uporabnik lahko poveže svoj Spotify račun in doda pesmi v sezname predvajanja.
- Uporabnik lahko označi postaje kot priljubljene in vidi zgodovino poslušanja.
- Administratorji lahko uvozijo podatke o postajah iz zunanjega vira.
- Administratorji lahko izbrišejo vse podatke o postajah.
- Administratorji lahko vidijo analitiko poslušanosti postaj.

### 3.2 Zahteve za zunanje vmesnike
- **API za radijske postaje**: Omogoča pridobivanje, ustvarjanje in upravljanje podatkov o postajah.
- **Spotify API**: Omogoča povezavo računa, iskanje pesmi in dodajanje v sezname predvajanja.
- **Lyrics.ovh API**: Omogoča pridobivanje besedil pesmi na podlagi izvajalca in naslova.

### 3.3 Značilnosti sistema
- Intuitiven in odziven uporabniški vmesnik z interaktivnim zemljevidom.
- Varnostna zaščita z JWT avtentikacijo za zaščito uporabniških podatkov.
- Podpora za prikaz besedil pesmi in integracijo s Spotifyjem.

### 3.4 Nefunkcionalne zahteve
- Sistem mora podpirati do 100 sočasnih uporabnikov brez opazne upočasnitve.
- Odzivni čas API-ja mora biti pod 2 sekundi za 95 % zahtev.
- Sistem mora biti združljiv z brskalniki Chrome, Firefox in Safari.
- Podatki uporabnikov morajo biti šifrirani med prenosom (HTTPS).