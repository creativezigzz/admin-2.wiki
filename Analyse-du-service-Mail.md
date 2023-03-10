# 1) Identification dans le cahier des charges des fonctionnalités et demandes liée au service

- Chaque employé doit pouvoir avoir une adresse mail au format de : nom.prenom@woodytoys.be
- Une adresse mail générique redirigée vers le secrétariat : contact@woodytoys.be
- Une adresse mail générique redirigée vers les commerciaux : b2b@woodytoys.be
- L'envoi et la consultation de mails se font à l'aide d'un client mail installé sur les machines de l'entreprise.
- Les employés doivent pouvoir accéder à leur adresse mail en dehors du lieu de travail.
- Solution en phase aves les démarches de développement durable


# 2)Identification des besoins techniques découlant de l'étape précédente.

1. Installer un logiciel client mail sur les postes de l'entreprise
2. Configuration du client mail :
 - les adresses redirigées
 - le format des mails pour les employés
3. Configuration d'un accès à distance à l'adresse mail
4. Gestion du stockage : Local ou Cloud
5. Sécurisation des données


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

Etant donné que le client veut avoir un client mail lourd. Chaque machine de la boîte sera équipé du client mail. 
Nous opteront pour un stockage sur le cloud du service mail, pour sa facilité d'accès et de stockage et de sécurité.
Le service mail étant donné qu'il devra être accessible pour tous les employés où qu'il soit devra avoir un transfert possible vers l'internet, seras placé dans la DMZ afin de pouvoir y sécuriser les accès.


# 4)Choix des solutions logicielles

##Détermination des critères de choix en regard de la demande du client : 
- accès au mail en externe 
- sécurisation des données
- Possibilité de configurer un minimum les paramètres mails.
- Capacité d'envoie d'email et de nombres de contacts
##Identification des solutions possibles :
### 1) Microsoft Outlook 365 (payant) : 
Logiciel microsoft assez lourd qui dispose d'énormément de fonctionnalités, qu'elles soient utiles ou non malheureusement. 
Principalement utilisé en entreprise.
Destinataires quotidiens : 5 000.
Nombre maximal de destinataires par message : 500.
Stockage : 50Go
### 2) Mailerlite
 MailerLite est un outil de marketing par e-mail pour les petites entreprises
Destinataires quotidiens : 1000
nombre maximal de mail par mois : 12000
### 3) Slack 
Slack est une plateforme de communication et de collaboration pour les équipes de travail.
Plus utilisé pour communiquer que pour envoyer des mails ce logiciel est surtout conçu pour la communication en temps réel.
Stockage : 20Go

##Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés
![image](https://user-images.githubusercontent.com/45571110/224372043-7bf1bd10-83d6-4f41-b1e9-4d1eb4790f64.png)

***
D'après ce tableau comparatif nous avons décidé ceci : 
Slack n'est pas une solution viable, du fait qu'il ne propose pas de gestion des contacts à proprement parler. Ce qui semble être primordial dans une entreprise de B2B afin de pouvoir mieux gérer ses clients et autres.
Entre Microsoft 365 et MailerLite cela est plus compliqué, les deux peuvent être utilisé dans le cadre de cet entreprise mais Microsoft dispose d'une plus d'espace de stockage et d'envoie groupés de mail ce qui peut être plus utile.
De plus MailerLite ne propose pas de service de messagerie instantanée contrairement à Microsoft 365, ce qui est un petit plus pour Microsoft 365 dans le choix du service mail.
De ce fait nous opterons donc pour le logiciel payant Microsoft 365, malgré que ce soit un logiciel assez lourd, mais très complet dans ses applications possibles.


# 5)Synthèse de la solution finale et de son architecture 

   L'entreprise utilisera Microsoft 365, permettant ainsi un grand flux de mails au sein de la boîte et de leurs clients. L'accès aux mails et l'envoie de ceci seront possible partout dans le monde à condition de disposer d'une connexion internet et d'y être autorisé. 
  Le stockage des données se feras sur le Cloud. Le service mail sera situé dans la DMZ de l'entreprise afin de pouvoir gérer des connexions sécurisés avec ce service. 



## Sources : 
- https://www.youtube.com/watch?v=ffzYiUiRPmo
- https://fr.wikipedia.org/wiki/Courrier_%C3%A9lectronique
- https://nagadiweb.com/zimbra/
- https://www.infos.fr/sciences-et-technologie/2020/03/17/outlook-office-avantages-et-inconvnients-doutlook-office-et-comment-le-configurer/
- https://www.clubic.com/telecharger/actus-logiciels/dossier-367968-messagerie-10-clients-mails-pour-gerer-ses-courriers.html
- https://independant.io/comparateur/logiciel-emailing/
# ChatGpt : 
- Quels sont les avantages et les désavantages d'un service mail en DMZ ?
- Quels sont les avantages et les désavantages d'un service mail en Cloud et en Local ?
- Fait moi un tableau comparatif entre ces logiciels de mailing : Microsft OutLook Mailerlite et Slack
- LImite de mail que slack peut envoyer

