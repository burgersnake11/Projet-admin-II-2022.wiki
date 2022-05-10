Analyse faite par Louis


# Besoins techniques

Dans le cahier des charges il est indiqué qu'il y a deux sites à héberger sur serveur : un site statiques en html/CSS et d'un site de vente en ligne codé en PHP/MySQL. Il faut donc un serveur capable de comprendre le protocole HTTP. Les deux sites doivent être accessible publiquement. La base de donnée sera quant à elle accessible seulement en interne pour rendre l'accessibilité plus sécurisée.


# Identification et comparaison des solutions possibles

## Descriptif des solutions possibles

### Apache : 

Apache est le serveur web le plus populaire d'internet. C'est un serveur HTTP créé et maintenu par la fondation Apache depuis 1995. 

### Nginx : 
 
Nginx est un serveur web HTTP créé en 2002 pour l'utilisation des sites internet à forts trafic.

### IIS Microsoft :

IIS est un serveur web développé par Microsoft 

## Comparatif

### Apache:

* Open source
* Utilisable sur Unix et Windows
* Facilement configurable
* Permet l'hébergement de site PHP facilement
* Bonne documentation
* Gratuit
* Utilise beaucoup de ressource 
* Ne permet pas l'asynchronisme

### Nginx :

* Open source
* Utilisable sur Unix et Windows
* Facilement configurable
* Bonne documentation
* Gratuit
* Utilise peut de ressource
* Permet l'asynchronisme 

### IIS Microsoft :

* Utilisable sur Windows
* Permet l'hébergement de site PHP
* Payant
* Mise en place plus difficile que les autres 
* Utilise beaucoup de ressource
* Ne permet pas l'asynchronisme 


## Choix, descriptif précis et justification de la solution

Un des trois services cité plus hauts est moins pertinent que les autres, il s'agit de Microsoft IIS, en effet c'est le seul service payant et ses fonctionnalités ne sont pas plus performantes que celles proposées par Apache et Nginx. Nginx est quant à lui un service très performant qui est tout à fait pertinent dans l'hébergement de gros sites à forts trafic. Cependant son utilisation est plus complexe qu'Apache. Nous avons donc choisi d'utiliser le service Apache car il est performant, gratuit et qu'il permet une utilisation du module PHP très simple. 


## Eléments de configuration

Pour configurer la solution, voici les étapes qu'il faudra suivre : 

* Installation d'Apache sur la machine
* Créer et configurer les fichiers de configuration
* Configurer la DB et le PHP pour permettre la communication avec le service web
 