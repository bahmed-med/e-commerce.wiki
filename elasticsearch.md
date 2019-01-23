Pour importer un shemas:

curl -XPUT localhost:9200/_bulk -H"Content-Type: application/json" --data-binary @movies_elastic.json


Ce titre est présent dans la clé "fields.title" du document. La requête devient alors :

http://localhost:9200/movies2/_search?q=fields.title:Star Wars

Je cherche les filmes dant l'acteur est Harrison Ford:

avec fields.actors: (chercher dans le champs actors:

GET /movies2/_search?q=fields.actors:Harrison Ford

Nous pourrions également chercher plus de résultats en rajoutant le paramètre "size" :

http://localhost:9200/movies2/_search?q=fields.actors:Harrison Ford&size=20

Essayons maintenant les films films dont le titre contenant "Star Wars" ET dont le réalisateur est George Lucas. Il faut alors ajouter la condition "AND" entre les deux critères sur les clés ciblées. Ce qui nous donne :

http://localhost:9200/movies2/_search?q=fields.title:Star Wars AND fields.directors:George Lucas


dans KIBANA: 

GET /movies2/movie/_search
{
  "query":{
    "match": {
    "fields.actors": {
      "query": "Harrison"
      
    }
  }
}
}