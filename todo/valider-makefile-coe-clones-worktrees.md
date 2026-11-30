# Valider le Makefile COE et les clones/worktrees avec AIDD v5.15.0

- Statut : à faire
- Priorité : haute
- Créée le : 2026-11-30
- Échéance : à définir

## Objectif

Rendre l'installation AIDD reproductible sur les dépôts produits, y compris les clones neufs et worktrees Git. Évaluer les améliorations du CLI 5.9.0 et confirmer la stratégie de submodule COE versionné sans imposer une installation globale silencieuse. Complète l'évaluation historique evaluer-aidd-5.8.0.md.

## Travaux à réaliser

- [ ] Auditer le Makefile et le submodule réellement présents : version, cibles, paramètres, fichiers ignorés, gestion des erreurs et des mises à jour.
- [ ] Qualifier l'installation projet, la variante globale et leur coexistence dans une sandbox.
- [ ] Tester l'upgrade depuis CLI 5.8.0, les builds flat Kilo et les cycles setup/doctor/sync/clean.
- [ ] Définir les cibles de vérification et de remise en conformité sans effet de bord par défaut.
- [ ] Tester clone, worktree, versions concurrentes, config utilisateur, échec et rollback ; proposer le patch après validation.

## Détails techniques

### Contexte et prérequis

Dans le modèle retenu, le dépôt produit référence un socle COE via un submodule et une version AIDD explicite. Les fichiers générés ignorés par Git ne sont pas présents dans un clone neuf ni dans un nouveau worktree ; un git worktree partage l'historique Git, pas les fichiers de travail non suivis. Une installation globale peut rendre des skills disponibles partout, mais ne garantit ni la bonne version par produit, ni les rules, hooks et configs projet. Ne pas ajouter de cache distant : le téléchargement est acceptable selon la politique du projet.

#1367 corrige les rules Kilo perdues dans un build flat : fichiers par plugin/groupe et glob dans instructions, placement partagé avec l'installation. #1428 corrige le churn du manifeste strict, marketplaces.json, doctor, clean et les effets d'un setup refusé. L'auteur a testé 5.8.0 → nouvelle version, local et distant, avec setup/sync répétés. #1440 détecte les hooks édités et met à niveau le marketplace possédé par le CLI sans enlever les plugins utilisateur ; preuves surtout sur Codex/Copilot, pas une qualification Kilo. #1371 reprend une partie des générateurs Kilo de #992 ; #914 reste ouverte. Distinguer génération de rules et installation des rules d'un plugin.

### Mise en œuvre

