## Client 

WoodyToys (WT) :
	Travaille en B2B -> revendeur
Tyoes d'utilisateurs :
	Employé d'entreprise -> services internes
	Clients de l'entreprise -> site web public
	Revendeurs des produits -> Acces site B2B
	
### Groupes LAN
	Comptables
	Commerciaux
	Secretaire
	Admin
	Informatique
	Boss

### Zones :
	3 zones :
		Atelier
		Hangar
		Bureau
		
### Demandes fonctionnelles
#### Hébergement distant
	Avoir tous les services dans le Cloud
	-> Solution d'hébergement
	Addressage, sécurisation des accès via VPN
#### Services internes
Les employés : accès internet + internes + externes via IP. 
DNS -> pas entreprise exté

#### Web
- Vente seulement en B2B -> revendeurs 
- 2 sites externes: 
	- www.woodytoys.be (statique HTML/CSS)
	- b2b.woodytoys.be (dynamique PHP/MySQL)
- 1 site interne :
	- Gestion interne ERP (intranet) (dynamique PHP/MySQL)
#### Mail
Adresse employés :
	nom.prenom@woodytoys.be
Adresses génériques :
	contact@woodytoys.be -> secrétaire
	b2b@woodytoys.be -> commerciaux

Client mail classique -> LOURD no webmail
depuis postes à l'entreprise + à l'extérieur
### Prototype :
- Poste clients ( Explorateur, client mail, ...)
- Proof of concept -> Web très sumple -> Tester accès DB + contrôles d'accès

### +++ Plus +++
Si le temps disponible le permet, le client souhaite également explorer  
différentes possibilités, et si possible les implémenter dans le prototype :  
- La possibilité de déployer automatiquement l’entièreté de l’infrastruc-  
ture (containers et hôtes éventuels) sur base de fichiers de configura-  
tion (par ex. avec l’outil Ansible)  
- Un système de gestion de fichiers partagés, fournissant des répertoires  
personnels et des répertoires partagés accessibles depuis l’explorateur  
de fichiers natif des postes clients.  
- un système d’annuaire type LDAP  
- Un service de téléphonie sur IP  
- un système centralisé de monitoring de l’infrastructure 
- ...