# sito-paroliverso

Minisito promozionale del libro **Paroliverso** di Alberto Riccardi
(Davide Falletta Editore, prima edizione ottobre 2026, ISBN 979-12-5787-099-7).

Online su **https://www.paroliverso.it**

## Com'è fatto

Sito statico, nessun framework, nessuna build: HTML con CSS e JavaScript
scritti dentro le pagine. Si pubblica copiando i file così come sono.

```
index.html          home: il libro, i 13 personaggi, l'autore
privacy.html        informativa privacy (Brevo come responsabile del trattamento)
robots.txt          crawler dei motori e delle AI ammessi
sitemap.xml         home + pagina del test
llms.txt            descrizione del sito per i modelli di linguaggio
assets/img/         copertina, 13 personaggi, immagine social
assets/img/pose/    pose dei personaggi usate nelle pagine e nel test
test/index.html     il test "Ti serve leggere questo libro?" (12 domande)
test/grazie.html    pagina di arrivo dopo la conferma dell'email
test/email-doi.html         modello dell'email di conferma (double opt-in)
test/email-profilo.html     modello dell'email con il profilo del test
```

## Hosting e pubblicazione

Il dominio paroliverso.it è registrato su Register.it.

Fino a dicembre 2026 il sito stava sullo spazio web statico di Register e si
pubblicava via FTP, con il certificato HTTPS da rinnovare a mano ogni tre mesi.
Da dicembre 2026 è servito da **GitHub Pages** a partire da questo repository:
pubblicare significa fare push sul branch `main`, e il certificato HTTPS è
gestito da GitHub.

Le credenziali di accesso non stanno qui: vivono nel portachiavi del Mac e nel
pannello Register.

## Il test e l'email del profilo

Il test calcola punteggio e fascia nel browser. Chi vuole il profilo completo
lascia nome ed email e il modulo invia i dati a un form **Brevo** (`sibforms.com`)
con i campi `NOME`, `EMAIL`, `PUNTEGGIO`, `FASCIA`, `AREA_1`–`AREA_4`.
Brevo manda l'email di conferma e, dopo il clic, quella con il profilo.

Questa è la scelta adottata dopo aver abbandonato il backend PHP, che su questo
spazio web non può funzionare.
