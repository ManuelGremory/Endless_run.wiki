# Endless RPG - Wiki

Benvenuto nella documentazione del progetto Endless run, sviluppato per il corso di Metodologie di Programmazione (A.A. 2025/26) - Università di Camerino.

Endless run è un'applicazione Java con interfaccia grafica (Swing) che simula un classico videogioco di ruolo (RPG) a turni con progressione infinita. Il giocatore crea il proprio eroe, e affronta una serie continua di nemici, generati proceduralmente e di difficoltà crescente, in battaglie 1 vs 1. 

Il progetto è stato sviluppato seguendo i principi SOLID, il pattern MVC (Model-View-Controller), le regole del Clean Code e le metodologie apprese durante il corso, con particolare attenzione all'estendibilità (ad esempio nell'aggiunta di nuove abilità o nemici) e alla netta separazione delle responsabilità tra logica di gioco e interfaccia utente.

## Indice

* [Funzionalità implementate](#funzionalità-implementate)
* [Architettura del progetto](#architettura-del-progetto)
* [Responsabilità delle classi](#responsabilità-delle-classi)
* [Interfacce e astrazioni](#interfacce-e-astrazioni)
* [Principi SOLID](#principi-solid)
* [Persistenza dei dati](#persistenza-dei-dati)
* [Interfaccia grafica](#interfaccia-grafica)
* [Miglioramenti futuri](#miglioramenti-futuri)
* [Uso dell'AI](#uso-dellai)

---

## Funzionalità implementate

* **Creazione Eroe:** Inserimento del nome tramite schermata di avvio.
* **Combattimento a turni:** Scontri 1 contro 1. Il giocatore può scegliere se sferrare un attacco fisico base o utilizzare un'abilità speciale.
* **Gestione Abilità:** Sistema di Skill (Cura Magica, Colpo Critico, Palla di Fuoco) con limitazione di utilizzi (cariche).
* **Progressione (Livellamento):** Ottenimento di XP alla sconfitta dei nemici. Al Level Up, il giocatore compie una scelta tattica: potenziare le statistiche base (HP e Attacco) o apprendere una nuova abilità dal `SkillRegistry`.
* **Nemici procedurali:** I nemici nascono con nomi casuali e statistiche che scalano dinamicamente in base al livello attuale del giocatore.
* **High Score:** Tracciamento del numero massimo di uccisioni consecutive.
* **Salvataggio e Caricamento:** Salvataggio dello stato della partita, delle statistiche, delle abilità e delle relative cariche residue, permettendo di interrompere e riprendere il gioco in un secondo momento.

## Architettura del progetto

Il progetto adotta rigorosamente il pattern architetturale MVC (Model-View-Controller):

1. **Model (`it.unicam.cs.mpcg.rpg129203.model`):** Contiene l'intero stato del dominio applicativo. Le classi qui non conoscono in alcun modo la grafica. Gestiscono la logica degli scontri (`GameEngine`), l'evoluzione del `Player` e le meccaniche delle `Skill`.
2. **View (`it.unicam.cs.mpcg.rpg129203.view`):** Contiene i componenti Swing (`SwingStartView`, `SwingGameView`) per l'interazione con l'utente. Ricevono input e li demandano ai Controller, esponendo metodi per essere aggiornate dai Controller stessi.
3. **Controller (`it.unicam.cs.mpcg.rpg129203.controller`):** Fanno da intermediari. `AppController` gestisce il flusso dell'applicazione a macro-livello (avvio, salvataggio, game over, passaggio da Start a Game). `GameController` gestisce la logica del micro-livello, coordinando il `GameEngine` e la `GameView` durante il combattimento turno per turno.

## Responsabilità delle classi (Panoramica)

**Model:**
* `Character` (Astratta): Definisce i tratti comuni di un'entità combattente (nome, hp, attacco, livello).
* `Player`: Estende `Character`. Aggiunge la gestione di XP, Level Up e inventario delle Abilità (`Skill`).
* `Enemy`: Estende `Character`. Istanzia un nemico con statistiche che scalano al livello fornito.
* `GameEngine`: Classe "facciata" del modello per il combattimento. Mantiene i riferimenti al Player e al nemico corrente, processando l'esito dei turni.
* `SkillRegistry`: Classe semplificata che istanzia e fornisce un elenco delle abilità di gioco.
* `SaveData`: Un Data Transfer Object (DTO) per strutturare in modo semplice i dati da serializzare.

**Persistenza (Model):**
* `JsonSaveSystem`: Implementa l'interfaccia `SaveSystem` serializzando/deserializzando l'oggetto `SaveData` su un file JSON usando tecniche di manipolazione stringhe ed espressioni regolari.

**Controller:**
* `AppController`: Inizializza l'applicazione, carica i record precedenti e instrada verso una nuova partita o un caricamento.
* `GameController`: Riceve gli eventi dei bottoni "Attacca" o "Usa Abilità", invoca i metodi del `GameEngine`, preleva i messaggi di testo (Log) di ritorno e dice alla `View` di mostrarli e aggiornare le barre della vita.

**View:**
* `SwingStartView`: Schermata principale (titolo, nome, bottoni avvia/carica).
* `SwingGameView`: Finestra di gioco con log degli eventi di battaglia, pulsantiera per le abilità e resoconto statistiche.

## Interfacce e astrazioni

* `Skill`: L'interfaccia cardine per il sistema di abilità. Obbliga ogni abilità concreta (es. `HealSkill`, `FireballSkill`) a implementare il metodo `execute(Character user, Character target)` che definisce la logica applicativa, oltre alla gestione degli utilizzi residui.
* `SaveSystem`: Astrazione della logica di salvataggio (`save()`, `load()`). Permetterebbe in futuro di implementare facilmente un salvataggio su Database o XML senza alterare il resto del codice, sfruttando la Dependency Injection nel Controller.

## Principi SOLID applicati

* **Single Responsibility Principle (SRP):** Il codice è altamente coeso. `GameEngine` fa i calcoli, `JsonSaveSystem` gestisce solo la scrittura su file, la View si preoccupa solo dei bottoni e delle etichette.
* **Open/Closed Principle (OCP):** Il sistema delle abilità è aperto all'estensione. Per aggiungere una nuova abilità (es. "Scudo di Ghiaccio") basta creare una nuova classe che implementa `Skill` e registrarla nel `SkillRegistry`, senza dover toccare la logica del `GameEngine` o di `Player`.
* **Liskov Substitution Principle (LSP):** `Player` e `Enemy` sono intercambiabili quando considerati come `Character` (es. nel target delle `Skill`).

## Persistenza dei dati

I salvataggi avvengono su un semplice file di testo locale (`savegame.json`). Non appoggiandosi a librerie esterne pesanti, la conversione oggetto-stringa viene fatta manualmente nel `JsonSaveSystem`, garantendo leggerezza.
Vengono salvati: nome eroe, statistiche correnti, livello, record uccisioni (`highScore`), progresso XP e l'elenco delle abilità apprese con le relative cariche residue, in modo che la difficoltà e le risorse siano esattamente come il giocatore le aveva lasciate.

## Interfaccia grafica

Costruita interamente in `javax.swing.*`. È basata sull'utilizzo dei `LayoutManager` (es. `GridLayout`, `FlowLayout`, `BorderLayout` ipotizzabile nella GameView) per rendere il posizionamento degli elementi fluido e gestibile. Le Viste esportano interfacce pubbliche minime necessarie ai Controller per modificare il testo in base all'avanzamento del gioco, mantenendo cieche le classi Swing rispetto all'infrastruttura del Model.

## Miglioramenti futuri

* **Inventario e Oggetti:** Aggiungere un sistema di consumabili (pozioni di cura, ricarica abilità) droppabili dai nemici.
* **Equipaggiamento:** Inserire armi e armature per modificare in modo permanente le statistiche base dell'eroe.
* **Salvataggio avanzato:** Adottare librerie esterne come Gson o Jackson per una manipolazione del JSON più robusta rispetto alle regex, e permettere slot di salvataggio multipli.
* **Audio ed Effetti visivi:** Integrare file audio ed elementi grafici più curati nella UI di Swing.

## Uso dell'AI

L'Intelligenza Artificiale è stata impiegata come un **partner di supporto** e affiancamento durante lo sviluppo del codice, fungendo da strumento di confronto tecnico senza mai sostituirsi alla programmazione attiva.

Il suo contributo è stato prezioso e si è concentrato principalmente sui seguenti aspetti:

* **Architettura e Design Pattern:** Confronto attivo sulle migliori modalità per strutturare il pattern MVC e per applicare rigorosamente i principi SOLID, garantendo una netta separazione delle responsabilità tra logica di gioco e interfaccia.
* **Refactoring e Generalizzazione:** Spunti mirati su come snellire le classi, astrarre i concetti (come nel caso dell'interfaccia `Skill` o del sistema di salvataggio) e scrivere un codice più pulito e manutenibile.
* **Brainstorming sulle meccaniche:** Supporto concettuale nel bilanciamento matematico delle logiche di gioco, come lo *scaling* delle statistiche dei nemici in base al livello e la progressione dei punti esperienza.

L'uso dell'AI è stato mantenuto entro confini di supporto responsabile, evitando qualsiasi forma di sovrautilizzo passivo: l'implementazione della logica di gioco, le scelte di design e la scrittura del codice rimangono interamente comprese, verificate e modellate a mano, garantendo la piena padronanza di ogni componente del sistema.