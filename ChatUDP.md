# Funzionamento protocollo UDP tra Client e Server

L' UDP è un protocollo che utilizza i datagram, ossia pezzi di pacchetti segmentati, che contengono un indirizzo IP, un messaggio e una porta: la combinazione tra IP e porta è denominata Socket, essa permette l' identificazione di un Host, dispositivo destinatario e di una porta logica che offre un tipo di servizio specifico in base al numero, le porte vanno da 0 a 65535.

Per creare una chat UDP ho bisogno di due progetti separati: uno per il server e uno per il client, ognuno composto da 2 o più classi e ho bisogno di implementare una GUI per visualizzare il client.

Il protocollo UDP è un protocollo **non affidabile** perchè:

* non garantisce l'avvenuta consegna dei pacchetti inviati.
* non garantisce la consegna dei dati in ordine in cui sono stati inviati.

# Esercitazioni

## Esercitazione N.1

Per eseguire l'esercitazione 1 che chiedeva di fare inserire un username dall'utente e mostrarlo nei messaggi che invia il server ho **inserito** una **MenuBar** nell'interfaccia grafica con la voce "Inserisci username".

Una volta cliccata la voce ci apre una finestra in cui dobbiamo **inserire** il nostro **username**.

Una volta inserito l'username possiamo procedere 

Ho inserito un **System.out.println** che dice all'utente di inserire un **nickname** e tramite uno scanner acquisisco la stringa che l'utente inserisce.

Poi nel **"do"** nel comando in cui leggo il messaggio che l'utente vuole inviare ho aggiunto il nickname così quando il server stamperà la stringa che l'utente ha inserito stamperà anche il nickname