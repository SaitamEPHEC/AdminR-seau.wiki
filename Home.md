# Projet : WoodyToys

## Cahier des Charges

* Mise en place d'un serveur Web
    1. Un site de vitrine (www.wt6.ephec-ti.be)
    2. Un site de vente b2b (b2b.wt6.ephec-ti.be)
    3. Un site intranet accessible uniquement depuis le réseau interne (int.wt6.ephec-ti.be)
* Mise en place d'un serveur DNS
    1. SOA accessible depuis l'extérieur
    2. Résolveur accessible depuis le réseau interne
* Mise en place d'un serveur Mail 
    1. Adresse mail fournies à chaque employé : nom.prenom@woodytoys.be
    2. Adresse mail génériques : 
    * contact@woodytoys.be, redirigée chez la secrétaire
    * b2b@woodytoys.be, redirigée sur les commerciaux
* Mise en place de la VoIP 
    1. Installation d'un serveur Asterisk permettant les communications VoIP.
    2. Tous les départements ont une VoiceMail.
    3. La comptabilité est composé d'un service comptable que l'on appelle, et qui redistribue l'appel aux deux comptables. Ils peuvent autant appeler le personnel intérieur qu'extérieur.
    4. Les commerciaux sont composés d'un service commercial que l'on appelle, et qui redistribue l'appel aux deux commerciaux. Ils peuvent autant appeler le personnel intérieur qu'extérieur.
    5. L'atelier dispose d'un poste de téléphonie permettant de joindre tous les autres départements.
    6. Le directeur et la secrétaire possèdent eux aussi une numéro. Seul la secrétaire peut joindre le directeur. Les deux peuvent appeler autant appeler le personnel intérieur qu'extérieur.
    7. Le plan de numérotation VoIp a été créé comme tel :  

Direction :  
   1000 Directeur  
              1001 Secrétaire  
              1099 VoiceMail Direction  
Comptabilité:  
 2000 Service Comptable  
              2001 Comptable 1  
              2002 Comptable 2  
              2099 VoiceMail Comptabilité  
Commercial:  
   3000 Service Commercial  
              3001 Commercial 1  
              3002 Commercial 2  
              3099 VoiceMail Commercial  
Atelier:  
      4000 Atelier  
              4099 VoiceMail Atelier  


# Schémas 
## Schéma Logique
![Schema Logique](https://github.com/SaitamEPHEC/AdminR-seau/blob/master/Schéma-logique.png)
## Schéma Physique
![Schéma logique ](https://github.com/SaitamEPHEC/AdminR-seau/blob/master/Sch%C3%A9ma%20Physique.xml)