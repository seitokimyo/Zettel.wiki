# LINEE GUIDA ZETTELKASTEN

## Obiettivo
Queste linee guida formulano il flusso di lavoro degli appunti in modo da facilitare la loro reperibilità e garantire una loro evoluzione o archiviazione. Il metodo di raccolta è ispirato a evergreen e zettelkasten. 
> [!note]
> evergreen a sua volta è l'elemento base del sistema secondbrain


## Tipi di appunti
Gli appunti sono una qualsiasi unità elementare di conoscenza prodotta dall'autore. Può pertanto assumere molteplici forme. Per entrare nel zettelkasten è però necessario garantire una delle forme sotto riportate:
* txt in formato markdown
* pagina wiki
* foto
* pagina fisica (scritta a mano/ stampata)

>[!IMPORTANT]
>
>Non tutti gli appunti fanno parte del sistema di zettelkasten

## Workflow
Si descrive di seguito il processo di lavoro (workflow) degli appunti[^1]. 
Il workflow comprende cinque fasi: catturare, elaborare, rivedere, produrre e riflettere sull'informazione. Esaminerò ogni passaggio di seguito.

**Cattura.** Quando ho un pensiero che desidero riprendere, ne prendo nota. A volte lo faccio su un post-it in tasca durante una corsa. Altre volte, è una nota digitale sul mio telefono. Non importa dove catturo inizialmente l'idea, purché trovi il tempo per elaborare e rivedere la nota.

**Elaborazione.** Dopo che le note sono state (spesso disordinatamente) catturate, devo elaborarle, renderle leggibili, comprensibili e ordinate. Se la nota non ha più valore, come una lista della spesa che non devo consultare, la butto via. Se invece devo rivedere la nota, come le note di una riunione, le riassumo, scrivo azioni e digitalizzo gli aspetti importanti della nota. Ad esempio, trasferisco le azioni pendenti al mio gestore delle attività.

**Revisione.** Cerco di rivedere le note almeno una volta a settimana. Ho un compito ricorrente che mi ricorda di rivedere le mie note analogiche e digitali. Rileggo gli appunti recenti sui quaderni analogici e integro le note importanti nelle mie app digitali (scansioni, brevi riassunti, ecc.). Rivedo eventuali note digitali non ordinate, i miei progetti attivi e le scadenze imminenti.

**Produzione.** Per me, produrre nuove informazioni spesso implica una forma di scrittura. Uso diverse note (su progetti, articoli, annotazioni, diagrammi) per creare schemi, che sviluppo in bozze e, alla fine, pubblicazioni. Ho scritto blog personali, articoli di ricerca accademica e articoli freelance. Mi piace il processo di scrittura e il mio sistema di prendere appunti è parzialmente responsabile di facilitare spazi che mi permettono di scrivere.

**Riflessione.** Quando riflettiamo, ci incoraggiamo ad essere attenti a ciò che altrimenti avremmo potuto perdere. Rifletto per essere consapevole di ciò che sto imparando dalla lettura del lavoro degli altri, dalla mia scrittura, dalle relazioni e da me stesso. La riflessione integra il processo di revisione. Oltre a ordinare le informazioni e riavvicinarmi ad esse, rifletto in modo più soggettivo e cerco di capire come mi sento riguardo alle note che ho preso.

```mermaid
graph LR
A{Cattura} 
    A -->|Rilevante| B(Elaborazione)
    A -->|Non rilevante| D[Eliminazione]
    B --> C{Revisione}
    C -->|Rilevante| E[Produzione]
    C -->|Non rilevante| F[Archiviazione]
```
## Strumenti
### Cattura
* **Note**: sul supporto digitale il modo più veloce ed efficace per prendere una nota è spesso un file txt
* **Foto**: molto spesso una foto è il miglior metodo di raccolta
* **scritta**: qualsiasi appunto scritto su supporto fisico (taccuino, agenda, post it)
### Elaborazione
In questa fase avviene una prima selezione degli appunti: quelli non rilevanti vengono eliminati, quelli rilevanti rielaborati perché possano entrare nel sistema.
In particolare il formato utilizzato per il sistema è il [[markdown]].



## Contenitori
**Github** quando si tratta di file pubblici github è uno dei contenitori migliori. Github inoltre può contenere i file in diverse modalità:
+ File sul repository
+ Pagina sul sito statico o post del blog
+ Pagina wiki

**Notion** ci sono appunti, spesso privati, che devono essere disponibili facilmente per un tempo indeterminato (per es. i riferimenti e gli orari del medico). In questo caso Notion è il miglior contenitore.

**Google Drive** Quando si tratta di file, prevalentemente privati ma possono esserci anche cartelle pubbliche, da rendere facilmente disponibili, ebbene una cartella Gdrive sembra essere la scelta migliore.

|Contenitore|Natura appunto|Tipo di appunto|Livello di strutturazione| 
|:---:|:---:|:---:|:---:| 
|GitHub|pubblico|txt, md, wiki, pagine statiche, blog|medio-alto|
|Notion|privato|md|alto|
|Google Drive|privato (anche pubblico)|file di tutti i tipi|medio-basso|

> [!TIP]
> 
> La scelta del contenitore è ampiamente discrezionale, spesso la scelta migliore è quella che rende l'appunto più facilmente disponibile. Altro aspetto da considerare è il livello di strutturazione: nella fase di cattura è tipicamente basso, con l'elaborazione passa a livelli più alti.


## Possibili evoluzioni
### Documenti particolari
* **Fatture, bollette** può essere utile prendere un appunto su un foglio google, in ordine di arrivo per tenere nota di scadenze e pagamenti
* **Dati bancari** si tratta più di un back up locale, che può valere la pena fare su Gdrive
* **indirizzario** contenendo informazioni private deve essere inserito in un contenitore privato (notion o Gdrive), ma ancora meglio sarebbe inserirlo in formati compatibili con la gestione di email

### Connessione tra appunti ###
Per organizzare gli appunti, facilitarne la consultazione e dare modo di creare e far emergere connessioni tra gli appunti

* **Indice generale** Per le pagine pubbliche, questa funzione viene svolta dalla home del sito statico
* **Nodi** Sono pagine tematiche che fungono da raccoglitore e snodi di diverse tematiche, possono emergere da appunti con tag simili.
I nodi possono essere denominati in vario modo: tracce, temi ecc... Attualmente la soluzione individuata è il wiki.
* **Link e tag** Link e tag servono per collegare diversi appunti: i tag individuano argomenti e ne fanno emergere di nuovi. I Link collegano tra di loro o ai nodi i diversi appunti. Si sta individuando la scelta tecnica migliore per questo aspetto.

> [!Warning]
> Link e tag sono un elemento organizzativo ma devono essere oggetto di revisione periodica perché non diventino invece un fattore di entropi


***
# Note #
[^1] questa parte la sto mutuando dal sito https://www.emilyhokett.blog/whats-your-core-note-taking-system/

# Tag #
[[Tag:metodi per prendere appunti]]



