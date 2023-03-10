# 1) Identification dans le cahier des charges des fonctionnalités et demandes liée au service

- Chaque employé doit pouvoir avoir une adresse mail au format de : nom.prenom@woodytoys.be
- Une adresse mail générique redirigée vers le secrétariat : contact@woodytoys.be
- Une adresse mail générique redirigée vers les commerciaux : b2b@woodytoys.be
- L'envoi et la consultation de mails se font à l'aide d'un client mail installé sur les machines de l'entreprise.
- Les employés doivent pouvoir accéder à leur adresse mail en dehors du lieu de travail.
- Solution en phase aves les démarches de développement durable


# 2)Identification des besoins techniques découlant de l'étape précédente.

### Installer un logiciel client mail sur les postes de l'entreprise
###  Configuration du client mail 
- les adresses redirigées
- le format des mails pour les employés
### Configuration d'un accès à distance à l'adresse mail
### Gestion du stockage : Local ou Cloud
### Sécurisation des données confidentielles (les mails)


# 3)Identification des choix architecturaux à poser : 

## Installation du logiciel mail sur les postes de l'entreprise : 
voir point 4.
 
## gestion des identités utilisateurs : 
- chaque employé aura comme indiqué par le CdC une adresse mail sous format nom.prenom@woodytoys.be
- Deux adresses génériques : contact@woodytoys.be pour le secrétariat et b2b@woodytoys.be pour les commerciaux

## Stockage des données des boites mails : 
Il y a deux choix possible, soit en local, soit sur le cloud 

### Cloud
- Requiert une connexion internet.
- En passant par le cloud, cela offre une accessibilité simpliste pour accéder a son adresse mail.
- La gestion du stockage est plus simple. Pas besoin de matériel de stockage et très facilement expendable. Beaucoup de service propose un espace de stockage suffisamment grand gratuitement.
- En passant par un service Cloud fiable, la sécurité des données que ce soit la fuite, ou la bonne transmission des mails, est normalement assurée par le service.
- Requiert une connexion internet.

### Local 

- Dépendance au matériel local de la boîte, pour accéder au mail il faut avoir accès au machines.
- Gestion du stockage en interne et donc un coût matériel et de gestion afin de stocker les données. De plus la capacité de stockage est limité en fonction du matériel, si l'on a besoin de plus d'espaces cela se traduirai par une expansion matérielle des espaces de stockages
- La gestion de la sécurité des données (transmission et/ou fuite) doit se faire en local.
- Ne requiert pas d'une connexion internet en local.


#Traduction du choix d'architecture en schéma réseau :



# 4)Choix des solutions logicielles

Détermination des critères de choix en regard de la demande du client
Identification des solutions possibles
Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés
Présentation du choix et justification de la solution sélectionnée

# 5)Synthèse de la solution finale et de son architecture : Description de l'ensemble et

 identification des éléments importants de la configuration.

## Sources : 
- https://www.youtube.com/watch?v=ffzYiUiRPmo
- https://fr.wikipedia.org/wiki/Courrier_%C3%A9lectronique
# ChatGpt : 
- Quels sont les avantages et les désavantages d'un service mail en DMZ ?

