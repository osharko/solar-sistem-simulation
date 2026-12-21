# Prompt — Sistema Solare 3D interattivo in un singolo file HTML

> Prompt pulito e completo: specifica iniziale + tutte le richieste emerse durante lo sviluppo.
> Serve per rigenerare da zero il progetto `sistema-solare.html`.

## 1. Obiettivo e formato
- Un unico file HTML autonomo: `sistema-solare.html`. ES6+, vanilla JS, nessuna build, nessun altro file locale.
- Three.js via CDN con import map e versione fissata (`three@0.187.0` su jsDelivr) + addons `OrbitControls` e `CSS2DRenderer`.
- Interfaccia interamente in italiano, stile glassmorphism scuro (pannelli "vetro" con blur, bordi sottili, testo chiaro).
- Obiettivo 60 fps, nessun errore in console.
- Deve funzionare anche offline: al primo avvio servono solo le librerie dalla CDN; dati e texture di riserva sono inclusi nel file. Se il CDN non risponde, mostrare un messaggio chiaro (guardia di avvio), mai una pagina vuota.

## 2. Corpi celesti e dati astronomici
- Sole + 8 pianeti + 5 pianeti nani (Cerere, Plutone, Haumea, Makemake, Eride) + 3 asteroidi nominati (Vesta, Pallade, Igea) + ~20 lune + cintura principale (InstancedMesh, ~4500 oggetti, con i vuoti di Kirkwood) + cintura di Kuiper.
- Orbite kepleriane J2000 (a, e, i, nodo, perielio, longitudine media, periodo) risolte ogni frame con Newton-Raphson.
- Periodi verificati: Terra 1 giro/anno, Mercurio ~4,15 giri/anno, Nettuno ~1/165 di anno.
- Elementi di pianeti nani e asteroidi nominati: marcati in scheda come "approssimati".
- Correzioni ai dati della tabella iniziale — usare i valori NASA:
  - Plutone: obliquità 122,5° (non 57°).
  - Eris: rotazione 15,786 giorni (sincrona con Dysnomia, Szakáts 2023), non 25,9 h.
  - Haumea: P = 103,700 giorni; Makemake: P ≈ 112,100 giorni (niente errori da 10×).
  - Rotazioni retrograde (Venere, Urano, Plutone; luna Tritone) gestite con obliquità > 90° / periodo negativo.
- Saturno con anelli visibili e divisione di Cassini; Urano "sdraiato" con asse ~97,8°; Venere in rotazione retrograda.

## 3. Immagini e texture — devono caricare DAVVERO nel browser
- Ogni scheda mostra una foto reale NASA/ESA/ESO via Wikimedia Commons, con credito, licenza e link alla fonte.
- Fallback: se una foto non è caricabile (es. offline), sostituirla con la texture procedurale del corpo e mostrare una nota "immagine non disponibile".
- Texture 3D dei pianeti: mappe reali e veritiere (continenti, bande, crateri), non forme procedurali quando la rete è disponibile.
  - `solarsystemscope.com` NON invia header CORS: il browser rifiuta le sue immagini. NON usarlo come sorgente diretta.
  - Usare il mirror delle stesse texture Solar System Scope (CC BY 4.0) su Wikimedia Commons (`upload.wikimedia.org`), che invia `access-control-allow-origin: *`.
  - Le miniature di Wikimedia accettano solo taglie di una lista fissa e sono servite da `thumb.wikimedia.org`: generare gli URL via API Commons (`prop=imageinfo&iiprop=url&iiurlwidth=…`, gestendo `continue`), non inventare percorsi `/1200px-…`.
- Texture procedurali su canvas 2D, sempre generate per prime (offline-safe): bande con turbolenza per i giganti gassosi, crateri, macchie, calotte polari, vulcani (Io), lineae (Europa), solchi (Encelado), emisfero bicolore (Giapeto), Grande Macchia Rossa, granulazione solare, continenti/nuvole/calotte per la Terra, texture degli anelli con divisione di Cassini, alone per il Sole.
- Upgrade asincrono: quando la texture reale arriva dalla rete, sostituisce quella procedurale; in caso di errore resta la procedurale, in silenzio.

