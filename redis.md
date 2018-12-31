Pour lancer redis:
aller à la racine de redis est lancer cette commande:

redis-server redis.conf


Une fois redis est lancer on peux manipuler dans un autre terminal:

redis-cli

et on aura: 127.0.0.1:6379> info

Les commandes de base de redis:

set: attribuer une valeur à une clé:

set key value
set webuser1 momo

get: récupérer la valeur d'une clé:

get webuser1 (on aura momo)

del: pour supprimer une clé: 

del webuser1

INCR: pour incrementer la valeur d'une clé.

      incr test

CECR: pour décrimnter la valeur d'une clé.

      decr test

ttl : durée de vie d'une clé (par défaut indéterminé): la réponse est -1

     ttl test

expire: attribuer la durée de vie à une clé en secondes

   expire test 120  (120 secondes)

une fois la clé est supprimer, les info ou les valeurs ne sont pas conservés.

si on change de valeur à une clé, on écrase l'ancienne valeur et sera remplacé par la nouvelle.

RPUSH: permet d'ajouter une valeur à une clé (un tableau généralement) a droite
        RPUSH fruits pomme
        RPUSH fruits poire
LPUSH: permet d'ajouter une valeur à une clé (un tableau généralement) a gauche
     LPUSH fruits orange
     LPUSH fruits banane

lrange fruits 0 -1   

les indexes: 0 -1 (lister tout le tableau)
les premier index: 0 0
les deux premiers index: 0 1

llen : la taille d'une liste.

    llen fruits 
     la réponse est: (integer) 5


lpop: pour retirer un élément à gauche (le premier élément)
rpop: pour supprimer un élément à droite (le dernier élément)

sets:
Les sets permettent de sauvegarder des informations de manière non ordonnées avec une notion d'unicité. Contrairement aux liste un set ne peut contenir plusieurs fois le même élément

c'est la meme chose avec LPUSH mais on ne peux pas ajouter la meme valeurs à un tableau (pas de doublon)

sadd users momo
sadd users ali

smembers users (pour lister les users {un tableau})

sismember users momo (test si momo est un membre du users: reponse 0 ou 1)

sunion : permet de fusionner deux tableau.

pour plus d'information il faut aller voir le sire de redis

Il est aussi possible de créer des sets ordonnés en introduisant une notion de score.

zadd liste 1 momo
zadd liste 2 toto
zadd liste 12 coco
zadd liste 6 popo

les chiffre sont des scores.

pour lister: zrange liste 0 -1
pour lister on inverse: zrevrange liste 0 -1
pour donner la position: zrank liste coco
pour supprimer un element: zrem liste momo

Les hashs
Les hashs permettent de sauvegarder des informations plus complexes qui ont des sous propriétés :

pour créer un hash

hset voiture name clio
hset voiture marque renault
hset voiture annee 2012
hset voiture carburant essence

Pour voire l'objet:

hgetall voiture

hmset: on peux ajouter plusieur cle:valeur sur la meme ligne

hmset voiture km 120000  couleur bleu

pour accéder à une valeur d'une clé

hget voiture km  (recuperer la valeur de la cle km et on aura 120000)

pour incrementer la valeur d'un integer: 

hincrby voiture km 12  (j'ai ajouter la valeur du km de 12)

hkeys: pour récupérer les clé d'un objet.

hvals: pour récupérer les valeurs voiture<; hvals voiture


Pub/Sub
Redis permet de mettre en place un système de Publish-subscribe où un "publisher" va être capable d'envoyer un message qui pourra ensuite être écouté par différent "subscribers".

subscribe user momo toto (permet de creer un canal qui s'appelle momo, user et toto

ouvrir un autre terminal: 

publish momo 'je suis là'  (envoyer un message à momo)

Pour selectionner la base de donnée: 

par defaut est 0

si tu veux selectionner une il faut excuter cette commande:

select 1

et si on met key * on aura rien 

et si on sélectionne la : select 0 et on tape keys*

on aura toute les clé qu'on a creer depuis le debut:

127.0.0.1:6379[1]> select 0
OK
127.0.0.1:6379> keys *
 1) "weuser2"
 2) "voiture"
 3) "users"
 4) "days:123"
 5) "test"
 6) "demo"
 7) "liste"
 8) "users1"
 9) "webuser1"
10) "fruits"

redis n'est pas fait pour stocker les données sensible
exemple des données à stocker: le cache.

Pour avoir un interface afin de voire toute les clés, il y a un outil graphique.

Pour plus d'information: https://redisdesktop.com/download

 

pour vider tout les caches:

# Nettoyer cache des queries
php app/console doctrine:cache:clear-query
# Nettoyer cache des metadatas
php app/console doctrine:cache:clear-metadata
# Nettoyer cache des résultats
php app/console doctrine:cache:clear-result
# Vider la base redis
php app/console redis:flushdb

il y a deux manière de mettre les cache sur symfony:
1 solution:
https://symfony.com/blog/new-in-symfony-3-1-cache-component


    public function getProduitAction(Request $request){
        
//        $repository = $this->getDoctrine()->getManager()->getRepository(Produit::class);
//        $produits = $repository->findMostproduit();
        
        $cachedProduits = $this->get('cache.app')->getItem('toto');
        
        //var_dump($cachedProduits); exit;
        
        if(!$cachedProduits->isHit()){
            //echo 'toto'; exit; 
            $repository = $this->getDoctrine()->getManager()->getRepository(Produit::class);
            $produits = $repository->findproduit();
            $cachedProduits->set($produits);
            $this->get('cache.app')->save($cachedProduits);
        }else{
            //echo 'coco'; ex
            $produits = $cachedProduits->get();
        }
       
        return $this->view($produits);

    }

avec toto est le nom du cache

2 solution:
https://www.maxpou.fr/cache-doctrine-avec-redis

namespace AppBundle\Repository;

use Predis\Client;
use Doctrine\Common\Cache\PredisCache;

   public function findMostproduit(){
        
        $predis = new PredisCache(new Client());
        $cache_lifetime = 60;
        $em = $this->getEntityManager()->createQuery('SELECT p FROM AppBundle:Produit p');
        $em->setMaxResults(12)
            ->setResultCacheDriver($predis)
            ->setResultCacheLifetime($cache_lifetime)
            ->useResultCache(true, 12, 'my_wonderful_key');
        
        return $em->getResult();        
    }

avec my_wonderful_key est le nom du cache 
et 12s c'est la durrée de cache
