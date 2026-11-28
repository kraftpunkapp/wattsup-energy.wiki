# Vue d'ensemble

La page d'accueil : ce que coûte votre énergie, d'où elle vient et comment faire mieux. Le
sélecteur en haut choisit la période (**mois** ou **année**, flèches ‹ › pour naviguer).

> **Mois et Année** se choisissent en haut de page ; en dessous, « Mesures jusqu'au… » indique
> la date du dernier envoi de Home Assistant. La carte **Budget** compare avec l'an dernier.

## À surveiller

Quand une alerte est en cours (stock bas, Home Assistant muet…), une carte en tête de page la
signale avec une action en un clic. « Masquer » la cache pour 7 jours, sauf si elle
s'aggrave. Voir [Alertes et notifications](Alertes-et-notifications).

Avec un contrat Heures creuses, un encart peut aussi vous inviter à vérifier vos horaires
(réforme à partir du 1er décembre 2026). Voir [Contrats](Contrats).

## Budget

- **Coût réel de l'électricité** sur la période, abonnement compris, calculé avec le contrat
  et les prix en vigueur chaque jour.
- Comparaison avec la **même période de l'année précédente**, en euros et en pourcentage.
- Pour l'année en cours : **« À ce rythme : ≈ X € sur l'année »**, une projection fondée sur
  les mois déjà passés et sur les mêmes mois de l'an dernier.
- Histogramme en **€** ou en **kWh** achetés : **mois par mois** en vue année (touchez un mois
  pour l'ouvrir), **jour par jour** en vue mois : touchez un jour pour lire ses chiffres à côté du graphique
  (« Tout le mois » revient au total). En option, la même période de
  l'année précédente en barre claire : à côté de chaque mois, ou derrière chaque jour.
- Si un autre contrat enregistré dans [Contrats](Contrats) vous aurait coûté au moins 30 € de
  moins par an, un encart vous le signale.
- Si votre [mensualité](Contrats#votre-mensualité) s'écarte de plus de 10 % de votre
  consommation sur l'année, un encart indique la mensualité conseillée et la régularisation
  estimée.

Sans contrat renseigné, le budget ne peut pas être chiffré : un encart mène à
[Contrats](Contrats).

## Heures pleines et heures creuses

Avec un contrat Heures creuses ou Tempo : la part de votre électricité achetée en heures
creuses et en heures pleines, en kWh, en euros et au prix moyen de chaque créneau.

## Origine de la consommation

Ce que consomme le foyer, et d'où ça vient : **réseau**, **solaire autoconsommé**,
**batterie**. La consommation du foyer est calculée ainsi : achat + production + décharge −
revente − charge.

## Production et ensoleillement

Avec des panneaux solaires : la production en barres et l'ensoleillement de votre commune en
courbe, chacun sur son échelle. Le **rendement** (kWh produits pour 1 kWh/m² de soleil reçu)
est comparé à la même période de l'année précédente. L'interrupteur « Comparer à N-1 »
affiche la production de l'an dernier en barre claire (à côté de chaque mois, derrière chaque
jour). En vue mois, touchez un jour pour lire sa production sous le graphique.

## Talon de consommation

En envoi horaire : la puissance que la maison consomme **en permanence** (box, frigo, veilles…),
mesurée chaque nuit entre minuit et 6 h. Elle est affichée en watts, avec son coût par an et son
évolution sur 12 mois. Un talon qui monte signale souvent un appareil resté allumé.

## Demain

Les meilleurs moments pour lancer les gros appareils, selon votre foyer :

- **vos appareils** (envoi horaire) : les prochains créneaux intéressants, avec leur coût, la
  part solaire et le gain, d'après les [prévisions](Previsions) ; le lien **Voir les
  prévisions heure par heure** ouvre la page détaillée ;
- **Tempo** : la couleur de demain dès qu'elle est publiée (jour rouge en premier, avec son
  prix) ;
- **heures creuses** de votre contrat, avec leurs prix ;
- sans prévisions (envoi quotidien), le **surplus solaire** habituel des 30 derniers jours.

## Postes de consommation

La consommation des appareils suivis séparément (chauffe-eau, voiture…), déclarés dans
[Réglages › Postes](Reglages#postes). Les postes de chauffage sont regroupés sur une ligne
« Chauffage » à déplier.

## Repères

Sous le sélecteur de période, **« + Repère »** note un événement (nouvel équipement,
entretien, absence…) pour expliquer plus tard une variation. Les mises en service
d'équipements et les changements de contrat y apparaissent d'eux-mêmes.

## Détail mois par mois

En bas de page, replié : pour chaque mois, électricité achetée (HP et HC), coût, production
solaire et économie solaire estimée, avec l'écart à l'année précédente.

## Masquer un bloc

Les blocs « Demain », « Contrat moins cher », « Mensualité », « Heures pleines et heures
creuses » et « Talon de consommation » ont un bouton **Masquer** (œil barré) dans leur en-tête. Pour les
réafficher : **Réglages › Vue d'ensemble**.
