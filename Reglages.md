# Réglages

Les réglages sont rangés en trois groupes. Sur ordinateur, le menu est à gauche ; sur
téléphone, une liste mène à chaque section.

Sur téléphone, **Réglages** est dans le menu du compte : touchez le rond à votre initiale, en
haut à droite.

## Mon foyer

### Profil

Ce qu'a votre foyer : panneaux solaires, batterie, granulés, bois, chauffage électrique.
L'interface masque tout ce qui ne vous concerne pas (pages, cartes, alertes).

### Localisation

Votre commune, pour la météo (température et ensoleillement). WattsUp n'utilise que des
coordonnées arrondies, et affiche l'état de la dernière mise à jour météo.

### Équipements

Selon votre profil :

- **Solaire et batterie** : revente du surplus et son prix, charge de la batterie depuis le
  réseau ;
- **Combustibles** : poids d'un sac, sacs par palette, dates de la saison de chauffe,
  équivalence en kWh ;
- **Sac de pellets versé depuis Home Assistant** : le blueprint pour décompter un sac depuis
  Home Assistant.

### Postes

Les appareils ou circuits suivis à part (chauffe-eau, chauffage, voiture…). Chaque poste a un
nom, une icône, une couleur, une case « chauffage » et un **slug** : c'est ce nom que Home
Assistant envoie (voir [Connecter Home Assistant](Connecter-Home-Assistant)). Si Home Assistant
envoie un slug inconnu, il est signalé ici pour le créer en un clic.

### Appareils

Les appareils dont vous pouvez choisir l'heure : lave-linge, lave-vaisselle, ballon d'eau
chaude, recharge du véhicule… Ajoutez-les depuis la liste proposée puis ajustez leur
**puissance**, la **durée** d'un cycle et la **plage permise** (par exemple 8 h – 22 h pour le
bruit, ou à toute heure). WattsUp cherche pour chacun le créneau le moins cher (voir
[Prévisions](Previsions)). Dix appareils au plus.

## Home Assistant et données

### Home Assistant

- **API d'ingestion** : date du dernier envoi reçu, mode d'envoi (horaire ou quotidien), adresse
  d'envoi, token (générer, régénérer, révoquer).
- **Derniers envois** : les envois reçus, avec leur résultat et les éventuels messages
  d'erreur.

### Historique

Pour retrouver votre passé : le blueprint « envoyer l'historique » de Home Assistant, ou
l'**import d'un fichier CSV**. Voir [Importer et exporter](Importer-et-exporter).

### Données

Pour contrôler et corriger ce qui a été enregistré :

- **Valeurs suspectes** : les valeurs au-delà du plausible (un saut de compteur, par
  exemple), à corriger ou supprimer ;
- **Un jour, un compteur** : toutes les valeurs d'une journée, pour vérifier ou corriger. Si
  Home Assistant envoie le niveau de votre batterie, l'entrée « Niveau de la batterie (%) »
  montre les relevés de la journée, en lecture seule ;
- **Supprimer une plage** : effacer une période où un capteur envoyait n'importe quoi, puis la
  réimporter.

## Affichage et suivi

### Vue d'ensemble

Un interrupteur par bloc facultatif de la [Vue d'ensemble](Vue-d-ensemble) : afficher ou
masquer.

### Alertes

Seuils, activation et envoi par email de chaque alerte. Voir
[Alertes et notifications](Alertes-et-notifications).
