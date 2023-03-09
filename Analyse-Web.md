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
