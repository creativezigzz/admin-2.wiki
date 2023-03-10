Auteur: Lucas Silva | Groupe M1-3

### 1.  Identification dans le cahier des charges des fonctionnalités et demandes liée au service
- Mise en place de 3 sites pour Woodytoys dont :
	- 2 accessible par l'extérieur :
		- Un site vitrine statique (*HTML/CSS*)pour les clients de l'entreprise désireux de voir les différents produits : 
			- www.woodytoys.be
		- Un site dynamique (*PHP/MySQL*)pour B2B pour les différents revendeurs de produits de l'entreprise
	- Un site de gestion interne ERP dynamique (*PHP/MySQL*) ou autrement dit, intranet permettant de gérer les stocks, la communication avec les différents services de l'entreprise et une visualisation de la BDD associée de l'entreprise. 
- L'intranet et le site dynamique destinés aux revendeurs partagent une seule et même base de donnée.

### 2.  Identification des besoins techniques découlant de l'étape précédente
#### Site web statique externe - www.woodytoys.be
1. Conception d'une page Web statique en HTML/CSS qui présente les produits de Woodytoys de manière attrayante et conviviale pour les utilisateurs
2. Optimisation de la vitesse de chargement des pages pour une expérience utilisateur agréable
3. Mettre en place un certificat de sécurité pour que les clients y accèdent sans soucis
4. Mettre le site en ligne, dans une zone DMZ, et qu'il soit accessible par tous.
#### Site dynamique privé B2B externe - b2b.woodytoys.be
1. Conception et développement d'un site Web dynamique en PHP/MySQL pour les revendeurs de produits de Woodytoys qui doivent se connecter pour accéder à leur compte.
2. Mise en place d'un système de gestion de compte pour permettre aux utilisateurs de se connecter et de gérer leur compte.
3. Intégration d'une fonctionnalité de paiement sécurisée pour permettre aux revendeurs de payer leurs factures en ligne.
4. Mise en place d'une interface d'administration pour que les employés de Woodytoys puissent gérer les commandes et les comptes des revendeurs.
#### Site dynamique interne - intranet -**internal.woodytoys.be**.
1. Conception et développement d'un site Web dynamique en PHP/MySQL pour l'intranet de Woodytoys.
2. Mise en place d'un système de gestion de compte pour permettre aux employés de Woodytoys de se connecter et de gérer leur compte.
3. D'un serveur SOA interne qui permettra de résoudre toutes les requêtes DNS local et uniquement local pour des raisons de sécurité.
4. D'un système de fichier qui permettra au employer de stocker et partager des fichier de manière sécuriser au sein de l'entreprise.
5. Un serveur web qui permettra d'avoir accès a une interface graphique lier au système de fichier. [3]
6. L'accès se fera via l'addresse **internal.woodytoys.be**  cfr Analyse DNS
### 3.  Identification des choix architecturaux à poser :
#### A quoi penser ? :
-   **Positionnement des serveurs web et de la base de données :** Les serveurs web et la base de données peuvent être installés sur le même serveur ou sur des serveurs différents. Le choix dépendra des besoins spécifiques du projet, notamment de la charge de trafic prévue et des exigences en matière de sécurité.
    
-   **Communication entre les serveurs web et la base de données :** La communication entre les serveurs web et la base de données peut se faire soit en utilisant une connexion locale (sur le même serveur), soit en utilisant une connexion à distance (sur des serveurs différents). Les connexions à distance nécessitent une configuration de réseau spécifique pour assurer la sécurité et la performance.
    
-   **Utilisation de proxy :** Un proxy est un serveur intermédiaire qui peut être utilisé pour améliorer la sécurité, la performance et la disponibilité d'un site web. Par exemple, un proxy peut être utilisé pour répartir la charge de trafic entre plusieurs serveurs web, pour filtrer le trafic malveillant ou pour fournir un accès sécurisé aux ressources internes du réseau.
    
-   **Utilisation de la mise en cache :** La mise en cache est une technique courante utilisée pour améliorer la performance des sites web. Les serveurs web peuvent mettre en cache des pages web fréquemment consultées pour réduire le temps de réponse du serveur.
#### Justification du choix posé :
##### Positionnement des serveurs web et de BDD:
Le positionnement des serveurs web et de la base de données est un choix important dans l'architecture d'un service web. Il existe deux options principales :

