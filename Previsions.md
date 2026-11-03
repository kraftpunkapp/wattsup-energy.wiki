# Prévisions

Ce que vous allez produire, consommer et acheter **aujourd'hui et demain, heure par heure**,
et le **meilleur moment pour lancer vos appareils**. La page est dans le menu (sur téléphone,
dans la barre du bas), et la carte **Demain** de la [Vue d'ensemble](Vue-d-ensemble) y mène
aussi.

Il faut des envois **horaires** de Home Assistant : en envoi quotidien, WattsUp ne connaît pas
vos heures de consommation.

## Demain en un coup d'œil

La page de demain commence par ce que la journée devrait coûter, la part achetée en **heures
creuses** (d'après les plages de votre contrat), la répartition réseau, panneaux et batterie,
et ce que le solaire et la batterie vous évitent de payer. Suivent, pour chaque appareil
déclaré, le créneau conseillé et l'économie.

## D'où viennent les prévisions

- **Production solaire** : la météo prévue pour votre commune (rayonnement heure par heure),
  multipliée par le rendement réel de **vos** panneaux, que WattsUp apprend heure par heure sur
  vos 60 derniers jours. L'orientation et les ombres sont donc prises en compte sans rien
  régler. Les deux premières semaines, l'estimation part de la puissance de vos panneaux
  (Rentabilité › équipements).
- **Consommation** : vos habitudes des derniers jours du même type (semaine, samedi ou
  dimanche). Avec un chauffage électrique, elle tient compte du froid annoncé.
- **Batterie** : elle se charge avec le surplus prévu, puis couvre la soirée. Si Home Assistant
  envoie son **niveau** (entrée « Niveau de la batterie » du blueprint), la simulation part du
  niveau réel ; sinon elle est supposée vide à minuit.
- **Prix** : celui de votre contrat à chaque heure (heures creuses, couleur Tempo de demain, prix
  spot).

## Aujourd'hui ou demain

Le bilan du jour (production, consommation, achats au réseau et leur coût, heure où la batterie
sera pleine), puis les heures en barres : la consommation **couverte sur place** (solaire,
batterie) et **achetée**, la production en barre claire derrière, et en courbe le **coût d'un
kWh de plus** à chaque heure à venir. Touchez une heure pour lire son détail.

**Aujourd'hui**, les heures déjà écoulées montrent ce qui s'est **réellement passé** ; une
**courbe** suit la consommation prévue : pleine sur les heures écoulées (ce qui avait été prévu
la veille au soir, à comparer aux barres), puis **en pointillés** sur les heures à venir, plus
claires. Sous le graphique : « Depuis minuit : 9 kWh consommés
pour 6,4 prévus », et de même pour la production.

## Quand lancer vos appareils

Pour chacun de vos [appareils](Reglages#appareils), le créneau le **moins cher d'ici demain
soir**, dans la plage horaire que vous avez permise : un appareil profite d'abord du surplus
solaire prévu, le reste est acheté au prix de l'heure. Vous voyez le coût, la part couverte par
le solaire et ce que vous gagnez par rapport à un lancement immédiat.

## Fiabilité

Chaque soir, WattsUp garde sa prévision du lendemain, puis la compare à ce que vous avez
réellement produit et consommé : « production hier, 16,9 kWh, prévue 18,2 » et l'écart moyen
sur 7 jours. La première comparaison apparaît deux jours après le début des prévisions.

## Le soir, une notification

Facultative : dans **Réglages › Alertes › Créneaux de demain**, WattsUp vous prévient vers 20 h
quand un appareil gagne vraiment à être lancé à un moment précis demain (au moins 0,30 €
d'économie, ou couvert à 80 % par le solaire). Une seule par soir, en notification et, si vous
le souhaitez, par email.
