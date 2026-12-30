# Tools per la Didattica

Strumenti didattici interattivi per lezioni di informatica. `index.html` raccoglie tutti i tool.

Sviluppati da [Enrico Mensa](https://mensae.github.io/), Dipartimento di Informatica, Università di Torino, con l'ausilio di agenti di coding. Hanno scopo didattico e per questo contengono semplificazioni rispetto al funzionamento reale dei sistemi.

## Introduzione all'Informatica

Pagine HTML autonome, in [`intro-informatica/`](intro-informatica/): ognuna è un solo file e funziona anche aprendola direttamente nel browser.

- **[Rappresentazione delle informazioni](intro-informatica/rappresentazione.html)**: come diventano bit le informazioni che usiamo ogni giorno. Mostra come un testo viene salvato su disco byte per byte, con la tabella ASCII, e converte i numeri tra binario, decimale ed esadecimale. Calcola quanto pesano un'immagine, un file audio e un video, con esempi pronti e con valori scelti da chi la usa.
- **[Architettura degli elaboratori](intro-informatica/architettura.html)**: CPU e RAM eseguono un piccolo programma, un'istruzione alla volta, mentre registri, program counter e memoria si aggiornano a ogni passo. Una seconda parte introduce i salti condizionali, con un esercizio.
- **[Processi e memoria virtuale](intro-informatica/processi.html)**: tre programmi aperti si dividono una sola CPU. Si vede il sistema operativo che salva e ripristina il contesto di ogni processo, gestisce i page fault, sposta pagine tra RAM e area di swap e mette in coda le richieste al disco.
- **[Reti](intro-informatica/reti.html)**: visualizzazioni di protocolli e interazioni di rete: HTTP persistente e non persistente, cookie, web cache, sottoreti e maschere, NAT.
- **[Sicurezza](intro-informatica/sicurezza.html)**: cifrario di Cesare con l'alfabeto da ruotare, cifratura simmetrica, asimmetrica e la loro combinazione, firma digitale con e senza hash, certificati digitali, passo per passo tra Alice e Bob, e l'handshake TLS di HTTPS.

## Altri Tools

- **[Visualizzatore di embedding](embeddings/)**: mostra parole e concetti come vettori in uno spazio 3D, da ruotare ed esplorare, per far vedere che termini con significato simile finiscono vicini. Ha alcuni dataset di esempio (frutti, veicoli e pianeti; una parola ambigua come "pesca"; i vicini di "computer"). I vettori si raggruppano per colore e si possono mostrare come frecce o come punti; i dataset si importano ed esportano in JSON. Chiunque può consultarlo in modalità ospite, mentre per creare, modificare o cancellare i dataset serve una password. È in PHP: per installarlo, copia `embeddings/auth.local.example.php` in `auth.local.php` e riempilo seguendo le istruzioni nel file.
- **[Visualizzatore di CBOW](cbow/)**: la rete neurale di word2vec nella variante Continuous Bag of Words, su un vocabolario di cinque parole. Si sceglie la parola da predire e si vedono i vettori one-hot del contesto, la loro media nello strato nascosto e le probabilità in uscita, con le matrici dei pesi e tutti i calcoli. I pesi sono inventati, non addestrati. È un solo file HTML; le formule usano MathJax, caricato da internet.
