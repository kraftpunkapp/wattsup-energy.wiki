# Guide d'utilisation de WattsUp Energy

WattsUp Energy transforme les compteurs d'énergie de votre Home Assistant en euros et en
décisions : ce que coûte le mois, quel contrat serait moins cher, quand lancer les appareils,
combien de granulés commander, quand vos panneaux seront remboursés.

Le site : **[wattsup-energy.kraftpunk.app](https://wattsup-energy.kraftpunk.app)**

## Pour commencer

1. [Premiers pas](Premiers-pas) : créer son compte, le parcours de bienvenue, installer
   l'appli sur le téléphone.
2. [Connecter Home Assistant](Connecter-Home-Assistant) : la configuration côté Home
   Assistant, pas à pas.

## Les écrans

- [Vue d'ensemble](Vue-d-ensemble) : budget, origine de la consommation, conseils.
- [Contrats](Contrats) : vos offres d'électricité, comparaison, calendrier Tempo.
- [Chauffage](Chauffage) : granulés, bois, coût par saison et réapprovisionnement.
- [Rentabilité](Rentabilite) : panneaux solaires, batterie, simulateur « Et si… ».
- [Alertes et notifications](Alertes-et-notifications) : ce qui est surveillé et comment
  être prévenu.
- [Réglages](Reglages) : profil, équipements, postes, Home Assistant, données.
- [Importer et exporter](Importer-et-exporter) : historique CSV, export de vos données.
- [Mon compte](Mon-compte) : identifiants, apparence, boîte à idées, contact.
- [Questions fréquentes](FAQ)

## Comment ça marche

Home Assistant **envoie** ses compteurs à WattsUp, chaque heure (ou chaque jour). WattsUp
n'accède jamais à votre installation : aucun port à ouvrir chez vous. La météo et le
calendrier Tempo sont récupérés par WattsUp lui-même.

Les chiffres en euros s'appuient sur vos contrats, avec les prix en vigueur chaque jour,
abonnement compris.
