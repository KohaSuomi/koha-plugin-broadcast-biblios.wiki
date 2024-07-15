1. Kommentoi cronit.
   * set_active_records.pl (Hakee paikalliskannasta päivitetyt tietueet, lisää ne aktivointitauluun ja yrittää löytää Tätistä vastaavan.)
   * fetch_broadcast_biblios.pl (Hakee Tätissä päivittyneet tietueet ja lisää ne paikalliskantojen queue-tauluun käsiteltäviksi.)
   * process_broadcast_queue.pl (Käsittelee siirtojonoa.)
2. Kasvata aikaleimaa viimeisimmälle tietueelle koha_plugin_fi_kohasuomi_broadcastbiblios_log-taulussa. Valutus tarkistaa taulun aikaleiman ja lähtee liikkeelle kun biblio_metadata-taulussa oleva timestamp on suurempi kuin lokitaulun.
3. Poista kommentit.