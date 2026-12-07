# Reprise sans IA

## Installation

Dépôt : `https://github.com/codescooper/odd-website.git`. Domaine CNAME : `education-odd.com`. Prévoir Git, navigateur, Python 3 et Node pour les contrôles. Versions constatées : Node 24.16.0, Python 3.12.10. Aucun npm install nécessaire.

```powershell
git clone https://github.com/codescooper/odd-website.git
Set-Location odd-website
git status --short
git log -3 --oneline
py -m http.server 8532
```

Ouvrir `http://localhost:8532/`. Arrêter par Ctrl+C. Si le port est occupé, choisir 8533. Ne pas héberger la production avec ce serveur. `file://` peut bloquer fetch des partials.

## Fichiers

| Besoin | Fichier |
|---|---|
| Navigation/don | `partials/header.html` |
| Newsletter | `partials/footer.html` |
| Partials et quick-cta | `assets/js/includes.js` |
| Burger et dropdowns | `assets/js/header.js` |
| Montant de don | `faire-un-don.html` |
| Cibles | `assets/js/pages/odd-targets.js` |
| Objectifs et quiz | `assets/js/pages/odd-list.js` |
| Actualités | `assets/js/pages/actualites.js` |

## Vérifier

```powershell
node --check assets/js/includes.js
node --check assets/js/header.js
node --check assets/js/pages/odd-targets.js
node --check assets/js/pages/odd-list.js
```

Attendu : code retour 0, aucune erreur. Ne pas exécuter ces scripts directement dans Node : `window is not defined` signifie contexte navigateur absent.

Tester accueil, blog, contact, participation, don et cibles en desktop/mobile 390 px : menus souris et clavier, fermeture Échap, pas de débordement ni liens invisibles focalisables, 17 objectifs et 19 cibles en ODD 17, quiz au clavier. Choisir 10 000 FCFA : le lien WhatsApp doit contenir le montant et demander la démarche. Ne pas envoyer sans accord. Contrôler console et requêtes réseau.

Web3Forms : confirmer le destinataire dans le compte du propriétaire. Changer la clé liée à l'adresse ONG dans accueil, contact, devenir-partenaire et footer ; activer les domaines autorisés. Faire un envoi autorisé et confirmer sa réception. Un succès HTTP ne prouve pas la bonne boîte destinataire.

Actualités : suivre le mode d'emploi du Sheet, publier du contenu réel. Si vide, vérifier partage, statut publié, réponse gviz et console. Ne jamais publier de colonnes confidentielles.

## Publication et retour arrière

Procédures uniquement, non exécutées aujourd'hui. Le merge et le push ont déjà été rapportés : ne pas les refaire automatiquement. Vérifier `git status --short` et sauvegarder les travaux avant intervention. Un `git fetch origin` actualise les références ; un push peut déclencher GitHub Pages. Vérifier ensuite le déploiement et le site réel.

Préférer un revert : un nouveau commit annule le merge sans réécrire l'historique. Parent 1 de `3620ec9` : v1 `3cccfae`.

```powershell
git switch main
git pull --ff-only origin main
git revert -m 1 3620ec9 --no-edit
# Vérifier le diff et tester avant publication.
git push origin main
```

Arrêter si le répertoire n'est pas propre, en cas de conflit, ou si des changements ultérieurs dépendent de la v2. `git revert --abort` annule un revert en cours. Le tag `v1-design-sauvegarde` désigne la v1. Éviter reset hard/push forcé conseillés auparavant : risque de perte de travaux et de réécriture d'historique.

Inspection de v1 sans toucher à main :

```powershell
git worktree add --detach ../odd-website-v1 v1-design-sauvegarde
```

Une reprise réussie permet de servir le site, retrouver données et services, distinguer preuves et déclarations historiques, confirmer les formulaires et tester avant publication.
