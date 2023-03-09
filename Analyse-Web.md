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
2. D'un serveur SOA interne qui permettra de résoudre toutes les requêtes DNS local et uniquement local pour des raisons de sécurité.
3. Mise en place d'un système de gestion de compte pour permettre aux employés de Woodytoys de se connecter et de gérer leur compte.
4. D'un système de fichier qui permettra au employer de stocker et partager des fichier de manière sécuriser au sein de l'entreprise.
5. Un serveur web qui permettra d'avoir accès a une interface graphique lier au système de fichier.
6. L'accès se fera via l'addresse **internal.woodytoys.be**  cfr Analyse DNS #Todo

### 3.  Identification des choix architecturaux à poser :
#### Liste et description des différents choix 
Apache et Nginx sont deux des serveurs web les plus couramment utilisés pour héberger des sites web. Voici une brève explication de chacun d'eux ainsi que une option plus récente, candy:

1.  Apache : Apache est un serveur web open source et gratuit, développé par la Fondation Apache. Il est disponible sur de nombreuses plates-formes, y compris Linux, Windows, macOS, etc. Apache est utilisé par un grand nombre de sites web à travers le monde, y compris certains des sites les plus populaires tels que Airbnb, LinkedIn et Mozilla. Il prend en charge un large éventail de fonctionnalités, notamment la prise en charge de modules tiers, le filtrage de contenu, la réécriture d'URL, la compression de données, etc.
    
2.  Nginx : Nginx est également un serveur web open source et gratuit, développé par Nginx Inc. Il est principalement utilisé pour servir des pages web statiques et dynamiques, ainsi que pour agir en tant que proxy inverse pour les applications web. Nginx est apprécié pour sa vitesse et sa performance, et est souvent utilisé pour les sites à forte charge tels que Netflix, Airbnb, Dropbox, etc.
    
3.  Caddy : Caddy est une alternative relativement nouvelle et open source à Apache et Nginx. Caddy est développé en Go et est conçu pour être simple à configurer et à utiliser, tout en offrant une sécurité de pointe grâce à l'intégration de la technologie de chiffrement HTTPS Let's Encrypt. Caddy peut être utilisé pour héberger des sites web statiques et dynamiques, ainsi que pour agir en tant que proxy inverse pour les applications web.

Sources : ChatGPT #TODO
-   Pour le web : Positionnement et communication serveurs web / DB, utilisation éventuelle de proxy, ...