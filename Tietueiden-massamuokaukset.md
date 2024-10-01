1. Kommentoi cronit työstettävässä ympäristössä.
   * PAIKALLISKANNASSA _set_active_records.pl_ (Hakee paikalliskannasta päivitetyt tietueet, lisää ne aktivointitauluun ja yrittää löytää Tätistä vastaavan.)
   * TÄTISSÄ _fetch_broadcast_biblios.pl_ (Hakee Tätissä päivittyneet tietueet ja lisää ne paikalliskantojen _koha_plugin_fi_kohasuomi_broadcastbiblios_queue_-tauluun käsiteltäviksi.)
2. Luo tietueista rivi (INSERT INTO koha_plugin_fi_kohasuomi_broadcastbiblios_log (biblionumber, updated) VALUES (?, (NOW() + INTERVAL 10 MINUTE)) tai kasvata aikaleimaa viimeisimmälle tietueelle _koha_plugin_fi_kohasuomi_broadcastbiblios_log_-taulussa. Valutus tarkistaa taulun aikaleiman ja lähtee liikkeelle kun biblio_metadata-taulussa oleva timestamp on suurempi kuin lokitaulun.
3. Poista kommentit.