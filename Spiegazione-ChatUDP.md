# Teoria

## Socket

Alla base della creazione di una chat UDP tra client e server c'è l'utilizzo dei SOCKET. I socket sono un canale di comunicazione che permette di inviare e ricevere dati tra due o più host. Questo è possibile attraverso una combinazione di IP e PORTA.

## Client
un  client è generalmente un computer(o host) che richiede un servizio o risorse ad un server.
Nella struttura del client per stabilire una chat udp è necessario l'utilizzo del datagram packet e datagram socket.

1) Il Datagram packet è un pacchetto da inviare e/o da ricevere ed è composto da vari campi: buffer:un'area di memoria dedicata nella RAM per contenere i dati ricevuti e/o da mandare;length:lunghezza del buffer;address:l'indirizzo IP del server;porta:alla quale si devono inoltrare i pacchetti.

codice: `DatagramPacket nomePacchetto = new DatagramPacket(buffer, buffer.length, address, UDP_port);`

2) Il Datagram socket serve per creare il socket, Il client deve istanziare il socket.

codice: `Socket nomeSocket = new Socket();`


3) Poi utilizzo la classe "Scanner" per permettere all'utente di modificare il messaggio tramite la tastiera.

codice: `Scanner nomeScanner = new Scanner(System.in);`

4) Quindi posso inviare il mio messaggio tramite l'istruzione "`socket.send()`" con all'interno delle parentesi tonde il mio datagram packet.



5) Inoltre il client dev'essere in grado di ricevere una risposta dal server tramite il comando "`nomeSocket.recive;`"



## Server
 un server è una componente di un sistema informatico che si occupa di fornire dei servizi, e ha come caratteristica quella di restare sempre in ascolto
Come nel client, anche il server ha bisogno di un suo Datagram Packet ma in questo caso si occuperà di rispedire lo stesso messaggio. Necessito ugualmente del DatagramPacket con il buffer 

## Multithreading 

mi permette di gestire al meglio una comunicazione tra un client e un server tramite l'utilizzo di threads. nel codice per usufruire dei threads è necessare "Estendere" la classe,nel quale mi occorrono, alla classe Thread

`public class nomeClasse extends Thread`

grazie a questo codice posso usufruire degli elementi della classe thread e quindi;

Creare un thread: `Thread thread1 = new Thread();

Eseguire un thread:`thread1.start();`

Interrompere un thread: `thread1.stop();`