1.  Installation sur le même serveur : Cette option est courante pour les petits projets avec une faible charge de trafic. Dans ce cas, les serveurs web et la base de données sont installés sur la même machine physique ou virtuelle. Cette configuration est souvent moins coûteuse, car elle ne nécessite qu'un seul serveur. Cependant, elle peut limiter les performances en cas de pics de trafic ou de demandes intensives de la base de données, car les ressources de la machine sont partagées entre les serveurs web et la base de données.
    
2.  Installation sur des serveurs différents : Cette option est courante pour les projets avec une charge de trafic élevée ou des exigences de sécurité strictes. Dans ce cas, les serveurs web et la base de données sont installés sur des machines distinctes et communiquent via un réseau local ou une connexion à distance. Cette configuration permet de mieux répartir la charge de trafic entre les différents serveurs et de garantir une meilleure sécurité en isolant la base de données du réseau public. Cependant, cette configuration peut être plus coûteuse, car elle nécessite plusieurs serveurs et une configuration de réseau spécifique pour assurer la communication entre les différents serveurs.
3. Differentiation de web interne et web externe : Dans cette dernière option, étant donné que le client souhaite avoir un site web accessible en interne et un autre pour le grand public, on peut donc le séparés en deux -> Le serveur web externe et le serveur web interne ainsi que la DB. Pour cela nous pouvons donc mettre le site statique en externe dans la DMZ étant donné qu'il ne contient aucune donnée importante et ne fais pas d'appel à la base de donnée (statique). La base de donnée et le serveur web interne quant à eux peuvent être placés derriere un firewall dans la trusted zone et n'ouvrir les ports que aux clients B2B ou aux employés de l'entreprise.

**Solution ->** Nous choississons donc la dernière possibilité. En effet cela permettrea de réduire la charge et renforcer la sécurité quant à l'accès à la base de donnée. 
Etant donné que l'utilisation de container nous permet d'éliminer le problème de matériel sur différentes machines cela nous semble la plus optimal dans ce cas précis.
##### Communication entre les serveurs web et la base de données + proxy inversé :
Le choix de l'utilisation d'un proxy inversé est un autre élément important dans l'architecture d'un service web.[2]

Un proxy inversé est un serveur web qui agit en tant qu'intermédiaire entre les utilisateurs et les serveurs web de l'application. Il peut être utilisé pour plusieurs raisons :

1.  **Gestion de la charge** : Le proxy inversé peut distribuer la charge de trafic entre plusieurs serveurs web pour éviter la surcharge de l'un d'entre eux. Il peut également surveiller l'état des serveurs web et rediriger les demandes vers les serveurs en fonction de leur état.
    
2.  **Sécurité** : Le proxy inversé peut être utilisé pour protéger les serveurs web de l'application contre les attaques en filtrant le trafic et en bloquant les demandes malveillantes.
    
3.  **Routage** : Le proxy inversé peut être utilisé pour rediriger le trafic en fonction de l'URL de la demande ou du nom de domaine.

Le proxy est configuré pour être accessible depuis Internet de sorte que les clients puissent accéder aux différents sites de l'entreprise.

Quant à la communication entre les seveurs web et la base de donnée, elle doit se faire seulement entre les éléments nécessaire aux différents employés/clients. Dans ce cas ci seul le site interne ainsi que l'intranet y accède. 

**Solution choisie** : Nous utiliserons un serveur proxy, intégré directement au serveur web. En effet la plupart des solutions logiciels existantes possède la possibilité d'intégré un proxy. Ce proxy sera placé dans la DMZ pour ensuite redirigé les requêtes vers les différents serveurs (externe ou interne).

##### Mise en cache :
La mise en cache est une technique qui consiste à stocker temporairement des données dans un endroit plus rapide d'accès, afin d'améliorer les performances d'un service web. Elle permet de réduire le temps de réponse et la charge sur le serveur, en évitant de refaire des calculs ou des requêtes à chaque demande.

Il existe plusieurs manières de mettre en place la mise en cache dans un service web :

