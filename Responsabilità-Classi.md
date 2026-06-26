# 📦 Pacchetti
Il programma è diviso in 4 pacchetti in base a cosa gestiscono le classi presenti in essi:

## 🚗 Engine: ciò che gestisce il gioco
* Pokemon: La classe ha come scopo definire da cosa è composto un pokémon, per esempio le mosse, i tipi, la vita massima e quella attuale, la velocità, punta ai sui sprites e gli eventuali metodi.

* Move: La classe ha come scopo definire da cosa è composta una mossa, come il danno, la precisione, il tipo e gli eventuali metodi

* BattleManager: Serve a gestire tutta la logica di una battaglia dati due pokémon (quello del player e quello del bot) e una mossa che sarà quella effettuata dal pokémon attivo del player, gestisce pure la logica di chi attacca per primo e chi per secondo.

## 🔋 Loader: ciò che salva o legge un file esterno
* MoveLoader: Serve per caricare le mosse dei pokémon in una mappa.

* MoveTemp: Templete della classe Move usato da MoveLoader

* PokemonLoader: Serve per caricare i Pokemon e attraverso una mappa associa le eventuali Move.

* PokemonTemp: Templete della classe Pokemon usato da PokemonLoader

* SaveData: Serve per definire da cosa è composto un salvataggio e ha funzioni per ritrovare informazioni su salvataggi già cominciati.

* SaveManager: Serve per creare, caricare ed eliminare salvataggi.

## 🔥 Type: ciò che riguarda i tipi di mosse e pokèmon
* Type: Serve a creare una variabile per definire il tipo di Mosse e Pokémon.

* TypeChart: Classe con il solo scopo di calcolare i moltiplicatori in base al tipo della mossa e il tipo del pokémon che la subisce.

## 🎨 UI: ciò che serve per far funzionare l'interfaccia grafica
* GameView: Serve a caricare l'interfaccia grafica della battaglia che permette di visualizzare i pokémon, la vita, il log e comprende 4 bottoni, uno che porta alle mosse, uno che cura, uno che porta alla schermata PokemonSelection e infine uno per salvare e uscire.
* MenuView: Menu iniziale che permette di scegliere quale dei 4 salvataggi creare o accedere, in caso di creazione chiede il nome del nuovo allenatore.
* PokemonSelection: Pannello scrollabile che permette di visualizzare e scegliere uno tra tutti i pokémon scoperti, all'inizio verranno mostrati solo i 3 starter.
* SaveDetails: Cliccando un salvataggio già iniziato in MenuView mostrerà i salvataggi di tale partita, con la possibilità di cancellarlo, selezionarlo o tornare indietro.
* SceneManager: Serve per navigare tra i diversi stage e mantenere il codice pulito.

***
[Home](Home)