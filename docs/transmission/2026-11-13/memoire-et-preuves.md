# Mémoire, décisions et preuves

## Demandes et réalisations historiques

Le client demandait des boutons don/contact permettant appel ou WhatsApp, un message demandant la démarche de don, puis un audit complet avant merge, une fidélité stricte aux sources ONU et un retour possible à la v1. Il a autorisé les corrections, le merge et le push.

Le composant `.quick-cta` ouvre des liens depuis un bouton `aria-expanded`. `includes.js` gère ouverture, clic extérieur et Échap. Il est utilisé dans le header, sur le don et la participation. Contact expose des liens directs. Le montant choisi alimente WhatsApp : aucun paiement n'est traité. `tel:` délègue l'appel au téléphone ou à une application compatible.

Six audits parallèles ont couvert SEO/liens, accessibilité/JS, contenu et trois groupes d'ODD. Corrections rapportées : doubles scripts, menus blog/contact, CSS du blog, labels, quiz en boutons, contrastes, titres, liens, slogans et lazy-loading. Les anciennes notes de juillet conservent les détails historiques.

## Architecture

HTML/CSS/JS vanilla, sans compilation ni installation npm. Les partials header/footer sont chargés par fetch puis les interactions initialisées. Le site doit être servi en HTTP. Web3Forms reçoit les formulaires ; Google Sheets/gviz fournit les actualités. Ces dépendances évitent un serveur applicatif mais nécessitent des configurations externes valides.

Les données sont dans `assets/js/pages/odd-targets.js` et `odd-list.js`. Les scripts d'extraction/assemblage historiques étaient temporaires : leur disponibilité ailleurs n'est pas garantie. Aucun pipeline reproductible de comparaison ONU n'est livré. Cette documentation ne recopie aucune clé ni secret.

## ONU : conformité et limites

Références historiques, non reconsultées aujourd'hui : [pages françaises ONU](https://www.un.org/sustainabledevelopment/fr/objectifs-de-developpement-durable/), [A/RES/70/1](https://docs.un.org/fr/A/RES/70/1), [annexe A/RES/71/313](https://unstats.un.org/sdgs/indicators/Global%20Indicator%20Framework_A.RES.71.313%20Annex.French.pdf).

| Élément | Avant, rapport historique | Après, rapport historique | Contrôle du 13 novembre |
|---|---|---|---|
| Objectifs | 17 | 17 | 17 objets |
| Cibles | 169 | 169 | 169 codes uniques |
| Textes identiques | 62 ; 22 abrégés ; 85 reformulés | 169 annoncés conformes | Pas de comparaison externe |
| Descriptions de roue | Reformulations | Énoncés officiels annoncés | Syntaxe valide |

Le précédent « 100 % conforme » est une conclusion historique, pas une certification indépendante ou permanente. Référentiel mixte retenu : ODD 12 « durables » selon la page web, 7.b selon la résolution pour éviter une coquille, énoncé ODD 17 avec « développement durable » selon la résolution. L'identité mot à mot avec une seule page n'est donc pas garantie. Le seuil 1,90 dollar de 1.1 est le texte adopté historiquement, pas une validation du seuil économique actuel.

Contradiction conservée : l'audit déclarait tous les intitulés conformes avant de changer l'ODD 12. Pour une nouvelle attestation, figer sources, versions et date, archiver les textes, comparer cibles, descriptions, quiz et participation, puis faire relire les écarts.

## Preuves

- **Code lu aujourd'hui** : includes.js, header.js, début des cibles, mentions légales ciblées, CNAME, historique Git, anciennes notes Obsidian.
- **Tests exécutés aujourd'hui** : syntaxe des deux scripts ODD, includes.js et header.js ; évaluation isolée de la constante de données via Node/vm : 17 objectifs, 169 cibles, 169 codes uniques.
- **Historique rapporté** : Chrome desktop/mobile 390 px, montant WhatsApp, extraction ONU, merge et push.
- **Approbations exécutées historiquement** : corrections, merge `--no-ff`, puis push demandé par le choix « 1 ».
- **Inconnus actuels** : destinataire réel Web3Forms, contenu/partage du Sheet, déploiement et textes ONU actuels.
- **Non exécutés aujourd'hui** : navigateur, audit WCAG complet, soumission de formulaire, appel/WhatsApp, contrôle distant et revue juridique.

## Essais ratés et apprentissages

L'API REST Obsidian refusait la connexion en juillet : repli sur le coffre local. Les captures du navigateur de prévisualisation échouaient ; un autre accès Chrome a permis les essais historiques. Ces incidents ne prouvent pas un défaut du site.

L'assemblage a écrit les données puis échoué avec `window is not defined` dans Node : un script navigateur avait été chargé comme module serveur. Contrôle syntaxique, contrôle des données et essai navigateur sont trois validations différentes.

Les affirmations antérieures « sans rien inventer » sur les mentions légales sont trop fortes : récépissé disponible sur demande, forme juridique et responsable de publication nécessitent confirmation de l'ONG. Une loi citée ne certifie pas la conformité juridique.

## Risques et suites

Priorité : confirmer routage et réception des formulaires. Puis valider informations juridiques, actualités et déploiement, et rendre la comparaison ONU reproductible. Améliorations non remesurées : images lourdes/dimensions, messages inline au lieu d'alert, focus des modales et synchronisation ARIA des menus. Aucune conformité WCAG globale n'est attestée.
