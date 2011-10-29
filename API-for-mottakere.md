# API for mottakere (privatpersoner)

APIet for private mottakere er http-basert og bruker JSON til all kommunikasjon.

## Autentisering

Autentisering gjøres med et enkelt POST-request, som inneholder fødselsnummer og passord for den aktuelle brukeren:

    POST https://www.digipost.no/post/passordautentisering
    
    PARAMS: foedselsnummer=1234567890&passord=FOOBAR

Denne gir tilbake en cookie som du må ta vare på i alle requestene.

Etter autentisering kan følgende GET request gjøres for å få brukerinformasjon og linker til tilgjengelige ressurser:

    GET https://www.digipost.no/post/privat/konto

Et godt tips er å bruke et verktøy som Firebug på digipost.no for å se requestene som går frem og tilbake. 