# Chauffage

Pour les foyers qui se chauffent aux **granulés**, au **bois** et/ou à l'**électricité**
(selon votre profil).

## Saisies rapides

En tête de page :

- **+ Sac versé** : un sac de granulés mis dans le poêle (annulable pendant 10 secondes) ;
- **+ ½ stère** de bois ;
- **Achat** : quantité (sacs, palettes, kg ou stères), prix et date ;
- **Corriger le stock** : comptez ce qu'il reste réellement ; ce relevé fait foi à partir de
  maintenant.

Le **stock** affiché est calculé : dernier relevé + achats − consommations. Vous pouvez aussi
déclarer un sac depuis Home Assistant (voir
[Connecter Home Assistant](Connecter-Home-Assistant#déclarer-un-sac-de-granulés-versé-depuis-home-assistant)).

## La saison de chauffe

Choisissez la saison avec ‹ › (la saison en cours par défaut ; ses dates se règlent dans
[Réglages › Équipements](Reglages#équipements)).

- Chiffres clés comparés à la saison précédente **sur la même durée** : coût, sacs versés,
  bois brûlé, électricité de chauffage, température moyenne.
- **Coût de chauffe par mois** sur **toute la saison**, empilé par énergie, avec la saison
  précédente en hachuré. Sous chaque mois, une **jauge « froid »** dit s'il a été doux,
  normal ou rude, ce qui permet de comparer deux hivers de rigueur différente. Un mois en cours
  est signalé comme partiel.
- La chaleur consommée par degré-jour indique si la maison chauffe plus ou moins efficacement
  qu'avant.

## Prévision de réapprovisionnement

D'après vos deux dernières saisons, corrigées du froid, et votre stock actuel, en deux colonnes :

- **Cette saison** : le stock face aux besoins d'un hiver doux, moyen ou rigoureux, avec la marge
  de chaque scénario ;
- **Saison prochaine** : choisissez le scénario, et lisez le besoin, ce qu'il restera et ce qu'il
  faut acheter, en sacs et en palettes, au prix de votre dernier achat.

Il faut au moins une saison complète de données pour une prévision fiable.

## Journal des combustibles

Vos cinq dernières saisies (achats, relevés, consommations), repérables à la couleur de leur
icône ; « Tout le journal » ouvre la liste complète. Chacune est modifiable (quantité, prix d'un achat et date) et supprimable.

Bois coupé sur place ou offert : saisissez l'achat à **0 €**. Le lot compte dans le stock et fait
baisser le coût réel de la saison, mais pas le prix retenu pour la prochaine commande, qui reprend
le dernier achat payant.

Si vous n'avez pas déclaré de bois, une invitation propose de le suivre ; « Non, masquer »
est mémorisé pour votre foyer.
