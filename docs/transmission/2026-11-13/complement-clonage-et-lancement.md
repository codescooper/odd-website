# Complement : choix du depot et lancement local

Capitalisation le 13 novembre 2026 du chat accessible. Cette note complete la transmission existante sans reecrire les notes des autres sessions. Aucun changement du produit, installation, lancement permanent ou deploiement pendant cette documentation.

## Demande et chronologie historique rapportee

L'utilisateur voulait ouvrir le depot « odd », le cloner puis lancer le site. Deux depots publics existaient : `codescooper/siteweb-ong-odd` et `codescooper/odd-website`. L'assistant a choisi le premier sur sa date de push, sans confirmation : ce critere ne permettait pas d'identifier le bon projet.

Le mauvais depot etait un squelette Django avec `manage.py`, SQLite et un environnement Python `venv` versionne. Son executable pointait vers le Python d'une autre machine et echouait (code 103). Python etait alors absent du PATH hors raccourcis Microsoft Store. L'assistant a installe Python 3.12.10 via winget, cree `.venv`, installe Django 5.2.1, execute les migrations et lance le serveur. Les HTTP 200 montraient seulement la page de bienvenue Django et son administration, pas le site attendu.

L'utilisateur a explicitement corrige le choix et demande de supprimer ce clone. L'assistant a arrete le serveur et supprime `siteweb-ong-odd`, puis ouvert et clone **odd-website**, le bon depot. Python est reste installe ; la suppression du clone n'est pas une desinstallation de Python.

Le premier clonage du bon depot a echoue avec le code 128. Sa sortie avait ete masquee : la cause n'est donc pas connue. La relance avec sortie visible a reussi. Ne pas attribuer retrospectivement cet echec au reseau ou a l'authentification sans preuve.

Le site statique a ensuite ete servi sur `127.0.0.1:8000`. Accueil, header et footer ont repondu HTTP 200 selon les sorties historiques. A une demande ulterieure, la connexion etait refusee : relance du serveur puis HTTP 200 avec titre « ONG EDUCATION ODD ». Les identifiants de taches de cet ancien outil ne sont pas des services persistants ni des commandes reutilisables.

## Essais rates et enseignements

- `gh` demandait une authentification. La recherche publique a utilise l'API GitHub ; cela ne prouve pas un acces aux depots prives.
- La premiere extraction PowerShell de `name` a echoue. La conversion explicite du corps JSON en objets a permis la lecture des noms.
- L'ouverture par `Start-Process` a echoue (« Application introuvable »), puis `explorer.exe` a termine sans sortie. Cela atteste la commande, pas une capture du navigateur.
- Les erreurs de modele et de limitation de requetes dans le chat ne sont pas des erreurs du site.
- Un environnement virtuel Python contient des chemins propres a une machine : on le recree a partir des dependances, on ne le transporte pas comme installation portable. Le bon site n'a besoin ni de Django ni d'un venv.
- Le rapport `/awema-dev-status` a porte sur AfroCodeurs parce que le repertoire courant etait celui de ce projet. Il ne decrit pas ODD. Toujours verifier le repertoire avant une commande de statut ou une ecriture.

## Architecture et reprise sans IA

Le bon depot contient des pages HTML, styles CSS et scripts JavaScript sans compilation. `includes.js` utilise `fetch` pour injecter les partials : HTTP est necessaire pour ce fonctionnement, contrairement a une ouverture directe du fichier. Un HTTP 200 ne valide pas les menus, le responsive ou l'envoi de formulaires.

Sur une autre machine, installer Git et Python 3 si necessaire, puis suivre [la procedure complete](reprise-sans-ia.md). Dans PowerShell sur cette machine :

```powershell
Set-Location 'C:\Users\BEJ technologie\Documents\AwemA\odd-website'
git status --short
& "$env:LOCALAPPDATA\Programs\Python\Python312\python.exe" -m http.server 8000 --bind 127.0.0.1
```

Garder ce terminal ouvert ; arreter uniquement ce serveur avec Ctrl+C. Ouvrir `http://127.0.0.1:8000/`. Si le port est occupe, choisir 8001 et adapter les URL. Ce serveur est reserve aux essais locaux, pas a la production. Ne pas installer Django ou lancer `manage.py` dans ce depot.

Dans un second terminal :

```powershell
(Invoke-WebRequest 'http://127.0.0.1:8000/' -UseBasicParsing).StatusCode
(Invoke-WebRequest 'http://127.0.0.1:8000/partials/header.html' -UseBasicParsing).StatusCode
(Invoke-WebRequest 'http://127.0.0.1:8000/partials/footer.html' -UseBasicParsing).StatusCode
```

Attendu : 200 pour chaque requete, puis controle visuel du header et footer, menus au clavier et au mobile, console sans erreur. Une connexion refusee signifie verifier d'abord le terminal et le port ; elle ne justifie pas de modifier le site. Pour arreter, eviter de tuer tous les processus Python de la machine.

## Preuves actuelles et limites

Verifications executees pendant cette capitalisation : depot present sur `main`, dernier commit `3620ec9`, ancien clone `siteweb-ong-odd` absent, Python 3.12.10 executable a l'emplacement ci-dessus. Lecture actuelle de `includes.js` : chargement des partials par fetch confirme. `CNAME` contient `education-odd.com`, ce qui indique le domaine configure mais ne prouve pas le deploiement distant.

Modifications preexistantes conservees : `.claude/settings.local.json`, `STATUS.md` et documentation non suivie. Aucun AGENTS.md propre au depot trouve a sa racine ; les instructions fournies dans le chat restent applicables. Le dossier courant initial AfroCodeurs n'etait pas accessible lors du premier appel outil ; les operations ont ensuite utilise explicitement le chemin ODD.

Non rejoues aujourd'hui : clonage, installation, migrations Django, navigateur, tests HTTP du site, formulaires, comparaison ONU et production. Les succes de lancement ci-dessus sont historiques, pas une garantie qu'un serveur tourne actuellement. Les autres notes du 13 novembre documentent une version plus recente que le clone initial : ne pas confondre l'etat de juin avec l'etat present.

Prochaine action du projet inchangee : faire valider par l'ONG le destinataire Web3Forms et effectuer un envoi de controle autorise. Ne pas envoyer de formulaire, pousser ou deployer au titre de cette documentation.

Pour une nouvelle capitalisation : invoquer `$awema-memoire` dans le chat en precisant le depot concerne.
