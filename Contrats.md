# Contrats

Vos contrats d'électricité : celui en cours, ceux du passé et des offres à comparer. Tous les
montants de WattsUp en dépendent.

## Ajouter un contrat

**+ Ajouter un contrat**, juste sous votre contrat en cours, propose des modèles prêts à remplir puis ouvre un éditeur selon le type :

- **Base** : un prix du kWh et l'abonnement ;
- **Heures creuses** : prix HP et HC, plages d'heures creuses (plusieurs plages possibles) ;
- **Tempo** : les 6 prix (bleu, blanc, rouge × heures pleines et creuses) ;
- **Prix spot** : chaque heure au prix du marché de gros (EPEX France), plus l'acheminement
  (hiver et été), l'accise, les frais du fournisseur et la TVA, avec un plafond si votre offre
  en prévoit un. Saisissez les montants hors taxes de la grille de votre fournisseur ; il faut
  un envoi horaire depuis Home Assistant.
- **Personnalisé** : des règles par jour et par plage horaire, et si besoin par **période**
  de l'année : **Toujours**, **Hiver** (novembre à mars), **Été** (avril à octobre) ou mois
  par mois. Cochez **La journée commence à 6 h** si votre offre compte la nuit avec la
  veille (la nuit du dimanche au lundi reste du week-end, la saison change à 6 h).

Une règle peut aussi être réservée aux **jours de sobriété EDF** (option Zen Week-End Flex) :
cochez **Seulement les jours de sobriété EDF (Zen Flex)**. Ces jours-là, elle passe avant les
autres ; le reste du temps, elle est ignorée.

De même, **Seulement les jours rouges Tempo** réserve une règle aux jours rouges (OctoSaisons),
et **Seulement les jours Éclair** aux jours Éclair de TotalEnergies.
Pour tout le contrat, deux options : **Jours fériés facturés comme un dimanche**, et **Ajouter
le prix du marché EPEX à chaque heure** pour une offre indexée (le cours de l'heure, TVA
comprise, s'ajoute au prix de la règle ; envoi horaire nécessaire).

Des modèles prêts à remplir sont proposés, dont **Saisons** (prix d'hiver et d'été) et
**Week-end + 1 jour** (un jour de semaine choisi au prix du week-end, comme Zen Week-End Plus).

## Vue d'ensemble de la page

Le contrat en cours est à gauche, avec le diagnostic (est-il adapté à votre consommation ?),
les offres les moins chères à droite, puis la liste complète et l'historique de vos contrats.
Pour un contrat en heures creuses, une frise montre la journée tarifaire.

## Les nouveaux horaires d'heures creuses

Les heures creuses changent pour de nombreux foyers à partir du 1er décembre 2026. Avec un
contrat en heures creuses, un encart vous invite à vérifier vos horaires (facture ou espace
client). **Mettre à jour mes horaires** ouvre la saisie, préremplie avec les prix et les
plages actuels : changez les plages et la date d'effet. **Masquer** le retire pour de bon.

Vos horaires d'été diffèrent de ceux d'hiver ? Cochez **Horaires différents en été** dans la
saisie du contrat : une liste de plages pour l'hiver (novembre à mars), une pour l'été (avril
à octobre). La carte montre alors deux frises, et le calcul, la comparaison, les offres du
marché et les créneaux conseillés suivent la saison. Une fois saisies, l'encart disparaît.

## Le contrat en cours

Il est encadré et marqué **En cours** : prix du jour en grand, abonnement par mois et par
an, frise des heures creuses sur 24 h.

- **Nouveaux prix** (**Nouveaux prix ou horaires** pour un contrat en heures creuses) :
  quand votre fournisseur change ses tarifs ou vos horaires. Donnez la date d'effet : les
  anciens restent appliqués avant cette date, y compris pour une date à venir.
- **J'ai changé de contrat le…** : clôt l'ancien la veille et ouvre le nouveau.
- Pour un contrat résilié : décochez « Toujours en cours » et indiquez la date.

### Votre mensualité

Vous payez par mensualités ? Touchez **Indiquer votre mensualité** (proposé aussi dès le
parcours de bienvenue) et renseignez le montant
prélevé chaque mois, le nombre de prélèvements par an (12, ou 11 et 10 chez certains
fournisseurs) et, si vous le connaissez, le mois de votre facture de régularisation.

WattsUp compare ce que vous payez sur un an à ce que coûterait votre consommation des
12 derniers mois aux prix actuels de votre contrat :

- **Bien ajustée** (à 5 % près), **Trop élevée** ou **Trop basse**, avec la **mensualité
  conseillée** ;
- avec le mois de régularisation, une estimation de cette facture : **environ X € à payer**
  ou **en votre faveur**. Elle tient compte de ce que vous avez déjà consommé depuis la
  dernière régularisation, et estime les mois restants d'après les mêmes mois de l'an dernier.

Le calcul porte sur l'année entière : être en avance l'été et en retard l'hiver est normal, la
mensualité lisse l'année. Il faut donc **12 mois de données**, hiver compris, pour obtenir un
verdict. Si Home Assistant a laissé plus de 10 % de jours sans données, le verdict attend des envois
complets plutôt que de se tromper. Si l'écart dépasse 10 %, la [Vue d'ensemble](Vue-d-ensemble) le signale aussi.

