# Welcome to the Software-Engineering-MyTrainy wiki!

### Project members:
* Erik Nielsen 209300 https://github.com/NielsenErik 
* Giulia Panozzo 211315 https://github.com/giuliapanozzo
* Nicola Gianuzzi 209309 https://github.com/NicolaGianuzzi

### Project idea:
La finalità di questo progetto è quella di creare un'applicazione che possa aiutare l'utente ad organizzare e pianificare i propri allenamenti.

### Links:
* Github repository: https://github.com/NielsenErik/Software-Engineering-MyTrainy
* Apiary: https://mytrainyopenapi.docs.apiary.io/#
* Heroku deploy: https://mytrainy.herokuapp.com/ 

### Organizzazione repository sprint #1:
Repository presenta la seguente organizzazione:
* file principale di avvio index.js
* directory app:
  * app.js redirige routing
  * authentication.js, getCard.js, card.js, tokenchecker.js, user.js sono file di back-end delle relative componenti
  * models, è la cartella che contiene i modelli per il database
* directory static:
  * index.html, pagina front-end di login e reindirizzamento
  * registration.html, pagina front-end di registrazione
  * script.js, file di middleware tra front-end e back-end
* directory db: parte di back-end con mongoDB
* directory errors: costumizza gli errori
* directory middleware: gestisce errori middleware

### Organizzazione repository sprint #2:
Dato l' apporto improvviso di codice per la componente di front-end sviluppata in react, la repository è stata riorganizzata nel seguente modo:
* Client: qui risiede tutta la componente front-end sviluppata con react del servizio.
  * files App.js, index.js: contengono tutto il routing ai components e ai pages di react
  * directory public: presenta le semplici pagine static in html che fungono da collegamento a tutte la pagine di react
  * directory src: contiente tutte le directory e i file di react components, pages, bootstrap e css
* Server: contiene tutta la parte di server del servizio, la struttura interna a questa cartella è la medesima presente nello sprint #1 (ci sono componenti di back-end nuove per i programmi e per i corsi)

### Strategia di Branching Sprint #1:
Con il fine di evitare conflitti all' interno del branch Master, sono stati creati i branch *_Development per ciascuno degli sviluppatori del codice, in particolare i branch Erik_Development e Giulia_Development

### Strategia di Branching Sprint #2:
In quanto la fase di svuluppo è diventata più complessa e data la presenza di più collaboratori in questo sprint, è stato deciso di creare un branch per ogni singola nuova funzionalità o per ogni singolo processo in fase di sviluppo, ad esempio nel grafico dei branch si potrà notare come ci siano branch come "program" con una durata di sviluppo limitata, mentre branch di testing o di deploy, a causa di un lungo debugging, hanno una serie di commit più lunga.

### Stack tecnologico utilizzato: 
Abbiamo utilizzato lo stack tecnologico di tipologia MERN, costituito da uno stack JavaScript. È composto da 4 tecnologie: MongoDB, Express.js, React e Node.js. 
Uno dei maggiori vantaggi è la possibilità di creare applicazioni web caratterizzate da interfacce utente interattive.
MERN segue il tradizionale modello di architettura a 3 livelli, incluso il livello di visualizzazione front-end (React.js), il livello dell'applicazione (Express.js e Node.js) e il livello del database (MongoDB). 

### Product Backlog:
https://docs.google.com/spreadsheets/d/101tVejjjR3Dt12v4R_bqRnZfax92FSRIUxuyqtZy57s/edit?usp=sharing

### Definizione di Done:
All'interno del gruppo è stata pensata questa definizione di Done formata dai seguenti punti:
* documentazione del codice presente e aggiornata 
* principali funzionalità testate a un 70%
* revisione del codice effettuata
* caricamento del codice su GitHub
* singolo componente del gruppo ritiene le precedenti condizioni rispettate 

### Test Cases: 
https://docs.google.com/spreadsheets/d/1bjLI2JFOFnb-mAC2QKEo1FgJqTuTgeNN4zYyF7wvnPA/edit?usp=sharing

### Sezione Sprint #1:
* Goal: https://docs.google.com/document/d/1nWT-yqiY4vtXprA6thbddeZYivDC0fnNGryM2PL_iUA/edit?usp=sharing
* Sprint Planning: https://docs.google.com/spreadsheets/d/1F_EXhyJsmWuIcHBM_2EPQYCyLe3pM8wGuwB-t7w9_Yw/edit?usp=sharing
* Backlog Sprint#1 e Burndown Chart: https://docs.google.com/spreadsheets/d/1F_EXhyJsmWuIcHBM_2EPQYCyLe3pM8wGuwB-t7w9_Yw/edit?usp=sharing
* Sprint Review: https://docs.google.com/document/d/1nWT-yqiY4vtXprA6thbddeZYivDC0fnNGryM2PL_iUA/edit?usp=sharing
* Product Backlog refinement: https://docs.google.com/document/d/1nWT-yqiY4vtXprA6thbddeZYivDC0fnNGryM2PL_iUA/edit?usp=sharing
* Sprint retrospective: https://docs.google.com/document/d/1nWT-yqiY4vtXprA6thbddeZYivDC0fnNGryM2PL_iUA/edit?usp=sharing

### Sezione Sprint #2: 
* Goal: https://docs.google.com/document/d/12PFC0hLgobUNAOR2gbLn9Q5uSWnjEbpjqgSXp-8kjxA/edit?usp=sharing
* Sprint Planning and Review: https://docs.google.com/spreadsheets/d/1cK0C46GVHuEiy-oEUNTrP1AnpzcMW_6ZPbByYqf_ZaU/edit?usp=sharing
* Backlog Sprint#2 e Burndown Chart: https://docs.google.com/spreadsheets/d/1MS7RM3qK9RRJbRlvtQOV7GF9fySM_PlJJVDDW1bsW10/edit?usp=sharing
* Product Backlog refinement: https://docs.google.com/document/d/12PFC0hLgobUNAOR2gbLn9Q5uSWnjEbpjqgSXp-8kjxA/edit?usp=sharing
* Sprint retrospective: https://docs.google.com/document/d/12PFC0hLgobUNAOR2gbLn9Q5uSWnjEbpjqgSXp-8kjxA/edit?usp=sharing

### Sezione finale:
* Diagramma infrastrutturale del deploy finale, CI/CD, stack tecnologico utilizzato: https://docs.google.com/document/d/160UnAVzo5ID9pO8hTWoLLd_Dm135NsTrka-W8syCDSM/edit?usp=sharing
* Conclusioni: https://docs.google.com/document/d/160UnAVzo5ID9pO8hTWoLLd_Dm135NsTrka-W8syCDSM/edit?usp=sharing

> 1. 