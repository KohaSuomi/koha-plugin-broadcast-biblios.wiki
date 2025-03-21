Etsi tietue lokeilta biblionumberin avulla, grep tai zgrep. Lokeilla pitäisi olla selkeä syy sille, miksi jokin on epäonnistunut.

## Aktivointi
Aktivointia ja paikalliskantojen päivityksiä hoitaa croni, set_activer_records.pl.

## Tätissä tietueiden valutus

Tätissä päivittyneet tietueet nappaa käsittelyyn croni, fetch_broadcast_biblios.pl.

## Jonokäsittely
Kun tietue siirretään jonoon käsiteltäväksi, niin sitä käsittelee process_broadcast_queue.pl.

 