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
