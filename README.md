<div align="center">
  <img src="public/assets/patchy-mascot.png" alt="Patchy, la mascotte di PatchMe" width="220" />

# PatchMe — v1.0.0

**Trasforma amici, persone e situazioni in patch notes da condividere.**

[![Status](https://img.shields.io/badge/status-1.0.0%20Stabile-b7ff3c?style=flat-square&labelColor=141414)](https://patchme-fabiozagariadev.vercel.app)
[![AI assisted](https://img.shields.io/badge/development-AI--assisted-8b5cf6?style=flat-square)](#uso-dellintelligenza-artificiale)
[![Vercel](https://img.shields.io/badge/live-Vercel-ffffff?style=flat-square&logo=vercel&logoColor=000000)](https://patchme-fabiozagariadev.vercel.app)

[Prova PatchMe](https://patchme-fabiozagariadev.vercel.app)
</div>

## English overview

PatchMe turns everyday moments into video game-style patch notes. Follow the prompts to write a patch, then share it as a card. Progress is stored in the browser.

[Try PatchMe](https://patchme-fabiozagariadev.vercel.app/) · [Local setup](#avvio-locale) · [First contribution](https://github.com/fabiozagaria/patchme-game/issues/24)

## Cos'è PatchMe

PatchMe trasforma amici, persone, momenti e cambiamenti della settimana in finte patch notes ispirate agli aggiornamenti dei videogiochi.

Puoi raccontare novità, miglioramenti, problemi risolti, bug ancora aperti e ciò che vuoi aggiungere nella tua prossima versione. Alla fine ottieni una scheda grafica pronta da salvare e condividere.

Il progetto è mobile-first, non richiede registrazione e conserva i dati direttamente nel browser.

## Funzionalità

- tutorial introduttivo accessibile con esempi e configurazione iniziale;
- creazione libera oppure guidata tramite cinque domande;
- miccia sociale per iniziare subito una patch su un amico o sul gruppo;
- profilo giocatore locale con livelli, XP, titoli sarcastici, serie settimanale e statistiche;
- progressione persistita tramite repository versionato con migrazione automatica dei dati precedenti;
- avatar base, segreti e acquistati gestiti da un solo Profilo;
- modalità Hardcore opzionale con conferma esplicita, copy più scurrile e avatar esclusivo;
- bonus locale al primo accesso di ogni giorno: 25 XP e 3 Bit;
- notifiche browser facoltative quando PatchMe rileva una nuova versione al successivo avvio;
- notifiche e animazioni per XP guadagnati e passaggi di livello;
- effetti sonori retro disattivabili per salvataggi, XP, trofei, serie e level-up;
- coda delle notifiche: ogni messaggio resta visibile per cinque secondi completi;
- missioni, trofei e ricompense XP, incluso un easter egg segreto;
- missioni giornaliere e settimanali rinnovabili con ricompense permanenti;
- venti titoli sarcastici e 66 easter egg dedicati ai videogiochi leggendari;
- pagina Progressione separata dall'archivio delle patch;
- Patchy Shop con Bit e inventario di avatar, cornici ed effetti estetici;
- 2 Bit gratuiti ogni giorno entrando nel Patchy Shop;
- avatar gratuiti Patchy Gatto e Patchy Cane;
- avatar Guardiana Lunare sbloccato tramite missione permanente sul Nome visualizzato;
- Danger Zone per la Modalità Hardcore e la cancellazione sicura dei dati locali;
- pagina Profilo dedicata per equipaggiare tutti i cosmetici posseduti in un solo posto;
- 44 Bit iniziali assegnati una sola volta a ogni profilo locale;
- collezioni videoludiche e cosmetici vincolati ai trofei;
- validazione minima di 3 caratteri per le voci pubblicate;
- patch in stato bozza o pubblicata;
- sezioni predefinite, personalizzabili e riordinabili;
- elementi testuali multipli per ogni sezione;
- visibilità separata delle sezioni nelle immagini condivise;
- quattro template grafici con anteprima ed esportazione verticale o orizzontale;
- profilo giocatore completo nelle immagini condivise, inclusi avatar, livello, titolo e serie;
- archivio locale con modifica ed eliminazione;
- temi chiaro, scuro e sincronizzato con il dispositivo;
- colori principali personalizzabili;
- avatar del profilo selezionabile tra quattro pose di Patchy;
- username validato e limitato a cinque modifiche giornaliere;
- username senza spazi, con easter egg adattati anche ai nomi composti;
- avatar segreto di Patchy in forma dorata, sbloccabile dall'interfaccia;
- anteprima immediata di tema, colore e avatar anche durante la prima configurazione;
- focus e scorrimento automatici sul primo errore di validazione;
- condivisione nativa di immagine, messaggio e link con fallback;
- Studio social con formati esatti per post, storie/reel, quadrato e orizzontale;
- anteprima responsive e didascalia pronta da copiare;
- patch dedicate a se stessi, amici, gruppi o situazioni, con destinatario facoltativo;
- autore, tono e invito “Sei stato patchato” integrati nell'immagine;
- suggerimenti rapidi facoltativi e link locale per creare una contro-patch;
- moneta Bit ufficiale con B cromatica, riutilizzata in tutta l'interfaccia;
- Username stabile con primo cambio gratuito e cambi successivi da 200 Bit;
- Nome visualizzato gratuito e separato, usato anche per gli easter egg;
- level-up 3D con breve riff metal originale, senza sottofondo continuo;
- esportazione e condivisione delle patch disponibili soltanto dopo la pubblicazione;
- pulsante di condivisione rapida nell'archivio per le patch pubblicate;
- centro notifiche locale con aggiornamenti correnti e passati, attività di gioco e timestamp;
- popup-regalo animato per celebrare i 44 Bit iniziali dopo le Novità;
- PWA installabile con icone dedicate;
- interfaccia responsive e ottimizzata per smartphone.

## Patchy

Patchy è la mascotte ufficiale di PatchMe: una piccola creatura digitale nata da un aggiornamento.

Il simbolo `+` rappresenta miglioramenti e nuove funzionalità, mentre i pixel dell'antenna reagiscono ai diversi momenti dell'app.

| Classico                                            | Pensieroso                                              | Festeggia                                               | Bug trovato                                     |
| --------------------------------------------------- | ------------------------------------------------------- | ------------------------------------------------------- | ----------------------------------------------- |
| ![Patchy classico](public/assets/patchy-mascot.png) | ![Patchy pensieroso](public/assets/patchy-thinking.png) | ![Patchy festeggia](public/assets/patchy-celebrate.png) | ![Patchy buggato](public/assets/patchy-bug.png) |

## Stato del progetto

PatchMe è attualmente in **1.0.0 Stabile**.

Il flusso locale è pronto per creare, modificare, pubblicare ed esportare patch, con progressione e personalizzazione salvate nel browser. Le evoluzioni successive non cambieranno il principio della versione 1.0: l'app resta utilizzabile anche senza account.

### Limiti attuali

- i dati sono salvati soltanto nel browser utilizzato;
- cancellando i dati del sito si perdono impostazioni e patch;
- non esistono ancora account o sincronizzazione tra dispositivi;
- i link pubblici alle singole patch non sono ancora disponibili.

## Roadmap

### Prossimi aggiornamenti

- correzioni mirate e miglioramenti basati sull'uso reale della 1.0;
- mantenimento della compatibilità dei dati locali e verifica delle regressioni pertinenti.

Backend, account e sincronizzazione non sono attività attive della stabilizzazione 1.0.

### Più avanti

- autenticazione e recupero dell'account;
- database e sincronizzazione tra dispositivi;
- profili, lore personale e personaggi collegati;
- reazioni tematiche e patch di gruppo;
- applicazione Android.

## Privacy

PatchMe 1.0 non invia le patch a un server. Impostazioni e contenuti restano nel `localStorage` del dispositivo, salvo quando l'utente decide volontariamente di esportare o condividere un'immagine.

## Uso dell'intelligenza artificiale

PatchMe è un progetto sviluppato con il supporto di strumenti di intelligenza artificiale.

L'AI è stata utilizzata per assistere la progettazione, la generazione e revisione del codice, la scrittura di alcuni contenuti e la creazione delle immagini di Patchy. Idea, direzione del prodotto, scelte funzionali, test e decisioni finali sono curati da [Fabio Zagaria](https://github.com/fabiozagaria).

Il codice generato o suggerito viene verificato tramite build, lint e test manuali prima della pubblicazione.

## Stack tecnico

- React 19 e TypeScript;
- TanStack Start e TanStack Router;
- Vite;
- Tailwind CSS;
- Radix UI;
- Zod;
- `html-to-image`;
- Vercel per il deploy.

## Avvio locale

Requisiti:

- Node.js;
- npm.

```bash
git clone https://github.com/fabiozagaria/patchme-game.git
cd patchme-game
npm install
npm run dev
```

Comandi disponibili:

```bash
npm run dev      # server di sviluppo
npm run build    # build di produzione
npm run preview  # anteprima della build
npm run lint     # controllo del codice
npm run format   # formattazione
```

## Struttura principale

```text
src/
├── components/   Componenti dell'interfaccia e Patchy
├── config/       Configurazione centrale dell'app
├── lib/          Modelli, validazione, persistenza ed esportazione
├── routes/       Pagine TanStack Router
└── state/        Stato globale dell'app

public/
└── assets/       Mascotte, pose e icone installabili
```

## Feedback

PatchMe cresce attraverso utilizzo reale e feedback concreti. Se trovi un bug o hai un'idea, puoi segnalarla tramite GitHub oppure seguire gli aggiornamenti su [@patchmegame](https://t.me/patchmegame).

---

<div align="center">
  Creato da <a href="https://github.com/fabiozagaria">fabiozagariadev</a> con l'aiuto di Patchy 💚
</div>

## Tema della pagina

Il pulsante sole/luna nell’intestazione consente di cambiare tema e ricorda la scelta nel browser.
