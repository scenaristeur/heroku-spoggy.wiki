Welcome to the heroku-spoggy wiki!

# Comment accéder à SPOGGY ? How can I access SPOGGY ?
- SPOGGY peut être installé sur n'importe quelle machine / SPOGGY can be installed on any current machine (Windows / Linux / Arduino Yun...) (voir, plus bas, la section / see, underneath, the section "Comment installer SPOGGY ? / How to install SPOGGY?"
- [https://spoggy0.firebaseapp.com/](https://spoggy0.firebaseapp.com/) ( import , export )
- [https://spoggy.herokuapp.com/](https://spoggy.herokuapp.com/) (collaboratif, import, export )


# Qu'est-ce que SPOGGY ? / What is SPOGGY ?
## Spoggy peut être utile pour un tas de choses / Spoggy can be used for a lot of things
### SPOGGY s'appuie sur les principes de la technologie du [https://fr.wikipedia.org/wiki/Resource_Description_Framework](RDF) pour faciliter l'échange d'informations entre personnes venant de domaines différents (inter-connexion de bases de connaissance) ou de langue différentes,  mais aussi entre hommes et machines (ordinateur, robot, objet connecté), et entre différentes machines, permettent également à celles-ci d'inférer sur les informations manquantes.
- Par son aspect [https://fr.wikipedia.org/wiki/Carte_heuristique]('carte heuristique') SPOGGY permet de faciliter l'expression et le partage d'idées. voir plus bas la section 'tutoriels'
- Par son aspect 'synchrone' SPOGGY permet à plusieurs utilisateurs de travailler en même temps sur ces cartes

 mindmap


# Comment utiliser Spoggy


# Comment installer SPOGGY ? How to Install SPOGGY ?
## installer SPOGGY sur HEROKU : [![Deploy](http://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)
## installer SPOGGY en local / Install SPOGGY locally :
 la seule chose dont vous avez besoin est nodejs > 8 [https://nodejs.org/fr/](https://nodejs.org/fr/) / The only thing you need is nodejs > 8 [https://nodejs.org/en/](https://nodejs.org/en/)

```
git clone https://github.com/scenaristeur/heroku-spoggy.git
cd heroku-spoggy
npm install && cd public && bower install
cd ..
node .

```
votre spoggy devrait alors être accessible à l'adresse http://127.0.0.1:3000
/ your spoggy can be accessed at http://127.0.0.1:3000

# Les différents modes de fonctionnement de SPOGGY ( en fonction du flux d'informations, de leur stockage, de leur persistance )
- solo : pas de partage, pas de stockage, import & export 
- navigateur : pas de partage, stockage dans le navigateur via [https://github.com/levelgraph/levelgraph](levelgraph)
- collaboratif : les informations sont synchronisées en quasi temps réel entre tous les utilisateurs par le serveur SPOGGY 
 au moyen de [https://socket.io/](socket.io). Elle sont également stockées sur le serveur grâce à [https://github.com/levelgraph/levelgraph](levelgraph)
- fuseki : les informations sont enregistrées dans une base de connaissance partagée (endpoint [fuseki](https://jena.apache.org/documentation/fuseki2/index.html) au format RDF)


# Tutoriels
- créer un graphe,
- créer un triplet, (boutons 'Edit' ..., inputText) 
- créer / modifier / supprimer un noeud,
- créer / modifier / supprimer un lien,
- exporter un graphe json, exporter un graphe au format turtle (.ttl)
- importer un graphe json, importer un graphe (rdf, owl, ttl...)