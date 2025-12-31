# Luxury Gold Countdown

Elegante conto alla rovescia animato con effetto "gold" e cometa, creato in puro HTML/CSS/Canvas/JS.

Descrizione
- Visualizza un conto alla rovescia verso la data impostata nello script.
- Effetti grafici: anelli dorati SVG, particelle metalliche, bagliori e una cometa animata.
- Interfaccia responsive; supporta preferenze di riduzione del movimento.
- Riproduce un breve "thump" audio come battito (richiede interazione dell'utente per abilitare AudioContext).

Come usare
1. Apri `index.html` nel browser (consigliato tramite un server statico, es. `python -m http.server 8000` nella cartella del progetto).
2. Tocca/clicca la pagina per abilitare l'audio se desideri gli effetti sonori.
3. Il conto alla rovescia viene aggiornato automaticamente ogni secondo.

Personalizzazione
- Per cambiare la data di destinazione modifica la variabile nel file `index.html` dentro la funzione `calculateTimeLeft()`:
  - Attualmente usa: `new Date(currentYear+1, 0, 1, 0, 0, 0)` (1 Jan next year).
  - Usa la sintassi `new Date(anno, mese da0a11, giorno, ore, minuti, secondi)`.

Risorse/Asset
- Assicurati che i file immagine referenziati siano presenti nella stessa cartella: `wallpaper-min-transparent.png`, `separator.png`.

Contributi
- Pull request benvenute. Mantieni il codice semplice e leggibile.

Nota sulla licenza
- Aggiungi la licenza desiderata nel repository (es. MIT) se intendi condividerlo pubblicamente.

