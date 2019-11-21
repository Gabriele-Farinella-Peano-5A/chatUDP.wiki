# Funzionamento protocollo UDP tra Client e Server
L' UDP è un protocollo che utilizza i datagram, ossia pezzi di pacchetti segmentati, che contengono un indirizzo IP, un messaggio e una porta: la combinazione tra IP e porta è denominata Socket, essa permette l' identificazione di un Host, dispositivo destinatario e di una porta logica che offre un tipo di servizio specifico in base al numero, le porte vanno da 0 a 65535.
Per creare una chat UDP ho bisogno di due progetti separati: uno per il server e uno per il client, ognuno composto da 2 o più classi e ho bisogno di implementare una GUI per visualizzare il client.
Il protocollo UDP è un protocollo **non affidabile** perchè:
* non garantisce l'avvenuta consegna dei pacchetti inviati.
* non garantisce la consegna dei dati in ordine in cui sono stati inviati.