1.  **Cache côté serveur** : cette méthode consiste à stocker les données mises en cache sur le serveur web lui-même. Cela peut être réalisé en utilisant des outils de cache tels que Memcached ou Redis. Les données sont stockées en mémoire vive, ce qui permet d'y accéder rapidement. Cependant, cette méthode peut entraîner des problèmes de synchronisation des données entre les différents serveurs du cluster.
    
2.  **Cache côté client** : cette méthode consiste à stocker les données mises en cache sur le navigateur ou l'application cliente. Cela peut être réalisé en utilisant des technologies de cache telles que le cache du navigateur ou les Web Storage APIs. Les données sont stockées sur le client, ce qui permet d'y accéder rapidement, mais cela peut également entraîner des problèmes de sécurité si des données sensibles sont stockées côté client.
    
3.  **Cache côté proxy :** cette méthode consiste à stocker les données mises en cache sur un serveur proxy. Cela peut être réalisé en utilisant des serveurs de cache tels que Squid ou Varnish. Les données sont stockées sur le serveur proxy, ce qui permet d'y accéder rapidement et de les servir à plusieurs clients. Cependant, cette méthode peut entraîner des problèmes de cohérence des données si les données mises en cache ne sont pas synchronisées correctement.
    
4.  **Cache distribué** : cette méthode consiste à stocker les données mises en cache sur plusieurs serveurs, afin de répartir la charge et de rendre le cache plus fiable. Cela peut être réalisé en utilisant des outils de cache distribués tels que Hazelcast ou Apache Ignite. Les données sont stockées sur plusieurs serveurs, ce qui permet d'y accéder rapidement et de les rendre disponibles même en cas de panne d'un serveur. Cependant, cette méthode peut être plus complexe à mettre en place et à gérer.

Après analyse nous nous pencherons plus pour un chache côté proxy. Mais étant donné que plus haut, le proxy est attaché au serveur web nous pouvons également dire que c'est un cache côté serveur.

### 4.  Choix des solutions logicielles [1][2][5][7][8]

####  Détermination des critères de choix en regard de la demande du client
Pour répondre aux différents besoin sd'architectures nous pouvons établir plusieurs critères:
1. **Complexité de configuration**
2. **Performance**
3. **Flexibilité**
4. **Sécurité**
5. **Documentation**
6. **Communauté**
7. **Comptabilité**

#### Identification des solutions possibles
Apache et Nginx sont deux des serveurs web les plus couramment utilisés pour héberger des sites web. Voici une brève explication de chacun d'eux ainsi que une option plus récente, caddy:

1.  Apache : Apache est un serveur web open source et gratuit, développé par la Fondation Apache. Il est disponible sur de nombreuses plates-formes, y compris Linux, Windows, macOS, etc. Apache est utilisé par un grand nombre de sites web à travers le monde, y compris certains des sites les plus populaires tels que Airbnb, LinkedIn et Mozilla. Il prend en charge un large éventail de fonctionnalités, notamment la prise en charge de modules tiers, le filtrage de contenu, la réécriture d'URL, la compression de données, etc.
    
2.  Nginx : Nginx est également un serveur web open source et gratuit, développé par Nginx Inc. Il est principalement utilisé pour servir des pages web statiques et dynamiques, ainsi que pour agir en tant que proxy inverse pour les applications web. Nginx est apprécié pour sa vitesse et sa performance, et est souvent utilisé pour les sites à forte charge tels que Netflix, Airbnb, Dropbox, etc.
    
3.  Caddy : Caddy est une alternative relativement nouvelle et open source à Apache et Nginx. Caddy est développé en Go et est conçu pour être simple à configurer et à utiliser, tout en offrant une sécurité de pointe grâce à l'intégration de la technologie de chiffrement HTTPS Let's Encrypt. Caddy peut être utilisé pour héberger des sites web statiques et dynamiques, ainsi que pour agir en tant que proxy inverse pour les applications web.
#### Classification des solutions identifiées en regard des critères, sur base d'**éléments factuels référencés**
| Critère | Apache | Nginx | Caddy |
| --- | --- | --- | --- |
| Complexité | Plus complexe | Moins complexe | Facile à utiliser |
| Performances | Inférieures à Nginx | Supérieures à Apache | Élevées |
| Flexibilité | Grande grâce aux nombreux modules | Moindre que Apache | Moindre que les deux autres |
| Sécurité | Moins sécurisé que Nginx et Caddy | Plus sécurisé que Apache | Plus sécurisé que Apache |
| Documentation | Très complète et largement utilisée | Solide, mais peut-être moins complète | Solide, mais peut-être moins complète |
| Communauté | Grande communauté d'utilisateurs et de développeurs | Communauté active, mais peut-être moins importante que celle d'Apache | Communauté active, mais peut-être moins importante que celle d'Apache |
| Compatibilité | Compatible avec une large gamme de systèmes d'exploitation et de plates-formes | Plus limité | Plus limité |
|GreenIT|Opensource, Freesoftware|Opensource, russe|Opensource, mentalité jeune et tourné vers l'avenir|
#### Présentation du choix et justification de la solution sélectionnée
Après examination des différentes solutions nous proposons de partir sur **Caddy.**

