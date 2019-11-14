De data van het NMVW krijg ik binnen via een fetch van de API met een endpoint. De database van deze API is gebouwd met SPARQL. Er is dus een SPARQL query nodig om deze data te fetchen. SPARQL is een eigen taal. Als je hier verder in wilt duiken, ga naar [SPARQL website](https://www.w3.org/TR/rdf-sparql-query/).

Voor mijn project heb ik de volgende data nodig:
- Titel
- Description
- Afbeelding
- Jaartal (tijdvak) van het object
- Categorie en subcategorieën
- Geolocatie

Hier heb ik de volgende query voor geschreven:

```PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>
PREFIX hdlh: <https://hdl.handle.net/20.500.11840/termmaster>
PREFIX wgs84: <http://www.w3.org/2003/01/geo/wgs84_pos#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX gn: <http://www.geonames.org/ontology#>
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

SELECT * WHERE {
   # alle subcategorieen van sieraden
   <https://hdl.handle.net/20.500.11840/termmaster13201> skos:narrower* ?type .
   ?type skos:prefLabel ?typeName .

   # geef alle sieraden in Oceanie, met plaatje en lat/long van de plaats
   ?cho dct:spatial ?place ;
       edm:object ?type ;
       edm:isShownBy ?imageLink .

   ?place skos:exactMatch/wgs84:lat ?lat .
   ?place skos:exactMatch/wgs84:long ?long .
   ?cho dc:title ?title .
   ?cho dc:description ?desc .
   ?cho dct:created ?date .

}
GROUP BY ?type
LIMIT 100```

De categorie wordt aangegeven met een term master. Hier zal ik meerdere voor gebruiken, omdat ik meerdere categorieën nodig heb. Ik heb dus meerdere gelijke queries nodig met een andere term master. Met de query wordt ook alles gezocht wat binnen deze term valt, dus ook alle subcategorieën. Verder haal ik dus ook de data op die ik bovenaan beschreven heb. De tijdvakken (jaartallen) los ik op met Javascript.