- Dans une sandbox et un HOME isolé, relever `aidd --version`, `aidd setup --help`, `aidd doctor --help`, `aidd sync --help`, `aidd clean --help`, `aidd translate --help`. Vérifier la distribution approuvée, le tag v5.15.0, CLI 5.9.0 et les versions plugins. Ne pas confondre tag framework et CLI.
- Créer un dépôt local synthétique, avec submodule de test, config Kilo JSONC contenant commentaires et instructions utilisateur, AGENTS.md et skill non-AIDD. Utiliser `git submodule update --init --recursive` après clone autorisé. `git worktree add -b test-aidd-wt ../test-aidd-wt HEAD` dans le dépôt de test ; vérifier l'état du submodule dans ce worktree plutôt que supposer son initialisation.
- Exécuter `aidd setup --ide kilo --plugins all`, `aidd doctor`, `aidd sync`, puis répéter. Capturer l'inventaire et les hashes des fichiers suivis et ignorés (hors logs/état légitimement variable), vérifier les manifests, les instructions, les skills, agents et hooks réellement découverts. Utiliser le mode local/source supporté par le CLI selon --help ; ne pas substituer une version latest au pin.
- Tester `aidd translate <source> --to kilo --as flat --out <repertoire-temporaire>` (placeholders, source à vérifier). Vérifier que le build contient les rules, que instructions les référence, que la distribution depuis le build donne le même résultat attendu. Vérifier les chemins relatifs et scopes de rules.
- Comparer `aidd setup --global --ide kilo --plugins all`, `aidd doctor --global`, `aidd sync --global` uniquement en HOME jetable. Vérifier le modèle/skills réellement chargés et les collisions global/projet. Ne pas lancer `aidd clean --global --force` dans le HOME réel.
- Proposer des cibles Makefile (noms indicatifs à aligner sur l'existant) : aidd-check (lecture seule, version pin + état + doctor + contrôle de découverte ; message explicite si KO), aidd-setup (initialisation et installation idempotente), aidd-full-setup (remise en conformité explicitement demandée), aidd-sync (mise à jour selon pin), aidd-clean (scope projet, confirmation si destructif). Le check ne doit ni télécharger ni écraser silencieusement le global ; vérifier que doctor est lui-même sans écriture sur ce périmètre. Résoudre le chemin du dépôt depuis Git, pas depuis un cwd arbitraire. Ne pas introduire de nouvelle variable si une variable AIDD_VERSION ou équivalente existe.
- Prévoir un échec non nul et diagnostic clair si submodule non initialisé, CLI incompatible, config non préservable, hook modifié, permission ou réseau indisponible. En cas de divergence globale, signaler plutôt que réinstaller automatiquement. Épingler le SHA submodule et la version CLI/plugins, consigner le rollback vers la version précédente.

### Scénarios de test

| Scénario | Attendu |
| --- | --- |
| Clone neuf, submodule initialisé / absent | Check explicite ; setup rétablit les fichiers requis |
| Nouveau worktree avant/après setup | Skills/hooks et config réellement découverts dans le bon worktree |
| Setup puis sync puis setup | Aucun churn non justifié, pas de doublons instructions |
| Upgrade 5.8.0 → 5.9.0 | Doctor sain, versions correctes, artefacts utilisateur conservés |
| Deux projets avec pins distincts | Pas d'écrasement global silencieux ni conflit masqué |
| Build flat | Rules présentes, glob correct, cohérence build/install |
| Hook modifié / fichier utilisateur / JSONC avec commentaires | Détection, refus ou préservation conforme au contrat ; hashes |
| Échec volontaire / rollback / clean projet | Pas de corruption, pas de suppression de fichiers étrangers |
| Nouvelle session Kilo | Skill réellement invocable, rule effectivement chargée, hook exécuté |

### Limites, risques et alternatives

Un doctor vert ne prouve pas qu'un skill est découvert par Kilo : vérifier avec l'assistant. Le global n'est pas un substitut à l'isolation du worktree ni au pin par produit. #1428 indique des limites de migration manifeste et de suppression d'un répertoire outil vide. Ne pas supprimer un répertoire non détenu sans preuve ; tester sur fixture. Un worktree seul n'est pas une sandbox de sécurité. Le Makefile interne n'a pas été consulté ici : adapter les commandes aux vraies cibles.

## Critères d'acceptation

- [ ] **AC01** — Clone/worktree neufs utilisables après commande explicite, preuve de découverte Kilo.
- [ ] **AC02** — Versionnement reproductible et check sans effet de bord démontré.
- [ ] **AC03** — Upgrade, idempotence, build flat, préservation des fichiers, échec et rollback qualifiés par diff/hash.
- [ ] **AC04** — Comparatif global/projet et politique de coexistence validables.
- [ ] **AC05** — Patch Makefile proposé avec tests et documentation d'onboarding, sans changement global imposé.

## Livrables attendus

Matrice de tests et preuves, patch Makefile proposé, guide clone/worktree, décision versionnement et procédure rollback. État de chaque test PASS / FAIL / PARTIAL / BLOCKED / NOT RUN.

## Instructions d'exécution

Lire le Makefile, AGENTS.md et les règles locales avant modification. Travailler dans un dépôt jetable, ne pas changer les réglages partagés, ne pas publier de config interne. Ne pas toucher aux submodules ou branches réels sans revue. Tester d'abord l'existant puis la proposition, avec les mêmes fixtures.

## Références publiques

- [Release](https://github.com/ai-driven-dev/framework/releases/tag/v5.15.0), [Installation globale #1142](https://github.com/ai-driven-dev/framework/pull/1142), [Rules flat Kilo #1367](https://github.com/ai-driven-dev/framework/pull/1367), [Upgrade #1428](https://github.com/ai-driven-dev/framework/pull/1428), [Upgrade #1440](https://github.com/ai-driven-dev/framework/pull/1440)
- [Générateurs #1371](https://github.com/ai-driven-dev/framework/pull/1371), [Issue #914](https://github.com/ai-driven-dev/framework/issues/914), [Compatibilité](https://github.com/ai-driven-dev/framework/blob/v5.15.0/docs/COMPATIBILITY.md)
- [Tâche historique](evaluer-aidd-5.8.0.md)
