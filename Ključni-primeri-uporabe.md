## Kazalo vsebine
1. [Primer uporabe 1: Poslušanje radijske postaje](#1-primer-uporabe-1-poslušanje-radijske-postaje)
2. [Primer uporabe 2: Dodajanje pesmi v Spotify seznam predvajanja](#2-primer-uporabe-2-dodajanje-pesmi-v-spotify-seznam-predvajanja)
3. [Primer uporabe 3: Dodajanje postaje med priljubljene](#3-primer-uporabe-3-dodajanje-postaje-med-priljubljene)
4. [Primer uporabe 4: Iskanje radijskih postaj po žanru](#4-primer-uporabe-4-iskanje-radijskih-postaj-po-žanru)
5. [Primer uporabe 5: Ogled lokacije postaje na zemljevidu](#5-primer-uporabe-5-ogled-lokacije-postaje-na-zemljevidu)

## 1. Primer uporabe 1: Poslušanje radijske postaje
### Kaj uporabnik želi narediti
Uporabnik želi izbrati in poslušati radijsko postajo prek spletne aplikacije TriWave.

### Koraki izvedbe
1. Prijavite se v sistem na `http://localhost:3000/login` z uporabniškim imenom in geslom.
2. Po prijavi boste preusmerjeni na stran `/stations`, kjer je prikazan seznam postaj in zemljevid.
3. V stranskem meniju (levo) vnesite ime postaje v iskalno polje ali izberite žanr/jezik iz filtrov.
4. Kliknite na ime postaje v seznamu ali na njeno oznako na zemljevidu.
5. Kliknite gumb »Play« v predvajalniku na dnu zaslona.

### Rezultat
Izbrana radijska postaja se začne predvajati v predvajalniku. Uporabnik vidi metapodatke (izvajalec, naslov pesmi) in besedilo pesmi (če je na voljo) v desnem panelu.

## 2. Primer uporabe 2: Dodajanje pesmi v Spotify seznam predvajanja
### Kaj uporabnik želi narediti
Uporabnik želi dodati trenutno predvajano pesem v svoj Spotify seznam predvajanja.

### Koraki izvedbe
1. Prijavite se v sistem na `http://localhost:3000/login`.
2. Zaženite predvajanje radijske postaje (glejte Primer uporabe 1).
3. V stranskem meniju kliknite »Connect to Spotify« in sledite navodilom za povezavo Spotify računa.
4. V desnem panelu izberite zavihek »Now Playing«.
5. Kliknite gumb »Add to Playlist«.
6. V modalnem oknu izberite pesem, seznam predvajanja in potrdite dodajanje.

### Rezultat
Pesem je dodana v izbrani Spotify seznam predvajanja. Uporabnik prejme obvestilo o uspešnem dodajanju.

## 3. Primer uporabe 3: Dodajanje postaje med priljubljene
### Kaj uporabnik želi narediti
Uporabnik želi označiti radijsko postajo kot priljubljeno za hiter dostop.

### Koraki izvedbe
1. Prijavite se v sistem na `http://localhost:3000/login`.
2. Na strani `/stations` izberite postajo iz seznama ali zemljevida.
3. V desnem panelu (zavihek »Station Info«) kliknite gumb »Add to Favorites«.
4. Alternativno, v stranskem meniju kliknite zvezdico poleg imena postaje.

### Rezultat
Postaja je dodana med priljubljene in se prikaže v razdelku »Your Favorites« v stranskem meniju.

## 4. Primer uporabe 4: Iskanje radijskih postaj po žanru
### Kaj uporabnik želi narediti
Uporabnik želi najti radijske postaje določenega žanra, npr. rock.

### Koraki izvedbe
1. Prijavite se v sistem na `http://localhost:3000/login`.
2. Na strani `/stations` v stranskem meniju izberite »Rock« iz spustnega seznama »Genre« v filtrih.
3. Po želji vnesite dodatne ključne besede v iskalno polje.
4. Preglejte posodobljen seznam postaj ali oznake na zemljevidu.

### Rezultat
Prikazan je seznam radijskih postaj, ki ustrezajo izbranemu žanru, npr. rock postaje.

## 5. Primer uporabe 5: Ogled lokacije postaje na zemljevidu
### Kaj uporabnik želi narediti
Uporabnik želi videti geografsko lokacijo radijske postaje na zemljevidu.

### Koraki izvedbe
1. Prijavite se v sistem na `http://localhost:3000/login`.
2. Na strani `/stations` poiščite postajo v stranskem meniju ali vnesite njeno ime v iskalno polje.
3. Kliknite na postajo v seznamu ali na njeno oznako na zemljevidu.
4. Zemljevid se samodejno pomakne na lokacijo postaje, prikaže se pojavno okno z informacijami.

### Rezultat
Uporabnik vidi lokacijo postaje na interaktivnem zemljevidu z informacijami, kot so ime, mesto in možnosti za predvajanje ali dodajanje med priljubljene.