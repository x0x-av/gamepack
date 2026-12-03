# GamePack 3D — Il Gioco dei Pacchi

Un gioco dei pacchi in 3D che si gioca nel browser, sia dal computer sia dal telefono.

**Gioca qui:** https://TUO-NOME-UTENTE.github.io/gamepack/  ← sostituisci con il tuo indirizzo

## Come si gioca

1. Scegli il tuo pacco. Lo tieni fino alla fine.
2. A ogni turno apri gli altri pacchi: tocca i pacchisti nello studio 3D oppure i numeri sotto lo studio.
3. Il Dottore chiama con un'offerta in denaro o con il cambio pacco. Accetti o rifiuti?
4. Alla fine restano due pacchi: tieni il tuo o fai il cambio.

Su telefono, il primo tocco su un pacchista mostra di chi è il pacco e il secondo tocco lo sceglie o lo apre.

## File

| File | A cosa serve |
|---|---|
| `index.html` | Il gioco completo |
| `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` | Per aggiungere il gioco alla schermata Home come un'app |
| `sw.js` | Salva il gioco sul telefono, così si apre anche senza connessione dopo la prima visita |
| `.nojekyll` | Dice a GitHub Pages di pubblicare i file così come sono |

## Aggiornare il gioco

Carica il nuovo `index.html` nel repository. Se il telefono continua a mostrare la versione vecchia,
in `sw.js` cambia `gamepack-v1` in `gamepack-v2` (poi `v3`, e così via) e carica anche quel file.

## Tecnologia

HTML, CSS e JavaScript in un unico file, grafica 3D con [three.js](https://threejs.org/) r128 caricato da CDN.
