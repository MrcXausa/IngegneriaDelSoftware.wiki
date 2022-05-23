## Introduction
### Students:
- Marco Xausa
- Mattia Meneghin
- Riccardo Gilli

### Project idea:
L’idea del nostro progetto è realizzare un sito web che permetta la visualizzazione delle statistiche di un torneo amatoriale di calcetto. Attraverso la piattaforma, l’organizzatore (MAF) potrà creare un torneo e gestire le iscrizioni delle squadre e la candidatura degli arbitri. Sarà disponibile una sezione notizie nella quale arbitri e giocatori potranno inserire informazioni e news. 
Oltre a questa funzione, ogni arbitro può accedere alla piattaforma per poter inserire i referti delle partite che ha arbitrato, con conseguente aggiornamento delle statistiche.
L’utente che visualizza il sito senza essere loggato potrà semplicemente vedere le classifiche dei gironi, il tabellone finale e la classifica marcatori. Inoltre potrà procedere a candidarsi come arbitro o iscrivere una squadra se quest'ultime sono ancora possibili. 


### links:
 - github: https://github.com/MrcXausa/IngegneriaDelSoftware.git
 - apiary: https://mrcxausa.docs.apiary.io/


## General 
### Repository organization
La repository, oltre alla root principale, ha tre cartelle, controllers, middlewares e models. Queste rispettivamente contengono gli l'implementazione degli endpoints, i middlewares necessari(ad esempio per il check del token di login) e gli schema per il database mongodb. Nella root sono presenti il file server.js (il principale) e il file routers.js che contiene tutte le routespossibili implementate. 
Sono presenti diversi file funzionali cone .gitignore e .env.sample. Nella cartella di progetto locale sono presenti alcuni file non caricati su github in quanto setup di servizi esterni contenenti credenziali d'accesso a servizi di autenticazione terzi (firebase-key.json)
### Branching strategy
feature branching
### Product backlog
link (primo foglio): https://docs.google.com/spreadsheets/d/1hJ5QkSRzjCNn2n8TOQD_BdcpN8CLl_1aP63Df5y8LuA/edit?usp=sharing
### Definition of done
- il codice è stato adeguatamente commentato 
- il codice è stato testato
- è stata scritta la documentazione
- il codice è stato committato e mergiato nella repository remota

## Sprint #1
### Goal
Il goal per questo sprint è implementare le funzioni primarie della piattaforma, ossia la registrazione e login del maf e la creazione del torneo. 
### Sprint planning
La programmazione dello sprint è stata tranquilla. La discussione riguardante quali user tories è stata abbastanza condivisa da tutti, vista la capacity iniziale. La stima degli effort ha visto spesso da parte dei tre membri stime diverse, dovute anche alla diversa esperienza dei componenti.
link sprint backlog e burndown chart (secondo foglio): https://docs.google.com/spreadsheets/d/1hJ5QkSRzjCNn2n8TOQD_BdcpN8CLl_1aP63Df5y8LuA/edit?usp=sharing
### Test cases
https://docs.google.com/spreadsheets/d/10BRcD4pxxC2xOm4vqWm0oPN-0ZCNahQYA83wal3I98w/edit?usp=sharing
### Sprint review
### Product backlog refinement
### Sprint retrospective


Github accounts:
- XausaMarco     : Marco Xausa
- Mattiamene1    : Mattia Meneghin
- riccardogilli  : Riccardo Gilli

Product backlog link: https://docs.google.com/spreadsheets/d/1hJ5QkSRzjCNn2n8TOQD_BdcpN8CLl_1aP63Df5y8LuA/edit?usp=sharing

Git branching strategy: feature branching

definition of done:
- il codice è stato adeguatamente commentato (con stato completato)
- il codice è stato testato
- è stata scritta la documentazione
- il codice è stato committato e mergiato nella repository remota