## 4. Scale e controllo del tempo
- Due scale animabili con transizione fluida (blend interpolato):
  - "Didattica": distanze logaritmiche, es. `60·log10(1 + rUA·149,598/20)`; raggi compressi, es. `2·(rKm/6371)^0,4`; distanze lune logaritmiche sul raggio del pianeta.
  - "Realistica": 1 unità di scena = 1 milione di km (`rKm/1e6`).
- Orbite, cinture, griglia e dimensioni si ricompongono durante la transizione.
- Controllo del tempo da tempo reale a 10 anni/secondo: slider logaritmico + preset (tempo reale, 1 giorno/s, 1 mese/s, 1 anno/s), pausa, pulsante "Oggi", data simulata formattata in italiano.
- Opzioni attivabili: etichette, linee delle orbite, scie dei pianeti, griglia dell'eclittica, cintura di Kuiper.

## 5. UI / UX / accessibilità
- HUD con titolo e data simulata; pannello comandi "vetro" comprimibile; timebar; selettore rapido (pills) con tutti i corpi.
- Scheda dettagli navigabile (precedente/successiva) con: foto + crediti, descrizione, elenco "Lo sapevi che…", tabella dati (massa, diametro, gravità, densità, temperatura, giorno, anno, distanza, velocità, eccentricità, inclinazioni, atmosfera, lune), lune cliccabili che aprono la loro scheda. Su mobile: bottom-sheet.
- Hover con tooltip; clic semplice = scheda; doppio clic = inquadra e segui il corpo; `Esc` chiude la scheda; pulsante "Vista generale"; tour automatico ciclico.
- Etichette CSS2D cliccabili; le etichette delle lune compaiono solo da vicino.
- Rispettare `prefers-reduced-motion` (transizioni istantanee, niente animazioni superflue); controlli con `aria-*`; messaggio dedicato se WebGL non è disponibile.

## 6. Dettagli tecnici consigliati
- Renderer: `logarithmicDepthBuffer: true`, tonemapping ACES Filmic, `pixelRatio ≤ 2`, near/far ampi (la scena va da 0,1 a decine di migliaia di unità).
- Luce puntuale al Sole con `decay 0` (nessuna attenuazione) + ambiente debole; stelle di sfondo come `Points`.
- Gerarchia per ogni corpo: gruppo (posizione orbitale) → tilt (obliquità) → spin (rotazione quotidiana) → mesh; anelli nel piano equatoriale; lune figlie del gruppo del pianeta.
- Scie come ring-buffer con `copyWithin`; orbite rigenerate solo quando cambia la scala.

## 7. Checklist di accettazione
- [ ] Periodi kepleriani corretti (Terra 1/anno; Mercurio ~4,15; Nettuno ~1/165).
- [ ] Anelli di Saturno, asse ~98° di Urano, Venere retrograda.
- [ ] Toggle scala didattica/realistica animato, con tutto che si ricompone.
- [ ] Schede navigabili: foto reali che CARICANO (CORS verificato), crediti visibili, fallback procedurale offline.
- [ ] Texture 3D reali che CARICANO nel browser (fonte con `ACAO: *`), mai blocchi procedurali quando c'è rete.
- [ ] Hover/clic/doppio clic, tour, vista generale, tastiera, reduced-motion.
- [ ] Nessun errore in console; 60 fps; file singolo autonomo; messaggi chiari se CDN o WebGL mancano.

## 8. Richieste emerse durante lo sviluppo (da soddisfare subito)
1. "Le mappe dei pianeti non sono veritiere": le texture reali dovevano essere applicate al 3D; il bug era l'assenza di CORS su solarsystemscope.com → usare il mirror Wikimedia con `ACAO: *`.
2. "Nel dettaglio non carica la texture": le foto delle schede dovevano caricare → rigenerare le miniature via API Commons (taglie ammesse, host `thumb.wikimedia.org`).
3. "Perché il Sole gira?": il Sole non è immobile — ha rotazione differenziale (~25,4 giorni all'equatore, ~34 ai poli); la simulazione la mostra e la scheda del Sole la spiega.
4. Consegna: file pronto nel workspace + nota breve (≤10 righe) sulle scelte di CDN, immagini e scale.