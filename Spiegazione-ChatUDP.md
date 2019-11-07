# Teoria

Prima di tutto occorre dare un paio di definizioni:

Client: un  client è generalmente un computer(o host) che richiede un servizio o risorse ad un server.

Nella struttura del client per stabilire una chat udp è necessario l'utilizzo del datagram packet e datagram socket.
Il Datagram packet è un pacchetto da inviare e/o da ricevere ed è composto da vari campi: buffer:un'area di memoria dedicata nella RAM per contenere i dati ricevuti e/o da mandare;length:lunghezza del buffer;address:l'indirizzo IP del server;porta:alla quale si devono inoltrare i pacchetti.
IL Datagram socket serve per creare il socket, Il client deve istanziare il socket.
Poi utilizzo la classe "Scanner" per permettere all'utente di modificare il messaggio tramite la tastiera.
Quindi posso inviare il mio messaggio tramite l'istruzione "socket.send()" con all'interno delle parentesi tonde il mio datagram packet.

Inoltre il client dev'essere in grado di ricevere una risposta dal server

Server: un server è una componente di un sistema informatico che si occupa di fornire dei servizi.

Socket: è la combinazione di porte e indirizzi IP, mi permette di stabilire una connessione tra client e server.

Multithreading: mi permette di gestire al meglio una comunicazione tra un client e un server tramite l'utilizzo di threads.

# Spiegazione Codice