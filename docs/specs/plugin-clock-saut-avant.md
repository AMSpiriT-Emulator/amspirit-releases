Label : ready-for-agent

## Problem Statement

Quand l'utilisateur charge un SNA dans AMSpiriT Lite avec le plugin PlayCity actif, l'émulation se fige environ 20 s (une seule frame dure 21 s, `fps` tombe à 0,4) puis repart normalement. Le CPU du fil d'émulation est à 100 % pendant le gel et l'interface ne répond plus. Le même SNA se charge en moins d'une seconde sans le plugin.

Mesures : le gel est dans le rendu audio du plugin (`ymz_render`, appelé par `produce_audio` depuis le tick de la carte). L'horloge d'échantillons du plugin renvoie un nombre d'échantillons dus de l'ordre de 10^8 (le compteur de cycles absolu converti en échantillons) au lieu de quelques centaines. La cause exacte du saut du temps émulé n'est pas confirmée : un SNA réécrit le compteur de cycles du core sans que les plugins soient prévenus, mais la valeur de l'ancre et du compteur au moment du saut n'a pas été observée.

## Solution

L'horloge d'échantillons (`GfSampleClock`) ne produit plus jamais une rafale d'audio disproportionnée : un écart de temps émulé aberrant vers l'avant est traité comme une discontinuité du temps, comme l'est déjà un retour en arrière. L'horloge repart du cycle reçu, rien n'est dû pour l'intervalle sauté, et le plugin continue normalement. Le chargement d'un SNA avec PlayCity actif ne fige plus l'émulation.

## User Stories

1. En tant qu'utilisateur d'AMSpiriT Lite avec PlayCity actif, je veux charger un SNA sans que l'émulation se fige, afin de reprendre ma session immédiatement.
2. En tant qu'utilisateur, je veux que le chargement d'un SNA prenne le même temps avec ou sans PlayCity, afin de ne pas désactiver le plugin par précaution.
3. En tant qu'utilisateur, je veux que l'interface reste réactive pendant un chargement de SNA, afin de ne pas croire que l'émulateur a planté.
4. En tant qu'utilisateur qui utilise le rewind (retour arrière), je veux que le saut du temps émulé provoqué par une restauration d'état ne fige pas l'émulation, afin de pouvoir naviguer dans l'historique.
5. En tant qu'utilisateur, je veux que le son de PlayCity reprenne proprement après un chargement de SNA, sans rafale de bruit ni silence prolongé.
6. En tant qu'utilisateur, je veux que le son de PlayCity en fonctionnement normal reste identique, sans dérive ni trou, afin que la correction n'altère pas le jeu.
7. En tant qu'utilisateur, je veux que les pas de temps réguliers d'une frame (20 ms) et les pas irréguliers entre accès d'E/S produisent exactement les mêmes échantillons qu'avant, afin que le timing sonore reste exact.
8. En tant qu'utilisateur pilotant l'émulateur par l'API web, je veux que `POST /api/media` d'un SNA se termine en un temps borné, afin que mes scripts n'attendent pas 20 s.
9. En tant qu'auteur d'un plugin audio, je veux que l'horloge d'échantillons commune borne elle-même son résultat, afin de ne pas devoir me protéger contre les sauts de temps dans chaque plugin.
10. En tant qu'auteur d'un plugin audio, je veux que le contrat de `gf_clock_due` documente ce qui se passe pour un saut avant comme pour un retour arrière, afin de prévoir le comportement de mon plugin.
11. En tant que mainteneur, je veux un seuil de discontinuité exprimé en temps émulé (secondes), indépendant du taux d'échantillonnage, afin qu'il se comprenne sans calcul.
12. En tant que mainteneur, je veux qu'un test reproduise le saut observé (compteur d'environ 12 milliards de cycles après une ancre proche de zéro), afin que la régression soit détectée sans émulateur.
13. En tant que mainteneur, je veux que la correction soit limitée à l'horloge commune, afin que les autres plugins qui l'adopteront en bénéficient.

## Implementation Decisions