En effet, Caddy est très facile à utiliser et à configurer, avec une syntaxe simple pour la configuration du serveur web. Il est également plus facile à utiliser que les autres serveurs web en termes de configuration HTTPS, car il prend en charge les certificats SSL automatiques via Let's Encrypt.

Caddy a également des performances élevées, bien qu'il ne soit peut-être pas aussi rapide que Nginx. Cependant, pour une petite entreprise, les performances de Caddy devraient être plus que suffisantes.

En termes de sécurité, Caddy est un choix solide, car il est plus sécurisé que Apache, bien que moins sécurisé que Nginx. Cependant, pour une petite entreprise, la sécurité de Caddy est probablement suffisante, surtout si elle est utilisée avec un pare-feu et d'autres mesures de sécurité appropriées.

Enfin, Caddy est facilement compatible avec une variété de systèmes d'exploitation et de plates-formes, ce qui est idéal pour une petite entreprise qui pourrait avoir des besoins différents ou évoluer à l'avenir.

En résumé, si l'entreprise est petite et a besoin d'une solution facile à gérer, performante et sécurisée, Caddy est un excellent choix.

**Attention** : Il est à noter que l'on aurait pu également partir sur les deux autres solutions qui conviennent également à l'entreprise woodytoys 

### 5.  Synthèse de la solution finale et de son architecture : 
#### Description de l'ensemble et identification des éléments importants de la configuration.
Voila les différentes étapes qui seront nécessaire à la mise en route du serveur web et proxy sous Caddy [6]:
1. Pull l'image caddy sur la machine host
2. Installation
3. Configuration de Caddy en utilisant un Caddyfile
4. Configuration HTTPS dans le Caddyfile
5. Pointez vers le serveur DNS
6. Configuration du proxy
7. Configuration du cache
8. Tester avec caddy validate et caddy run

## Bibliographie :
[1] F, L. (2023, 8 mars). _Caddy vs Nginx vs Apache : Differences Between Web Servers_. OperaVPS. https://operavps.com/blog/caddy-vs-nginx-vs-apache/

[2] Morel, R. (2020, 5 février). _Configurer votre reverse proxy avec Nginx et Docker_. Slickteam. https://slickteam.fr/blog/article/configurer-votre-reverse-proxy-avec-nginx-et-docker

[3]_Qu’est-ce que l’ERP ?_ (s. d.). https://www.oracle.com/fr/erp/what-is-erp/

[4]S., Papiernik, M., & Stoneham, T. (2022, 12 octobre). _How To Host a Website with Caddy on Ubuntu 22.04_. DigitalOcean. https://www.digitalocean.com/community/tutorials/how-to-host-a-website-with-caddy-on-ubuntu-22-04

[5]Server, C. W. (s. d.). _Caddy 2 - The Ultimate Server with Automatic HTTPS_. https://caddyserver.com/

[6]Walker, J. (2022, 11 mars). _How to Deploy a Caddy Web Server With Docker_. How-To Geek. https://www.howtogeek.com/devops/how-to-deploy-a-caddy-web-server-with-docker/

[7] _What is NGINX ? -NGINX_. (s. d.). Consulté le 10 mars 2023, à l’adresse https://www.nginx.com/resources/glossary/nginx/
	
[8] ChatGPT - [chatGpt_analyse_mail](https://github.com/creativezigzz/admin-2/wiki/ChatGPT---Analyse-web)