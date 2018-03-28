## Le projet
Emmanuel Macron a proposé **la baisse d'un tiers du nombre de députés** à l'Assemblée Nationale - passant de 577 à 380 élus.

La conséquence induite est un **vaste redécoupage** des circonscriptions existantes. 

L'objectif du projet est de permettre à l'utilisateur de **procéder à son propre découpage électoral, en jouant sur plusieurs variables objectivitées.** Trois projections de la répartition des sièges à l'Assemblée seraient proposées en fonction des résultats des élections de 2007, 2012 et 2017 afin de montre@r l'impact du découpage électoral sur le résultat d'une élection. 

A cet outil de visualisation serai adossé **une campagne de plaidoyer pour la création d'une commission indépendante en charge du découpage électoral** via une pétition + un débat sur le fond.

Une source d'inspiration est la [California Citizens Redistricting Commission](https://en.wikipedia.org/wiki/California_Citizens_Redistricting_Commission) ; we draw the lines !

## Le contexte


En 2009, la règle retenue pour le découpage électoral est la suivante : **la répartition des sièges entre les départements est effectuée à partir de leur population municipale** depuis les résultats du recensement glissant de 2004. La répartition est toujours fondée une méthode de répartition par tranches de population mais le montant est dorénavant fixé à 125 000 habitants (un député supplémentaire est attribué pour chaque tranche supplémentaire de 125 000 habitants).

Le Gouvernement **a été habilité par ordonnance** à déterminer la modification de la délimitation des circonscriptions (avec de facto un jeu de négociation Préfets-Collectivités-élus). La délimitation proposée était soumise à une commission de contrôle. La commission était composée de 3 magistrats élus au sein du Conseil d’Etat, de la Cour des comptes et de la Cour de cassation, ainsi que de 3 personnalités désignées par le Président de la République, le président de l’Assemblée nationale et le président du Sénat. [Avis du Conseil Constitutionnel.](http://www.conseil-constitutionnel.fr/conseil-constitutionnel/francais/les-decisions/2009/decisions-par-date/2009/2008-573-dc/decision-n-2008-573-dc-du-08-janvier-2009.42045.html)

## Portage projet

* f0rk
* [Data for Good](http://www.dataforgood.fr)
* Partenariat universitaire
* 
## Cartographie

**Variables** : 
* Population
* Inscrits sur les listes électorales (par bureau de vote)
* Résultats électoraux précédents
* Délimitation géographique des bureaux de vote

Proposer une méthode de calcul en fonction des données géographiques brutes ou pondérées (méthode de quotas / représentativitié selon données INSEE) en intégrant diférentes contraintes, par exemple "une circonscription est toujours continue" ; "une circonscription est toujours dans le même département/région/commune". Possibilité de proposer une cartographie fondée uniquement sur appariement des bureaux de votes y compris sur plusieurs communes.

Même si inconstitutionnel, peut être intéressant de proposer également une méthode intégrant les résultats des élections précédentes pour proposer un découpage le plus neutre politiquement avec équilibre des forces. 

L'objectif est de laisser l'utilisateur libre de proposer sa carte de façon neutre. 

**Etat des lieux de l'existant**

Le découpage géo des circonscriptions actuelles n'a toujours pas été publié en open data ; la plupart ont toutefois été mises sur OSM (à partir des descriptions textuelles du minint, genre "de telle rue à telle rue", horrible à cartographier x 577)

https://wiki.openstreetmap.org/wiki/FR:Circonscriptions_l%C3%A9gislatives_in_France

https://au43.fr/2017/10/14/la-carte-et-la-circonscription/

IC : https://github.com/Icephale/constituency-fr-NG

Expérience analogue : 
http://autoredistrict.org/
https://medium.com/@lesgrains/pour-un-red%C3%A9coupage-%C3%A9galitaire-des-circonscriptions-4de7c4efea88

## Plaidoyer 

- Appel resseré sur la création d'une vraie commission indépendante : 

-> Pédagogie sur l'existant

-> La loi crée une commission en  a charge de concevoir un algorithme de découpage électoral

-> Il rend public cet algorithme pour un temps de concertation et auditions parlementaires

-> Sur cette base une carte électorale est proposée et controlée par la commission

- Présentation de notre dispositif / démarche

Prendra la forme d'une tribune rassemblant des signataires qualifiés
- Chercheurs
- Associations concernées
- Civic tech 


Débat sur le fond (variables, composition de la commmission, quel rôle pour une assemblée à 380...) sur Decidim ou DOS.

## Appuis californiens
[**Pat Brown Institute for Public Affairs**](https://calstatela.patbrowninstitute.org) : Raphael Sonenshein (Executive Director) qui a participé à la création de la commission et audité le process (et déjà rencontré)
* [When the People Draw the Lines An Examination of the California Citizens redistricting Commission](https://cavotes.org/sites/default/files/jobs/RedistrictingCommission%20Report6122013.pdf)
* [Entretien avec Raphael Sonenshein : « races », coalitions et élections en Californie](http://www.bullypulpit.fr/entretien-avec-raphael-sonenshein/)

[**USC Schwarzenegger Institute for State and Global Policy**](http://schwarzenegger.usc.edu) : une vidéo d'endorsement de Schwarzy sinon rien !
