Questa è una guida per chi non ha mai giocato a dama, ci sono le regole e come usare il programma

## Regole del gioco
La dama si gioca in due su una scacchiera, ogni giocatore inizia con 12 `damine`  

L'obiettivo del gioco è lasciare il nemico con niente a parte disperazione, ciò può essere fatto mangiando tutte le sue damine o facendogli scrivere `RESIGN` nella linea di comando  

La damina si può muovere in diagonale di una casella e non può voltarsi
La sua missione è arrivare dall'altra parte della scacchiera (senza morire e mangiando più nemici possibie) e diventare una `damona`  
Il `damone` si può muovere anche indietro e ignora gli attacchi delle damine

Quando una damina assassina senza pietà un nemico avanza di 2 caselle invece che di 1.

Il gioco finisce quando un giocatore si arrende o non ha più mosse da fare

###   Come fare le mosse
Ci sono 3 tipi di mosse: `move` `eat` `blow`

1) `move` Come puoi aver immaginato, si usa quando vuoi muovere uno dei tuoi pezzi.  
Per muoversi basta scrivere le coordinate della casella dove è ubicatala tua damina e quella dove vuoi andare, separate da `-`  
Ad esempio se vuoi muovere la tua damina in colonna A riga 3 verso colonna B riga 4 scrivi  

   A3-B4


2) `eat`, usalo quando vuoi uccidere un soldato nemico. La sintassi è praticamente uguale a quella di `move` però devi usare `x` invece di `-`  
(Questa volta la tua damina mangia il nemico in B4 e si muove in C5)  

    A3xB4

3) `blow`, questa è per quando il tuo nemico è uno stolto e vuoi ricordargielo.  
Soffiare (blowing) un pezzo ti permette di cecchinare una damina nemica che si stava riposando e fare un'altra mossa all stesso turno!  
In altre parole se il tuo nemico avrebbe potuto mangiare una tua damina ma si è `mosso` invece di `mangiare`, puoi "soffiarlgli" il pezzo con cui avrebbe mangiato il tuo giu dal tavolo  

Per esempio se il pezzo nemico in C5 avrebbe poututo `mangiare` la tua damina in B4, ma il tuo nemico ha deciso di `muovere` un altro pezzo allora tu puoi `soffiare` il pezzo nemico `e` muovere/mangiare un altro pezzo  
Tutto quello che devi fare è scrivere quello che il tuo nemico avrebbe dovuto fare usando un `*` invece di `x`, poi mettere un `_` e scrivere l'altra mossa che vuoi fare  

Per esempio se il nemico doveva `C5xB4`, ma ad esempio ha fatto `H6-G5`, tu puoi scrivere `C5*B4` per soffiare e `_E3-F4` per muovere


    C5*B4_E3-F4

Un riassunto di questa pagina e una lista dei `comandi` può essere vista sempre scrivendo `aiuto` nella linea di comando
