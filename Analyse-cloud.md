## 1. Identification des besoins fonctionnels pour l'hébergement des containers

Le client souhaiterai délocaliser ses services dans le cloud. Il utilise des services internes, un service web, un service mail et dns.

Le client souhaite que ses services soient conteneurisés afin de pouvoir migrer facilement ses données en cas de changement de fournisseur.  
De plus, l'entreprise s'engage pour la transition écologique, il faut donc que l'hébergeur respecte les conditions du client avec possiblement une source d'énergie verte, une sobriété numérique, ...
Finalement, l'hébergement de services sur un serveur cloud à un coût, il faut le prendre en compte.


## 2. Identification des besoins techniques découlant de l'étape précédente

La délocalisation des services dans le cloud implique que les serveurs hébergeant les conteneurs soient compatibles avec les demandes du client.

Les services cloud seront utilisés par plusieurs types d'utilisateurs avec chacun des besoins et des autorisations différentes.


* ### Adressage :  
le service cloud doit respecter les règles mises en place par l'entreprise.
* ### Sécurisation des accès via vpn :  
les données doivent être sécurisées et protégées, les services internes de l'entreprise seront hébergés sur le cloud, il faut donc faire attention à ce que ce ne soit que les personnes autorisées qui y accèdent.
* ### La sécurité :  
les données sur le cloud doivent être sécurisées pour éviter l'accès à celles-ci par des personnes mal intentionnées. Aussi bien un accès à distance qu'un accès physique aux serveurs.
* ### La fiabilité du service :  
Le service devra fournir une accessibilité élevée, l'hébergement de tous ses services implique que l'entreprise doit avoir accès au cloud pour fonctionner.
* ### La performance :  
Toute l'entreprise tournera grâce aux services cloud, il faut donc une réponse rapide afin de ne pas perdre de temps.
* ### La scalabilité: 
Les besoins de l'entreprise sont actuellement bien définis mais il est possible que l'entreprise grandisse et aie des besoins différents dans le futur.
* ### La flexibilité :  
Les serveurs cloud doivent être capables de répondre aux possibles changements dans l'architecture des services.

3. ## Identification des choix architecturaux à poser :

Il existe 2 alternatives logiques pour l'hébergement des services sur le cloud. Soit tout est stocké sur le même serveur, mais alors la sécurité d'accès aux données est plus compliqué à mettre en place. Soit les services sont stockés sur des serveurs différents :  
Les services internes (web, SOA et résolveur DNS) sont stockés sur un vpn dans le cloud. Cela permet un stockage dans un environnement sécurisé.
Les services web et mail ainsi que le SOA externe peuvent être stockés dans un serveur dans une DMZ car ces données doivent être accessibles par tous.

Il a été choisit de créer une architecture réseau séparée avec une trusted zone et une DMZ afin de limiter les risques de sécurité.

![image](https://user-images.githubusercontent.com/75579209/225653022-18326188-8f61-4e59-a615-b58fa3689b3e.png)



4. ## Choix des solutions d'hébergement : 

Il existe différents services cloud fournissant des services différents :


* ### Azure :  
Azure est un service proposé par Microsoft, il permet l'utilisation d'ACI (Azure Container Instances), ce qui permet l'utilisation rapie du CLI docker ou de VSCode. Ils permettent de passer rapidement du local au cloud.
Grace à Docker, la conteneurisation est directement appliquée et le cloud computing peut être rapidement mit en place.
Les services proposés par Azure sont variés.
En fonction des besoins de l'entreprise, les tarifs proposés par azure peuvent varier et rapidement augmenter si les besoins sont diverses et importants. Le tarif proposé par Microsoft pour un pack "Intégration continue et déploiement continu pour les conteneurs" s'élève à près de 700$ par mois.
Microsoft s'est engagé à fournir des serveurs tournant 100% aux énergies renouvelables ainsi que leurs bureaux d'ici 2025 en Europe, Moyen orient et Afrique.  
[Green it chez Azure](https://azure.microsoft.com/en-us/blog/sharing-the-latest-improvements-to-efficiency-in-microsoft-s-datacenters/#:~:text=We%20are%20committed%20to%20shifting,centers%2C%20buildings%2C%20and%20campuses.) (Consulté le 10 mars 2023)  
[Comparatif sécurité Azure et AWS](https://nira.com/aws-security-vs-azure-security/#:~:text=AWS%20and%20Azure%20are%20almost,services%20and%20options%20than%20Azure) (Consulté le 10 mars 2023)

* ### AWS :  
Le service cloud d'Amazon est le plus utilisé actuellement, il fournit des services similaires à Azure. Pour ce qui est de la sécurité, AWS et Azure sont au même niveau, AWS à juste une documentation de meilleure qualité qu'Azure et fournit un système de cryptage plus évolué avec Galois Counter Mode (GCM).
AWS s'est engagé à réduire ses émissions de gaz à effet de serre afin d'avoir des serveurs durables. Amazon est le leader mondial de la mise en vert de ses serveurs avec comme objectif 100% des serveurs tournants aux énergies renouvelables en 2025.  
[Green it chez AWS](https://www.lightreading.com/climate-change/aws-microsoft-lead-charge-in-data-center-sustainability/d/d-id/783387) (Consulté le 10 mars 2023)

* ### Heroku :  
Heroku est plus utilisé pour des petites infrastructures mais prend aussi en charge les containers. De plus Heroku n'est disponible qu'en Europe et aux États-Unis, si certains clients de l'entreprise sont en Asie, ils vont possiblement avoir des délais. 
La tarification d'Heroku commence à 250$ pour les services nécessaires à l'entreprise.
Aucune documentation n'a été trouvée sur une possible mise au vert de Heroku ou durabilité de ses serveurs. 


## Choix pour le client : 
AWS est le service proposé au client. 
Concernant les différentes questions techniques (accessibilité, de sécurité, stockage, ...) AWS à une documentation qui est assez complète. De plus, ce service est le leader du marché actuellement et les entreprises l'utilisant sont nombreuses.
AWS est disponible mondialement, donc le service est déjà disponible si l'entreprise à des objectifs ou clients a l'internationale.
AWS à aussi une politique de green it qui à été mise en place et ils souhaitent atteindre leur objectif d'ici 2 ans.
De plus, le choix d'AWS à été fait pour le prototype car ils offrent un service gratuit pendant 6 mois / 1 an.

## Choix pour le prototype : 
AWS à aussi été choisit pour le prototype. Le service que nous souhaitons utiliser est gratuit pendant 6 mois / 1 an. De plus, comme dit plus haut, AWS à une documentation assez complète et accessible.


5. ## Synthèse de la solution finale et de son architecture :  

La solution finale proposée au client est de passer par AWS pour fournir les serveurs cloud pour l'hébergement. 
Les services seront séparés en container et hébergé sur le cloud.
Ceux-ci seront séparés en 2 avec une trusted zone accessible qu'aux employés de l'entreprise qui ont été autorisés. Elle contiendra les services internes : web, SOA et résolveur DNS.
L'autre partie sera la DMZ qui sera accessible à tous, elle contiendra le SOA externe, le serveur Mail et web externe.
