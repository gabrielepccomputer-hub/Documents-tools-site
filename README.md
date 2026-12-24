# Documents tools · sito GitHub Pages

Il sito statico si trova in questa cartella. In GitHub apri **Settings → Pages**, seleziona il branch principale e la cartella `/docs` come origine di pubblicazione.

Con il dominio GitHub Pages standard, le pagine saranno disponibili sotto l’indirizzo del repository, con le rotte `/privacy/`, `/terms/` e `/account-deletion/`.

## Prima della pubblicazione

- Sostituisci `[NOME LEGALE DEL TITOLARE]` e `[INDIRIZZO O PAESE DEL TITOLARE]` nelle pagine legali. L’email di contatto è `leoncello05@gmail.com`.
- Verifica che il testo corrisponda alle pratiche effettive e alla dichiarazione Sicurezza dei dati di Google Play.
- Pubblica le pagine e controlla che siano accessibili senza login e tramite HTTPS.
- Inserisci l’URL pubblico di `privacy/` nel campo Informativa sulla privacy di Google Play Console.

## Sottodomini

GitHub Pages può pubblicare direttamente le pagine privacy e termini come percorsi del sito. Per usare host separati come `privacy.example.it` e `termini.example.it`, serve un dominio registrato e sotto il tuo controllo. GitHub Pages richiede un dominio personalizzato e il record DNS corrispondente per ciascun sito. Questa cartella non contiene un file `CNAME` perché non è stato fornito il dominio.

I sottodomini non sono ancora configurati pubblicamente. Dopo aver scelto il dominio, configura le impostazioni Pages e i record DNS presso il registrar. Consulta la [guida GitHub ai domini personalizzati](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).
