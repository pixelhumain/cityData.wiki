# dbPedia

In dbPedia we have alignment to wikidata, geonames, and freebase, for instance for Reyrieux [http://dbpedia.org/page/Reyrieux](http://dbpedia.org/page/Reyrieux) :

* http://wikidata.org/entity/Q840915
* http://sws.geonames.org/2983779/
* fbase:Reyrieux

This village of 643 inhabitants is featured in dbpedia !

http://dbpedia.org/resource/Ranc%C3%A9

Even this one with 110 :

http://dbpedia.org/resource/Estal

**it is likely that all french villages (communes) are in dbpedia.**

# Wikidata

Alas, no RDF content negociation with EulerGUI:

    eulergui https://www.wikidata.org/wiki/Q42 &
http://www.wikidata.org/wiki/Wikidata:Database_download

http://tools.wmflabs.org/wikidata-exports/rdf/exports/20150126/

# INSEE

INSEE is the authorotative official french data source :

http://data.insee.fr/

http://rdf.insee.fr/def/geo/insee-geo-onto.ttl

# data.ign.fr

IGN is another official french data source :

data.ign.fr works with wget content negociation :

    wget --header='Accept:text/turtle' http://data.ign.fr/id/geofla/commune/01322