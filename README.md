# numCMS

Un piccolo CMS basato su file.
La prima aplicazione di tale CMS è disponibile sul [sito di numerone](https://numerone.altervista.org)

# Come si utilizza:
Per prima cosa bisogna rendere illegibile, tramite htaccess, la cartella include.
In seguito bisogna creare un file con nome esplificativo per ogni pagina che si vuole creare nella cartella include.
IL file deve avere estensione php em deve avere la seguennte forma:

<img width="768" alt="2022-09-08 (2)" src="https://user-images.githubusercontent.com/49764967/189149863-f5eb0d21-28d6-4960-bedf-f977153e74b2.png">

In seguito bisogna aprire il file index.php, modificare il numero massimo che può assumere la variabile passata come get id, a seconda di quanti files di inclusione si è creato, ed infine bisogna costruire il menù usando la funzione menù che accetta in input:
l'id della pagina su cui si è
l'id che corrisponde alla pagina presa in seame dal menù
la dicitura del menù che si vuole far corrispondere

Tale funzione restituisce in output true se la pagina del menù è la corrispondente, false altrimenti, e se è true bisogna includere il relativo file.

A questo punto il menù può continuare ed alla fine si mostra il contenuto della variabile contenuto.

<img width="768" alt="2022-09-08 (3)" src="https://user-images.githubusercontent.com/49764967/189151543-80533429-a9fd-43ce-8ff4-6f78fa79bc92.png">

# Cosa c'è dietro

Il sistema è un sistema vecchio stampo che verifica che l'input della pagina sia intero, e se non lo è non lo parsa.
Il passo successivo, per avere gli input tramite stringa è usare gli apici singoli per evitare che la stringa venga parsata, ed usare una sostituzione di stringa parsando tutto l'input non utlizzando mysql_escape_string, ma sostituendo l'apice singolo interno alla stringa con &amp;amp;, e se si vuole bloccare lo scripting sostituire anche < con &amp;lt;  &amp;gt;.

3 sosistutuzioni per avere il codice a prova di bomba, così solo chi ha accesso al server lo può manomettere.

User e Password non devono essere salvate in un file txt leggibile al pubblico, ma sono salvate in un file php che se letto non mostra niente a schermo, così come le pagine singole, per costruzione se aperte non fanno output.

# Donazione


http://numerone.altervista.org/donazioni.php
