# Complément : origines, publications et design

Capitalisation du chat accessible, ajoutée le 13 novembre 2026. Ce complément conserve les notes précédentes ; il ne constitue ni un nouvel audit complet ni une autorisation de déploiement.

## Demandes et décisions

1. Faire évoluer `/awema-dev-status` : en l'absence de STATUS, signaler le manque, auditer puis créer le statut. Modification historique d'une commande globale Claude, hors dépôt. Sa présence actuelle n'a pas été contrôlée.
2. Relier les réseaux et recevoir les contacts par courriel. Les liens Facebook et YouTube provenaient de `presse.html`. Absence de résultat Instagram/LinkedIn/X ne prouve pas l'inexistence des comptes : ne pas reprendre cette affirmation historique comme un fait.
3. Permettre au client de publier sans serveur applicatif. Google Forms/Apps Script a d'abord été proposé, puis remplacé par Google Sheets lu directement par le site. Le formulaire Google n'a pas été livré. Le client saisit effectivement dans le tableur et colle un lien d'image.
4. Préserver la version existante avant refonte. Commit `3cccfae`, tag `design-v1`, branche `design-v2` créés historiquement. Le dépôt courant contient aussi `v1-design-sauvegarde` et le merge `3620ec9` : la v2 n'est plus seulement une branche en attente.
5. Rendre le site institutionnel. La direction vert profond/or a été proposée mais non retenue. Le client a explicitement demandé l'alignement sur les ODD, puis autorisé son application : bleu ODD 17, accents ODD 3/4, Oswald et Roboto, footer enrichi et navigation compacte. Ce choix est une direction graphique du projet, pas une affiliation ou une validation ONU.
6. Restaurer les textes complets des cibles et afficher « Voir plus » pour les textes longs. Le chat initial n'avait réellement restauré que quatre cibles ODD 3/4 ; les réécritures ultérieures relèvent du commit `2473c4f` documenté ailleurs.

## Carte du fonctionnement

Le navigateur charge les pages HTML, les styles partagés et les scripts. `includes.js` récupère `partials/header.html` et `partials/footer.html` avec fetch, puis initialise les interactions. Cela nécessite HTTP, pas une simple ouverture `file://`.

`actualites.js` interroge Google Sheets via gviz, une interface renvoyant les cellules sous forme de données. Les colonnes attendues sont `date`, `titre`, `image`, `resume`, `contenu`, `lien`, `statut`. Le texte est échappé puis une syntaxe de mise en forme limitée est interprétée. Ce n'est pas un éditeur riche natif du tableur : les couleurs et le gras appliqués dans Sheets ne sont pas automatiquement repris sur le site.

**Code lu aujourd'hui :** le filtre exclut uniquement `brouillon`. Une cellule de statut vide ou différente peut donc être affichée. Ne pas considérer « publié » comme un verrou de publication strict. Une feuille accessible publiquement peut aussi exposer les brouillons au niveau des données, même si le site les masque. Ne jamais y placer d'information confidentielle.

Les formulaires utilisent Web3Forms, service externe d'envoi. La newsletter envoie une demande par courriel ; ce n'est pas une plateforme de campagnes avec consentement, désinscription et gestion de liste automatisés. Le don est une prise de contact par appel/WhatsApp, pas un paiement en ligne.

## Procédure pour le client

Dans la feuille Publications, ajouter une ligne avec date ISO (`2026-11-13`), titre, résumé, éventuellement contenu et lien. Choisir le statut voulu. Exemple de contenu : `## Bilan`, une ligne vide, puis `Merci à nos **partenaires**`. Alt+Entrée permet une nouvelle ligne dans une cellule Windows.

Pour une photo : importer dans Drive, décider explicitement de la rendre accessible en lecture, copier le lien dans `image`. Ne pas utiliser « image dans la cellule ». Le code tente une conversion en vignette Drive ; permissions, disponibilité et rendu doivent être testés dans une fenêtre non connectée. Cette méthode n'est pas un upload intégré au site et ne garantit pas un hébergement d'images pérenne.

