## 📊 Organizzazione Dati
I dati principali per il funzionamento del gioco sono salvati in esterno tramite file JSON (Pokemon e MoveNoEffects) e vengono caricati all'avvio del gioco tramite le classi Loader.
* Move: nel quale vengono definite tutte le caratteristiche di una mossa tra cui danno, Type e precisione.
* Pokemon: nel quale vengono definite le caratteristiche del pokemon, tra cui vita, 2 due Type e le relative mosse che vengono poi collegate attraverso l'ID delle mosse.
***
## 💾 Persistenza
La persistenza viene garantita attraverso i salvataggi che vengono caricati in memoria attraverso SaveManager come classe Save
* Save: vengono definite le caratteristiche di un salvataggio, come il nome, il round, il pokemon attivo, il nemico, le cure rimaste, i pokémon scoperti e un boolean che serve per assicurarsi che una partita persa non può essere continuata
***
[Home](Home)