- Module modifié : l'horloge d'échantillons commune aux plugins audio (`GfSampleClock`, fonction `gf_clock_due`). Aucun changement d'interface : mêmes fonctions, mêmes types, même signature.
- Règle : si l'écart entre le cycle reçu et le dernier cycle vu dépasse **une seconde de temps émulé** (`clock_hz` cycles), l'appel est traité comme une discontinuité : l'horloge se ré-ancre sur le cycle reçu et renvoie 0, exactement comme pour un retour en arrière. Aucun échantillon n'est dû pour l'intervalle sauté.
- Le seuil est d'une seconde d'émulation : une frame vaut 20 ms et aucun chemin normal du core n'avance de 50 frames entre deux appels du plugin. L'émulation en pause n'avance pas le compteur de cycles.
- Choix du ré-ancrage plutôt que d'un simple plafonnement du résultat : un plafond à une seconde rendrait quand même une seconde d'audio parasite (le YMZ rejoue son état courant) et laisserait l'ancre en retard, donc une rafale à chaque appel suivant jusqu'à rattrapage. Le ré-ancrage supprime les deux effets.
- Le contrat dans l'en-tête de l'horloge est mis à jour : un cycle antérieur à ce qui est couvert **ou** postérieur de plus d'une seconde ré-ancre et renvoie 0.
- Le seuil est une constante de l'horloge, pas un paramètre de `gf_clock_init`.
- Le plugin PlayCity n'a pas à changer : il appelle déjà l'horloge à chaque tick. Le seul consommateur actuel de `gf_clock_due` est PlayCity ; les cartes sans horloge d'échantillons ne sont pas concernées.
- Cause racine côté core (prévenir les plugins quand un SNA réécrit le compteur de cycles) : hors périmètre, voir ci-dessous. Cette correction est un garde-fou valable quelle que soit la cause du saut.

## Testing Decisions

- Un bon test observe le comportement externe de l'horloge : les nombres d'échantillons renvoyés pour une suite de cycles donnée. Il ne lit pas les champs internes de la structure.
- Seam unique : l'interface publique de l'horloge (`gf_clock_init` / `gf_clock_anchor` / `gf_clock_due`), testée par le fichier de tests existant de l'horloge. Aucun nouveau seam.
- Cas à couvrir :
  - saut avant de plus d'une seconde (ancre près de 0, cycle de l'ordre de 12 milliards) : renvoie 0, et l'appel suivant à +1 s de temps émulé renvoie exactement `rate` échantillons ;
  - saut avant exactement égal au seuil et juste en dessous : rendus normalement (la frontière est incluse côté « normal ») ;
  - saut avant juste au-dessus du seuil : ré-ancrage ;
  - les tests existants (une seconde, absence de dérive sur pas irréguliers, ancre décalée, retour en arrière) passent inchangés.
- Prior art : les quatre cas déjà présents dans le fichier de tests de l'horloge, notamment le cas du retour en arrière auquel le nouveau cas ressemble.
- Pas de test de bout en bout sur émulateur dans ce périmètre ; la validation manuelle est de charger un SNA sur l'instance Qt avec PlayCity actif et de vérifier que `frame_ms` reste de l'ordre de 20 ms.
- Tests à lancer : uniquement ceux de l'horloge commune.

## Out of Scope

- Prévenir les plugins quand un SNA réécrit le compteur de cycles du core (niveau 2) : correction côté core, à spécifier à part.
- Élucider la valeur exacte de l'ancre et du compteur au moment du saut.
- L'avance du CTC du plugin sur un grand écart de temps : elle est déjà saturée sur 32 bits dans le tick de la carte et ne produit pas de gel.
- Toute modification du rendu YMZ, du filtre passe-haut ou de la file audio.
- Le plugin DigiBlaster : il n'utilise pas l'horloge d'échantillons.

## Further Notes

- Le gel n'a été observé qu'avec le Qt (PlayCity chargé) ; un émulateur headless sans le plugin charge le même SNA en moins d'une seconde. Désactiver PlayCity contourne le problème (confirmé par l'utilisateur).
- Après l'implémentation, ranger cette spec dans `docs/specs/` dans le même commit que le code.
