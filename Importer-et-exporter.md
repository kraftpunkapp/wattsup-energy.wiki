# Importer et exporter

## Importer un historique (CSV)

**Réglages › Historique**, carte « Import de l'historique (CSV) ». Pratique pour retrouver
les données d'avant WattsUp (export de votre fournisseur, d'un autre outil) ou combler un
trou. Depuis Home Assistant, le blueprint « envoyer l'historique » est souvent plus simple :
voir [Connecter Home Assistant](Connecter-Home-Assistant#reprendre-lhistorique).

### Format

```
timestamp,metric,kwh[,tariff_slot]
```

- En-tête facultatif. Séparateur : la **virgule** ; décimales : le **point** (`0.412`).
- Une ligne par période et par donnée.

| Colonne | Contenu |
|---|---|
| `timestamp` | **une heure pile** (`2024-01-01T00:00:00+01:00`, ou sans décalage : heure de votre fuseau) pour une ligne horaire ; **une date** (`2024-01-01`) pour une ligne quotidienne |
| `metric` | `grid_import` (achat), `grid_export` (revente), `solar_production`, `battery_charge`, `battery_charge_grid`, `battery_discharge`, ou `category:<slug>` pour un poste existant |
| `kwh` | l'énergie de la période, en kWh : une **consommation**, pas un index de compteur |
| `tariff_slot` | lignes quotidiennes d'achat seulement : `hp` ou `hc` |

Exemple en envoi horaire :

```
timestamp,metric,kwh
2024-01-01T00:00:00+01:00,grid_import,0.412
2024-01-01T00:00:00+01:00,solar_production,0
2024-01-01T01:00:00+01:00,grid_import,0.388
```

Exemple en envoi quotidien :

```
timestamp,metric,kwh,tariff_slot
2024-01-01,grid_import,6.82,hp
2024-01-01,grid_import,3.10,hc
2024-01-01,solar_production,4.2
```

### Règles

- Les lignes doivent suivre **votre mode d'envoi** (horaire ou quotidien).
- Une ligne invalide est écartée avec sa raison, sans bloquer les autres ; le rapport se
  télécharge après l'import.
- Une période déjà importée par CSV est remplacée ; une période reçue de **Home Assistant est
  conservée** (Home Assistant fait foi).
- Limites : 20 Mo et 500 000 lignes par fichier, dates des 10 dernières années, 10 imports
  par heure. Les valeurs invraisemblables sont écartées.

## Exporter vos données

**Mon compte › Mes données** :

- **Énergie** : un fichier CSV au même format que l'import, donc réimportable ;
- **Tout le reste** : un fichier JSON avec votre compte, votre foyer, vos réglages, postes,
  contrats et prix, combustibles, équipements, repères, corrections Tempo, le journal des
  envois et vos idées proposées.

Ni votre mot de passe ni votre token n'y figurent.
