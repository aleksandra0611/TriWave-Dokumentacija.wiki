## Kazalo vsebine
1. [Predvajanje radijskih postaj](#predvajanje-radijskih-postaj)
2. [Integracija s Spotifyjem](#integracija-s-spotifyjem)
3. [Upravljanje priljubljenih postaj](#upravljanje-priljubljenih-postaj)
4. [Interaktivni zemljevid postaj](#interaktivni-zemljevid-postaj)
5. [Administratorski vmesnik](#administratorski-vmesnik)

## 1. Predvajanje radijskih postaj
### Namen implementacije
Omogočiti uporabnikom poslušanje radijskih postaj z enostavnim vmesnikom in prikazom metapodatkov trenutno predvajane pesmi.

### Način implementacije
- **Komponenta**: `RadioPlayer.js`, `BottomPlayer.js`
- **Tehnologije**: React, HTML5 `<audio>`, `framer-motion` za animacije.
- **Opis**: Komponenta `BottomPlayer.js` uporablja HTML5 `<audio>` element za predvajanje toka (`streamUrl`) izbrane postaje. `RadioPlayer.js` pridobiva metapodatke prek API-ja `/stations/:id/metadata` vsake 15 sekund in jih prikazuje v `RightPanel.js`. Besedila pesmi se pridobivajo iz zunanjega API-ja `https://api.lyrics.ovh`.
- **Uporaba**: Uporabnik izbere postajo v stranskem meniju ali na zemljevidu, klikne »Play« in posluša tok. Metapodatki in besedila se posodabljajo v realnem času.
- **GitHub Issue**: #7 (Narediti testni web app)

## 2. Integracija s Spotifyjem
### Namen implementacije
Omogočiti uporabnikom povezavo njihovega Spotify računa in dodajanje trenutno predvajanih pesmi v sezname predvajanja.

### Način implementacije
- **Komponenta**: `AddToPlaylist.js`, `Modals.js`, `Profile.js`
- **Tehnologije**: React, Spotify Web API, JWT avtentikacija.
- **Opis**: `Modals.js` in `Profile.js` upravljata povezavo prek `/users/spotify/connect` in prekinitev povezave prek `/users/spotify/disconnect`. `AddToPlaylist.js` uporablja API-je `/users/spotify/search`, `/users/spotify/playlists` in `/users/spotify/add-to-playlist` za iskanje pesmi in dodajanje v sezname. Modalno okno vodi uporabnika skozi postopek.
- **Uporaba**: Uporabnik klikne »Connect to Spotify« v stranskem meniju ali profilu, poveže račun, nato v desnem panelu klikne »Add to Playlist« za shranjevanje pesmi.
- **GitHub Issue**: #27 (Povezava spotifya z računom)

## 3. Upravljanje priljubljenih postaj
### Namen implementacije
Omogočiti uporabnikom shranjevanje in hiter dostop do priljubljenih radijskih postaj.

### Način implementacije
- **Komponenta**: `RadioPlayer.js`, `FavoritesCard.js`, `Sidebar.js`, `RightPanel.js`
- **Tehnologije**: React, JWT avtentikacija, `localStorage`.
- **Opis**: Funkcija `toggleFavorite` v `RadioPlayer.js` pošlje zahtevo na `/users/favorites/add` ali `/users/favorites/remove`. `FavoritesCard.js` prikazuje priljubljene postaje v stranskem meniju. Podatki o priljubljenih se shranjujejo v uporabniškem profilu na strežniku.
- **Uporaba**: Uporabnik klikne zvezdico poleg postaje v stranskem meniju, desnem panelu ali na zemljevidu, da doda ali odstrani postajo iz priljubljenih.
- **GitLab Issue**: #

## 4. Interaktivni zemljevid postaj
### Namen implementacije
Prikazati geografske lokacije radijskih postaj na interaktivnem zemljevidu za lažje odkrivanje.

### Način implementacije
- **Komponenta**: `MapComponent.js`
- **Tehnologije**: React, `react-leaflet`, `react-leaflet-cluster`.
- **Opis**: Zemljevid uporablja Leaflet za prikaz oznak postaj na podlagi njihovih koordinat (`coordinates`). `react-leaflet-cluster` združuje oznake za boljšo preglednost. Pojavna okna prikazujejo podatke o postaji in gumbe za predvajanje ali dodajanje med priljubljene.
- **Uporaba**: Uporabnik se pomika po zemljevidu, klikne na oznako postaje in vidi podrobnosti ali začne predvajanje.
- **GitLab Issue**: #

## 5. Administratorski vmesnik
### Namen implementacije
Omogočiti administratorjem uvoz podatkov o postajah, brisanje podatkov in analizo poslušanosti.

### Način implementacije
- **Komponenta**: `AdminPanel.js`, `AnalyticsDashboard.js`
- **Tehnologije**: React, `chart.js`, `react-chartjs-2`, JWT avtentikacija.
- **Opis**: `AdminPanel.js` omogoča uvoz podatkov prek `/stations/import-radio-browser` in brisanje prek `/stations/deleteAll`. `AnalyticsDashboard.js` prikazuje statistiko poslušanosti z uporabo grafov `chart.js`. Dostop je omejen na uporabnike z vlogo `admin`.
- **Uporaba**: Administrator se prijavi, dostopa do `/admin` za uvoz/brisanje ali `/analytics` za ogled statistike.
- **GitLab Issue**: #
