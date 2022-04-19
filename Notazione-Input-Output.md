## Input  
Cio che il programma (Apium | CP) legge da input  
`[FASE]:[COMANDO]`  

Dove la `FASE` è la fase corrente della partita (rispetto alla procedura di input).  
Le fasi di input sono usate per differenziare i vari comandi. Non corrispondono alle fasi dell'interlocutore


|Fase|Comando|
|:-----|:-----|
|0 ~ Inizializzaione|[Colore] 0 = B, 1 = N|
|1 ~ Gioco|[Mossa] Il bianco una volta raggiunts la fase <br />di gioco deve produrre la prima mossa.<br />Successivamente il programma interlocutore di occupa<br /> di veicolare le mosse di un programma all'altro.<br />La [mossa] in input viene processata.<br />Una mossa di risposta verrà prodotta|
|2 ~ Fine gioco|[FINE] Lo ricevono tutti i programmi per finire correttamente<br />0 = Vince il Bianco<br />1 = Vince il Nero<br />3 = Patta|  

Le notazioni di input sono completamente separate da quelle di Output



## Output

Cio che il programma (Apium | CP) produce in Output.  

Un messaggio di output assume la forma
`[FASE]:[COMANDO]`  

Dove la `FASE` è la fase corrente della partita (rispetto alla fase di output), il `COMANDO` è una direttiva

|Fase|Comando|
|:-----|:-----|
|0 ~ Conferma Inizializzazione|[STATO] 0 = OK, 1 = ERRORE<br />Usato per confermare il colore e la correttezza<br />dell'inizializzazione del programma<br />Nel caso 1 si abortisce|
|1 ~ Gioco|[MOSSA] La mossa è prodotta se:<br />I)  Il programma è bianco ed è la prima mossa, va prodotta automaticamente<br />II) In ogni altro caso la mossa in output è il fruttodella relazionea catena<br /> prodotta dall'interlocutore|
|2 ~ Fine Gioco|[FINE] Prodotto da un programma quando non ha senso produrre la mossa<br /> perchè la partita è a uno stato terminale<br />0 = Vince il Bianco<br />1 = Vince il Nero<br />2 = Patta|