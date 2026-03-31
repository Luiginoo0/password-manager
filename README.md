Il progetto realizza un Password Manager con interfaccia grafica in Java Swing,
focalizzato sulla sicurezza delle credenziali tramite hashing e salting.
L'applicazione non memorizza mai la password in chiaro, ma utilizza l'algoritmo SHA-256 per generare un'impronta digitale univoca di ogni credenziale.

Il sistema di registrazione genera per ogni utente un sale (salt) casuale di 16 byte tramite la classe SecureRandom.
Questo valore viene combinato con la password prima dell'hashing per neutralizzare attacchi basati su tabelle precomputate.
I dati vengono salvati in un file locale denominato users.txt 
nel formato username:salt:hash, dove il salt è codificato in Base64 e l'hash in formato esadecimale.

In fase di login, il programma recupera il salt associato all'username inserito, 
ricalcola l'hash con la password fornita dall'utente e confronta il risultato con quello archiviato.
Se i due valori corrispondono, l'accesso viene garantito e si apre una dashboard personalizzata.

L'interfaccia utente adotta uno stile moderno con tema scuro e fornisce feedback visivi immediati per errori di compilazione,
utenti duplicati o credenziali errate. La struttura del codice separa nettamente la logica crittografica dalla gestione dei componenti grafici,
garantendo leggibilità e manutenibilità del software.