## Comparer votre contrat

La carte **Comparez votre contrat** classe, du moins cher au plus cher, toutes les offres
rejouées heure par heure sur votre consommation des 12 derniers mois, **aux prix
d'aujourd'hui** :

- votre **contrat en cours** (pastille **En cours**) : c'est la référence ;
- vos **offres simulées** (mention « Offre simulée ») : pour en créer une proche de votre
  contrat, **Dupliquer en offre à comparer** puis modifiez les prix ;
- les **offres du marché** (nom du fournisseur, « Offre du marché · grille du … ») ;
- vos **anciens contrats** (« Ancien contrat · jusqu'au … »), masqués par défaut : **Voir
  votre ancien contrat** les affiche.

À droite, le coût sur un an et l'écart avec votre contrat : **en vert** ce qui coûterait moins
cher, **en rouge** ce qui coûterait plus, « ≈ même coût » à moins d'un euro près. Le bandeau
en haut de la page donne l'offre la plus économique.

**Payé sur les 12 derniers mois** est ce que vous avez réellement payé : chaque jour avec le
contrat et les prix en vigueur ce jour-là. Il peut différer du coût de votre contrat actuel,
calculé lui aux prix d'aujourd'hui sur toute l'année (changement de contrat ou de prix en
cours d'année).

En envoi quotidien, la comparaison d'un contrat à heures creuses dont les plages diffèrent des
vôtres est approximative ; c'est signalé sous l'offre.

### Les offres du marché

Le classement inclut les offres de plus de vingt fournisseurs (EDF dont les tarifs réglementés,
TotalEnergies, Engie, Octopus, Mint, Alpiq, Enercoop, La Bellenergie, Alterna…).

Ne sont pas classées : les offres fermées aux nouveaux abonnés, les offres réservées à
certains clients (zone géographique, véhicule électrique, panneaux solaires, contrat déjà
détenu…) et celles dont WattsUp ne sait pas encore calculer le prix.

- **Puissance du compteur** : indiquez-la la première fois (6, 9 ou 12 kVA en un clic, ou une
  autre dans la liste). Elle figure sur votre facture et votre contrat ; vous pouvez la changer
  à tout moment en haut de la carte. Une offre qui n'existe pas à cette puissance n'est pas
  listée.
- Les **5 offres du marché les moins chères** s'affichent, avec la date de leur grille de prix
  (**Ancienne** au-delà de 6 mois). **Voir les N offres du marché** déplie toute la liste.
- **Grille officielle** ouvre la grille de prix publiée par le fournisseur.
- **Ajouter à mes offres** copie l'offre dans vos offres simulées, à votre puissance : vous
  pouvez ensuite la modifier, ou indiquer que vous l'avez souscrite.
- Pour une offre dont les heures creuses dépendent du compteur, WattsUp reprend celles de votre
  contrat actuel ; s'il n'en a pas, il suppose 22 h – 6 h et le signale sous l'offre.
- Les offres **à saisons** (Zen Estival, Enercoop 2 saisons…) sont comparées comme les autres.
  Pour une offre à **jour choisi** (Zen Week-End Plus), WattsUp essaie chaque jour de la
  semaine et vous indique le moins cher pour votre consommation ; **Ajouter à mes offres**
  reprend ce jour.
- Les offres **Zen Flex** sont comparées avec les vrais jours de sobriété des 12 derniers mois.
- L'offre **Jours Éclair** l'est avec les jours Éclair annoncés. Un jour dont le calendrier ne
  dit rien est compté comme normal et signalé sous l'offre : son coût peut être sous-estimé.
- Les offres **au prix spot** (Sobry) et les offres **indexées** (Frank Dynamique) sont
  rejouées avec le prix du marché de chaque heure.
  Elles demandent un envoi horaire : en envoi quotidien, elles sont listées en bas de la carte
  comme pas encore comparables.

Le catalogue vient de [comparateur-abonnements-electricite.fr](https://comparateur-abonnements-electricite.fr)
(données ouvertes) et il est vérifié chaque jour. Les prix spot viennent d'[energy-charts.info](https://www.energy-charts.info)
(données Bundesnetzagentur | SMARD.de, licence CC BY 4.0). **Les offres peuvent ne pas être à jour :
vérifiez-les sur le site du fournisseur avant toute décision.** Aucune donnée de votre foyer
n'est envoyée pour ce calcul.

Une [alerte](Alertes-et-notifications) vous prévient quand une offre ferait économiser plus
de 50 € par an (seuil réglable).

## Jours de sobriété Zen Flex

Si l'un de vos contrats a des prix propres aux jours de sobriété EDF, la carte **Jours de
sobriété Zen Flex** montre la saison en cours (d'octobre à avril, 20 jours au plus). Les jours
viennent du calendrier tenu par comparateur-abonnements-electricite.fr : un jour annoncé par
EDF la veille peut manquer quelque temps. Touchez un jour pour le corriger (jour de sobriété
ou jour normal) ; un jour entouré a été corrigé à la main. Tous les coûts en tiennent compte.

## Calendrier Tempo

Les couleurs des jours sont récupérées automatiquement. Si une couleur est fausse, vous pouvez
corriger un jour à la main.
