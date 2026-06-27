# 🚀 Espansione dei contenuti
* Pokemon: dato che i pokémon vengono salvati tramite JSON, per aggiungerne di nuovi basta modificare il file con tutti gli eventuali dati e questi nuovi pokémon appariranno automaticamente nel gioco senza dover modificare il codice del progetto. L'unica accortezza sarebbe quella di aggiungere i due sprites del pokémon, sia per il front che per il back.

* Mosse: secondo la stessa logica di pokémon, per aggiungerne di nuovi si deve solamente modificare il JSON ma per collegarli ad eventuali pokémon andrebbe aggiunto il relativo id dentro il campo moveIds del file dei pokémon.

* Tipi: invece, a differenza delle mosse e dei pokémon, i tipi sono stati creati come una variabile di tipo Enum e se nel futuro se ne volessero aggiungere altri andrebbero solo creati dei campi aggiuntivi li, assegnati agli eventuali pokémon/mosse e aggiornato TypeChart per i moltiplicatori del danno.

* UI: data la distinzione tra i package del'Engine e della UI nel caso si volesse aggiornare solamente la grafica basterebbe rifare i file in quella cartella senza dover modificare la logica delle battaglie e dei salvataggi.

* Effect delle mosse: dato l'utilizzo della funzionalità branch di GitHub è rimasto salvato in memoria la parte di gioco iniziale che sviluppava la logica degli effetti legati alle mosse, e se in un eventuale futuro si volesse tornare a implementare quella feature si potrebbe continuare da li e non dall'inizio.


***
[Home](Home)
