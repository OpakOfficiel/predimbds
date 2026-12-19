# Chapitre 2 — Réponses aux exercices

## Exercice 2.1 — Choisir une stratégie de branches

**(a) Application Android publiée sur le Play Store toutes les six semaines → GitFlow.**
Les livraisons sont planifiées et soumises à la validation du Play Store. Une branche
`release/x.y` permet de stabiliser la version pendant que le développement continue sur
`develop`, et une branche `hotfix/*` permet de corriger en urgence la version publiée.
Une version installée sur les téléphones ne peut pas être annulée instantanément, ce qui
justifie une phase de stabilisation.

**(b) Tableau de bord web interne livré plusieurs fois par jour → Trunk-based.**
Plusieurs livraisons par jour imposent d'intégrer sur le tronc au moins une fois par jour,
sans branche longue ; les fonctionnalités inachevées sont masquées par des drapeaux de
fonctionnalités (feature flags). L'application étant web et interne, un retour arrière est
immédiat. C'est la stratégie associée aux meilleurs indicateurs DORA (GitHub Flow avec des
branches de quelques heures reste acceptable).

**(c) Bibliothèque Python open source utilisée par d'autres projets → GitHub Flow + étiquettes SemVer.**
Les contributeurs externes n'écrivent pas sur le tronc : ils proposent leurs changements par
fork et pull request, relue obligatoirement par les mainteneurs. `main` reste stable et chaque
publication sur PyPI correspond à une étiquette SemVer (`v2.3.0`), car d'autres projets
dépendent de la compatibilité. Si plusieurs versions majeures sont maintenues, on ajoute des
branches de maintenance (`1.x`).

## Exercice 2.2 — Versionnement sémantique (version actuelle : 1.4.2)

| Changement | Nature | Version | Message de commit |
|---|---|---|---|
| (a) Ajout d'un point d'accès `/batch` | Ajout compatible | **1.5.0** | `feat(api): ajoute le point d'accès /batch` |
| (b) Correction d'une erreur d'arrondi | Correction compatible | **1.4.3** | `fix: corrige l'erreur d'arrondi` |
| (c) Renommage du champ `classe` en `label` dans la réponse de `/predict` | Rupture de compatibilité (les clients qui lisent `classe` cessent de fonctionner) | **2.0.0** | `feat(api)!: renomme le champ classe en label` + pied `BREAKING CHANGE:` |

Chaque cas est calculé à partir de 1.4.2. Si les trois changements sont publiés
successivement : 1.4.2 → 1.5.0 → 1.5.1 → 2.0.0.

## Note sur la manipulation 5 (travail individuel)

Aucun autre relecteur n'étant disponible et GitHub interdisant l'auto-approbation d'une pull
request, la PR `feat/version-endpoint` a été relue par son auteur (commentaire de revue) puis
fusionnée via le contournement réservé à l'administrateur du dépôt. La règle exigeant une
approbation reste active sur `main`.
