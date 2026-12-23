# Gestion d'un parking de 3 places

Circuit logique synchrone qui compte les places libres d'un parking de 3 places. Il est conçu et simulé dans [Digital](https://github.com/hneemann/Digital), à base de circuits de la famille 74xx.

Projet d'électronique numérique réalisé seul par Gaspari Mekogtso Labissinie, novembre 2024.

## Fonctionnement

L'état du système est le nombre de places libres, de 0 (plein) à 3 (vide).

```mermaid
stateDiagram-v2
    direction LR
    S3: 3 places libres (vide)
    S2: 2 places libres
    S1: 1 place libre
    S0: 0 place libre (plein)
    S3 --> S2: E1
    S2 --> S1: E1
    S1 --> S0: E1
    S0 --> S1: E2
    S1 --> S2: E2
    S2 --> S3: E2
```

| Signal | Rôle |
|---|---|
| `E1` | Une voiture entre : une place de moins |
| `E2` | Une voiture sort : une place de plus |
| 4 DEL | Une par état, de 0 à 3 places libres |
| DEL « Parking plein » et « Parking vide » | États 0 et 3 |

Une entrée est ignorée quand le parking est plein, et une sortie quand il est vide. Avec 1 ou 2 places libres, une entrée et une sortie simultanées s'annulent.

## Architecture

| Bloc | Composant | Rôle |
|---|---|---|
| Compteur d'état | 74163 | Mémorise le nombre de places libres |
| Mise en forme des entrées | 4 bascules D et 2 portes ET | Transforme `E1` et `E2` en impulsions d'un cycle, synchrones avec l'horloge |
| Choix de l'action | 2 multiplexeurs 4 vers 1 | Autorisent le comptage ou le chargement selon l'état actuel |
| Affichage | 74138 | Décode l'état vers les DEL |

### Décompter avec un compteur qui ne fait que monter

Le 74163 ne sait compter que vers le haut. Pour une sortie de voiture, il compte normalement. Pour une entrée, le circuit calcule la valeur précédente et la **charge** dans le compteur :

- bit 0 : `NON Q0`
- bit 1 : `Q1 ET Q0`

| Places libres | Valeur chargée |
|---|---|
| 3 | 2 |
| 2 | 1 |
| 1 | 0 |

## Essayer le circuit

1. Installer [Digital](https://github.com/hneemann/Digital) (Java requis).
2. Ouvrir `LAB_8.dig` et lancer la simulation.
3. Activer brièvement `E2` pour libérer des places, puis `E1` pour faire entrer des voitures.

Le compteur démarre à 0, donc le parking est considéré comme plein : il faut trois impulsions sur `E2` pour arriver au parking vide.

## Limites et améliorations possibles

- **DEL inversées.** Les sorties du 74138 sont actives à l'état bas : la DEL de l'état courant est éteinte et les autres sont allumées. Des inverseurs corrigeraient l'affichage.
- **Entrée maintenue.** Si `E1` ou `E2` reste actif, le passage est recompté tous les 3 cycles d'horloge. Un vrai détecteur de front ne compterait qu'une fois.
- **Pas de remise à zéro.** L'entrée de réinitialisation du 74163 est inactive en permanence.
- **Afficheur.** Le nombre de places est montré par des DEL ; un décodeur 7 segments afficherait directement le chiffre.
