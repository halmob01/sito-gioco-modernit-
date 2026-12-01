# Inventario dei componenti riutilizzabili — Gioco della modernità — derivazione del template

Analisi 2026-12-01 del ramo main (istantanea di origine del ramo della PR). Richiesta del docente: inventario trasversale. Solo documentazione, nessuna modifica a runtime, deploy o dati.

Il nome del repository suggerisce un gioco sulla modernità, ma i sorgenti controllati contengono ancora Feudo (476–900). I sette blob sotto sono identici byte per byte a sito-game-template1 nella verifica del 1 dicembre 2026. Non sono sette nuovi componenti: sono sette duplicati di quelli censiti nella PR del template.

## Legenda

P = portabile dopo verifica; E = estrarre/adattare; D = riferimento progettuale o dati; X = non riutilizzare l'implementazione. A = prioritario, B = utile, C = solo se necessario. I riferimenti sono ai sorgenti presenti o, quando dichiarato, a contratti/documentazione; non equivalgono a test eseguiti.

## Componenti

| ID | Sorgente | API/elementi | Funzione | Applicazione | Valutazione e vincoli |
|---|---|---|---|---|---|
| MT01 | [motore.js](../motore.js) | 4f9121d866d4fb4c7986f0578d578638d59c5b84 | ORDERS, tick, checkCrisis, feudoScore, ending | Duplicato del core Feudo/template | D/A: vedi T01–T03; non scegliere questo fork come origine autonoma |
| MT02 | [contenuti.js](../contenuti.js) | 18fcc457f043f796f47a76ce928b021db63128d9 | TURNS, CH, EVENTS; caduta di Roma, castelli e poteri locali | Dati del primo Feudo | D/C: non sono contenuti della modernità; non inventare una conversione già fatta |
| MT03 | [interfaccia.js](../interfaccia.js) | dc84ef5e17aa064c074ba67f562e1db90337c045 | Pannelli evento/ordine/risultato/quiz | Duplicato dell'interfaccia | D/B: riferimento T05 |
| MT04 | [mappa.js](../mappa.js) | 3d7fc4246ae2237a72b28c91662648253eea150e | Mappa canvas, animazioni, hotspot | Duplicato del renderer | D/B: riferimento T06 |
| MT05 | [i18n.js](../i18n.js) | b2260475129a4f0744359b3fea351c1cafb45598 | Dizionario arabo e pattern | Duplicato localizzazione | D/B: riferimento T08 |
| MT06 | [comune.js](../comune.js) | d869ab1e674010244efbc77e1ac5f3df5af64286 | Globali, coordinate e storage | Duplicato stato applicativo | D/C: riferimento T09 |
| MT07 | [prologo.js](../prologo.js) | 4b41a212a27b169c725a1b41ae9a89c55ca60a4d | Primitivi e scene SVG | Duplicato asset/prologo | D/B: riferimento T07 |

## Adozione

Confronto tramite SHA Git dei sette file su main di entrambe le repo. Non confrontati tutti i file/configurazioni e non dichiarata identità completa dei repository. Origine di riuso: [sito-game-template1](https://github.com/halmob01/sito-game-template1) e [sito-feudo](https://github.com/halmob01/sito-feudo). Il gioco realmente tematizzato come catena della modernità è modernit--semplice; non confondere i due progetti. Per una nuova simulazione usare i contratti di Laika, mantenendo le meccaniche di Feudo solo se pertinenti.

## Limiti e manutenzione

Analisi statica di sorgenti e contratti selezionati; non eseguiti test, browser, partite, verifiche di licenza, sicurezza o servizi remoti. Prima di importare fissare commit, licenze, dipendenze, schema, API e test; preferire moduli canonici condivisi a fork divergenti. Registrare adattamenti ed evidenze nel progetto ricevente. Aggiornare questo inventario quando cambiano le componenti.
