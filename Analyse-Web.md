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


### 3.  Identification des choix architecturaux à poser :
#### A quoi penser ? :
-   **Positionnement des serveurs web et de la base de données :** Les serveurs web et la base de données peuvent être installés sur le même serveur ou sur des serveurs différents. Le choix dépendra des besoins spécifiques du projet, notamment de la charge de trafic prévue et des exigences en matière de sécurité.
    
-   **Communication entre les serveurs web et la base de données :** La communication entre les serveurs web et la base de données peut se faire soit en utilisant une connexion locale (sur le même serveur), soit en utilisant une connexion à distance (sur des serveurs différents). Les connexions à distance nécessitent une configuration de réseau spécifique pour assurer la sécurité et la performance.
    
-   **Utilisation de proxy :** Un proxy est un serveur intermédiaire qui peut être utilisé pour améliorer la sécurité, la performance et la disponibilité d'un site web. Par exemple, un proxy peut être utilisé pour répartir la charge de trafic entre plusieurs serveurs web, pour filtrer le trafic malveillant ou pour fournir un accès sécurisé aux ressources internes du réseau.
    
-   **Utilisation de la mise en cache :** La mise en cache est une technique courante utilisée pour améliorer la performance des sites web. Les serveurs web peuvent mettre en cache des pages web fréquemment consultées pour réduire le temps de réponse du serveur.
#### Justification du choix posé
##### Positionnement des serveurs web et de BDD:
Le positionnement des serveurs web et de la base de données est un choix important dans l'architecture d'un service web. Il existe deux options principales :

1.  Installation sur le même serveur : Cette option est courante pour les petits projets avec une faible charge de trafic. Dans ce cas, les serveurs web et la base de données sont installés sur la même machine physique ou virtuelle. Cette configuration est souvent moins coûteuse, car elle ne nécessite qu'un seul serveur. Cependant, elle peut limiter les performances en cas de pics de trafic ou de demandes intensives de la base de données, car les ressources de la machine sont partagées entre les serveurs web et la base de données.
    
2.  Installation sur des serveurs différents : Cette option est courante pour les projets avec une charge de trafic élevée ou des exigences de sécurité strictes. Dans ce cas, les serveurs web et la base de données sont installés sur des machines distinctes et communiquent via un réseau local ou une connexion à distance. Cette configuration permet de mieux répartir la charge de trafic entre les différents serveurs et de garantir une meilleure sécurité en isolant la base de données du réseau public. Cependant, cette configuration peut être plus coûteuse, car elle nécessite plusieurs serveurs et une configuration de réseau spécifique pour assurer la communication entre les différents serveurs.

3. Differentiation de web interne et web externe : Dans cette dernière option, étant donné que le client souhaite avoir un site web accessible en interne et un autre pour le grand public, on peut donc le séparés en deux -> Le serveur web externe et le serveur web interne ainsi que la DB. Pour cela nous pouvons donc mettre le site statique en externe dans la DMZ étant donné qu'il ne contient aucune donnée importante et ne fais pas d'appel à la base de donnée (statique). La base de donnée et le serveur web interne quant à eux peuvent être placés derriere un firewall dans la trusted zone et n'ouvrir les ports que aux clients B2B ou aux employés de l'entreprise.

### 4.  Choix des solutions logicielles