Avant publication : vérifier titre, date, droits sur la photo, absence de données privées et rendu réel dans Actualités. Supprimer la publication d'exemple. L'existence et le partage actuels de la feuille n'ont pas été contrôlés pendant cette capitalisation.

## Navigation et charte : reprendre sans IA

Le header se règle dans `20-header.css`, les liens et dropdowns dans `21-nav.css`, le comportement mobile dans `90-responsive.css` et `header.js`. Les couleurs et familles de police sont dans `00-variables.css` ; le hero réel de l'accueil dans `assets/css/pages/home.css`.

**Code lu aujourd'hui :** logo 60 × 60 px ; ligne de header avec 8 px de padding vertical ; icônes sociales 20 px ; bouton don 14 px et padding 10 × 18 px. La hauteur minimale déclarée n'est pas la hauteur effective : logo et padding donnent au moins 76 px avant autres contraintes. Le nom est masqué visuellement via `.site-name` mais conservé pour les technologies d'assistance.

Pour ajuster : modifier une dimension à la fois, servir localement selon `reprise-sans-ia.md`, puis tester 390, 768, 1024 et 1440 px. Vérifier absence de débordement, menu burger, sous-menus, bouton don, Échap, ordre de tabulation et absence de contenu masqué sous le header fixe. Aucun nouveau test visuel n'a été exécuté aujourd'hui.

## Essais, limites et contradictions

- Les outils Drive historiques pouvaient créer une feuille mais pas la formater ; le navigateur a servi à créer le mode d'emploi et le menu de statut. Ces limites étaient celles des outils de la session, pas une impossibilité générale des API Google.
- Les captures locales échouaient parfois : extension déconnectée, onglet périmé, serveur arrêté ou cache suspecté. Changer de port a été utilisé ; cela ne prouve pas que tout écart visuel était dû au cache. Vérifier serveur, réponse HTTP et CSS chargé avant de conclure.
- La suppression des vidéos et compression des images est attestée par l'historique Git. Les chiffres 214 Mo vers 20 Mo sont des résultats historiques, pas une nouvelle mesure du poids transféré au visiteur. Les fichiers restent présents dans l'historique Git.
- `startFaviconAnimation` existe encore dans le code actuel mais n'est pas appelée dans l'initialisation lue : désactivation ne signifie pas suppression complète ni jeu d'icônes standard livré.
- Les affirmations initiales « 169 cibles vérifiées mot à mot » dépassaient les preuves accessibles de cette phase. Voir `memoire-et-preuves.md` pour le référentiel mixte et les contrôles ultérieurs. Aucun comparatif externe rejoué aujourd'hui.
- Le premier STATUS disait que le blog était rempli ; sa lecture a montré une copie ODD 4. Préférer les fichiers effectivement lus aux conclusions d'audit annoncées.
- Les dates du chat initial (juin), des commits (voir Git) et de la capitalisation (novembre) sont des repères distincts. Ne pas attribuer toute la session à la date de merge de juillet.
- « Rien n'est cassé » après une capture d'accueil ne vaut pas recette de toutes les pages. Polices officielles, légalité, accessibilité complète et réception des formulaires ne sont pas certifiées par cette documentation.

## Preuves de cette passe

Lecture locale : STATUS, transmission existante, historique Git, tags, tokens, CSS header/mobile, début et filtre des actualités, initialisation des partials. `node --check` exécuté sur includes.js, header.js et actualites.js : codes retour sans erreur. Pas d'installation, de requête aux sources ONU, de modification du produit, de fetch Git, de soumission de formulaire ni de déploiement.

La priorité reste celle du STATUS : faire confirmer par l'ONG le destinataire Web3Forms puis contrôler un envoi explicitement autorisé. Les procédures de reprise et retour arrière non destructif figurent dans `reprise-sans-ia.md`.
