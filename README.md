# TappyTiles

**Tocca le dieci tessere nell'ordine giusto e scopri chi si nasconde dietro.**

### [▶ Gioca ora sul web](https://imaginesoftware.it/tappy-tiles-play/)

Gratis, nel browser, su smartphone, tablet e PC. Nessuna installazione, nessuna pubblicità, nessun tracciamento.

<img alt="Il logo di TappyTiles" width="128" height="128" src="public/tappy-tiles-logo.jpg" />

Scegli un colore e tocca le tessere numerate da 1 a 10, che ogni volta si mescolano: quella giusta si gira e rivela un personaggio, quella sbagliata diventa rossa. Al terzo errore la partita finisce; se le giri tutte, esplodono i coriandoli.

La storia completa è sulla [pagina del progetto](https://imaginesoftware.it/open-source-projects/tappy-tiles).

## Tecnologie

[TypeScript](https://www.typescriptlang.org), [React](https://react.dev) con [Motion](https://motion.dev) per le animazioni e [canvas-confetti](https://github.com/catdad/canvas-confetti) per i coriandoli, [Tailwind CSS](https://tailwindcss.com) per lo stile, [Vite](https://vite.dev) per la build.

## Avviarlo in locale

Serve [Node.js](https://nodejs.org) 20 o successivo.

```bash
npm install
npm run dev
```

Il gioco risponde su `http://localhost:5173/tappy-tiles-play/`: il percorso coincide con quello di pubblicazione sul sito. `npm run build` produce la versione statica in `dist`.

## Licenza

Il codice è rilasciato sotto [licenza MIT](LICENSE). Le immagini delle tessere, i suoni e il font Chewy ne restano fuori: vedi [`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md).

Questo è un progetto personale e non accetto contributi. Il codice è qui perché chiunque possa prenderlo e proseguire per conto suo: fai pure un fork.
