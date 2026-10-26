# Alertes et notifications

WattsUp surveille quelques signaux pour vous et vous prévient avant que ça coûte cher.

## Ce qui est surveillé

Seulement ce qui concerne votre foyer (selon votre profil) :

| Alerte | Se déclenche quand | Réglage par défaut |
|---|---|---|
| **Stock de combustible bas** | le stock ne couvre plus que quelques semaines, au rythme des 21 derniers jours | 3 semaines (urgent sous 7 jours) |
| **Home Assistant silencieux** | aucun envoi reçu depuis un moment | 6 h (urgent après 24 h ; en envoi quotidien : 26 h et 72 h) |
| **Production solaire en baisse** | les 3 derniers jours produisent nettement moins que d'habitude pour le même ensoleillement | 15 % (urgent à −30 %) |
| **Dépense du mois en hausse** | à partir du 7 du mois, la dépense dépasse celle des mêmes jours de l'an dernier | 15 % (urgent au double) |
| **Offre du marché moins chère** | une offre des fournisseurs ferait économiser au moins le seuil par an par rapport à votre contrat actuel, sur vos 12 derniers mois (puissance du compteur renseignée, page [Contrats](Contrats)) | 50 €/an (urgent au double) |

## Où les voir

- Sur la [Vue d'ensemble](Vue-d-ensemble), carte **À surveiller**, avec une action en un clic.
- Une **pastille orangée** sur l'entrée de menu concernée (Chauffage, Rentabilité, Contrats,
  Vue d'ensemble).
- **Masquer** cache une alerte pendant 7 jours ; elle revient plus tôt si elle s'aggrave.

## Régler les alertes

**Réglages › Alertes** : un interrupteur et un seuil pour chaque alerte, et la case
**Recevoir aussi par email** (décochée par défaut).

## Créneaux de demain

En plus des alertes, **Réglages › Alertes › Créneaux de demain** vous prévient le soir vers
20 h quand un de vos appareils gagne à être lancé à un moment précis demain : au moins 0,30 €
d'économie, ou couvert à 80 % par le solaire. Une seule notification par soir, et par email si
vous cochez la case. Voir [Prévisions](Previsions).

## Par email

Une fois la case cochée, vous recevez un email quand une alerte apparaît ou s'aggrave (au
plus un par heure, qui regroupe les alertes nouvelles). Une alerte qui dure n'est pas
renvoyée. Le lien en bas de l'email mène aux réglages pour arrêter.

## En notification sur le téléphone ou l'ordinateur

**Mon compte › Notifications › Activer sur cet appareil**, puis acceptez la demande du
navigateur. Chaque appareil s'active séparément ; **Envoyer un essai** vérifie que tout
fonctionne. Les alertes partent alors en notification, une fois par alerte (et de nouveau si
elle s'aggrave) ; toucher la notification ouvre la bonne page.

- **iPhone** : installez d'abord WattsUp sur l'écran d'accueil (Safari › Partager › Sur
  l'écran d'accueil), ouvrez-le depuis son icône, puis activez les notifications.
- **Notifications bloquées** : autorisez-les pour le site dans les réglages du navigateur.
- La liste des appareils permet d'en retirer un.
