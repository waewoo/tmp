# Intégrer aihealth pour contrôler la complexité des Makefiles du framework COE

- Statut : à faire
- Priorité : à définir
- Créée le : 2026-11-30
- Échéance : à définir

## Objectif

**User story Jira proposée :** En tant que mainteneur d'un framework Dev/DevOps, je souhaite mesurer automatiquement la complexité des Makefiles, en complément des linters existants, afin de conserver des Makefiles simples, maintenables et principalement dédiés à l'orchestration, y compris lorsque le code est produit par des agents IA.

Checkmake et ShellCheck sont déjà utilisés. Ils ne suffisent pas à repérer les macros ou recettes contenant 50 à 100 lignes de logique, les conditions et boucles imbriquées et les responsabilités mal réparties entre Make, Shell et Python. L'objectif est de détecter précisément ces zones, de proposer une externalisation lorsque pertinente, et de prévenir les régressions dans la CI.

Principe architectural : **Thin Makefile — Fat Scripts** (scripts cohérents et eux-mêmes simples et testables). Make conserve les cibles publiques, les prérequis, l'orchestration et les appels vers les scripts. Les traitements complexes, le parsing, les erreurs, les interactions avec des outils et les transformations structurées sont confiés à des scripts Shell ou modules Python testables. Ne pas externaliser mécaniquement des dépendances Make natives ni les déclarations simples.

Périmètre initial : Makefile, makefile, GNUmakefile, *.mk du framework lui-même ; contrôle déterministe local et CI ; règles et seuils ; rapports ; documentation. Hors périmètre : refonte générale du framework, remplacement de Checkmake/ShellCheck, déploiement d'un service MCP, IA obligatoire ou généralisation à tous les dépôts consommateurs. Les refactorings des violations existantes pourront faire l'objet de tickets séparés.

## Travaux à réaliser

- [ ] Créer le ticket Jira interne à partir de cette fiche ; valider le périmètre et les critères.
- [ ] Inventorier les Makefiles et macros réels, la version de Checkmake, sa règle maxbodylength, les contrôles ShellCheck existants et la structure des tâches de qualité.
- [ ] Évaluer aihealth sur la version v0.3.1 (référence vérifiée le 2026-11-30), ou sur une version plus récente approuvée après examen du changelog et des tests.
- [ ] Vérifier licence, dépendances, provenance, sécurité, disponibilité des roues Python et grammaires, fonctionnement sans Internet ni LLM après installation et reproductibilité.
- [ ] Construire des fixtures positives/négatives, y compris blocs define/endef de 50 et 100 lignes, recettes avec continuations, conditions Make/Shell, faux positifs déclaratifs et syntaxes dynamiques.
- [ ] Comparer les résultats Checkmake seul / aihealth / analyse manuelle ; documenter les faux négatifs, faux positifs et temps d'exécution.
- [ ] Établir une baseline et calibrer les seuils de complexité ; privilégier un contrôle ciblé sur les nouveaux défauts plutôt qu'un blocage immédiat sur la dette existante.
- [ ] Intégrer une commande locale, une configuration versionnée et un job GitLab CI dans les conventions existantes ; publier les rapports comme artefacts internes.
- [ ] Vérifier les codes de retour et les erreurs d'analyse ; implémenter un contrôle par anomalie/unité si le score global est insuffisant.
- [ ] Documenter le principe architectural, les exceptions justifiées et les modalités de refactoring ; envisager Cartulary si déjà utilisé.
- [ ] Faire un POC avant/après sur une macro réelle ; préserver les contrats et exécuter les tests du framework. Ouvrir des tickets distincts pour les autres refactorings.
- [ ] Décider du passage en mode bloquant sur preuves ; prévoir rollback, maintenance de version et revue avec l'équipe.

## Détails techniques

### Contexte et prérequis

**Candidat principal : aihealth**, projet [epatel/ai-health](https://github.com/epatel/ai-health). Le README du tag v0.3.1 et le fichier de configuration ont été consultés. Il s'agit d'une CLI d'analyse statique et de scoring, sans nécessité d'un LLM pour les calculs ; le projet propose aussi des intégrations agents, non nécessaires au POC.

Prérequis documentés : Python >= 3.11 et Git >= 2.24. Les Makefiles sont traités comme un langage pris en charge :
- Une règle avec recette constitue une unité d'analyse, dont la logique Shell est analysée avec une grammaire Bash.
- Les blocs define sont analysés comme recettes réutilisables ou templates Make.
- Les branchements Make (ifeq/ifdef, $(if), $(or), $(and), $(foreach)) sont pris en compte.
- Les métriques incluent longueur, complexités cyclomatique et cognitive, profondeur d'imbrication, conditions complexes et duplication. Les recommandations peuvent suggérer le déplacement de logique Shell dans un fichier séparé.
- Le score de santé est agrégé sur 10 ; il ne garantit pas à lui seul l'absence de macro trop complexe.

**Différence avec Checkmake :** maxbodylength est un contrôle de taille de recette, pas une analyse générale de la complexité des macros. L'issue publique [#269](https://github.com/checkmake/checkmake/issues/269) documente un problème avec les lignes prolongées ; vérifier son statut et reproduire avec la version installée avant de conclure que le framework est affecté. ShellCheck contrôle les erreurs et conventions Shell ; il ne décide pas si la logique doit quitter le Makefile.

### Mise en œuvre

#### 1. Installation et découverte

Exemples documentés par le README v0.3.1, non exécutés ici. Effectuer l'installation externe seulement sur un environnement autorisé et sur données synthétiques ; dans l'environnement privé, construire ou récupérer un paquet approuvé depuis un dépôt interne, avec version/commit et dépendances verrouillés.

```bash
# Exemple public pour un POC autorisé
uv tool install "git+https://github.com/epatel/ai-health@v0.3.1"
aihealth --help
aihealth scan --help
aihealth delta --help
aihealth scan Makefile
aihealth scan Makefile --format json
aihealth scan . --format markdown --max-findings 20
aihealth scan . --report ai-health.html
```

Ne pas installer depuis Internet en CI privée. Ne pas exposer le dashboard ni utiliser MCP/hooks externes pour ce besoin. Le dashboard documenté charge une bibliothèque de graphiques depuis un CDN ; préférer les rapports texte/JSON locaux. Vérifier également l'autonomie du rapport HTML avant usage isolé. Vérifier l'absence d'egress de la CLI en environnement sans réseau et ne jamais envoyer le code ou les rapports vers un tiers.

#### 2. Configuration des seuils

Le fichier .aihealth.toml est lu à la racine du dépôt. Les clés ci-dessous sont réellement présentes dans src/aihealth/config.py au tag v0.3.1. Le déclenchement documenté est strictement supérieur au seuil.

| Métrique | Défaut v0.3.1 | Proposition initiale COE |
|---|---:|---:|
| large_method (lignes de code de l'unité) | 70 | 25 |
| complex_method (cyclomatique) | 9 | 8 |
| cognitive_complexity | 15 | 10 |
| deep_nesting | 3 | 2 |
| complex_conditional | 1 | conserver 1 |

```toml
# .aihealth.toml — hypothèse de calibration, non validée sur le framework
[thresholds]
large_method = 25
complex_method = 8
cognitive_complexity = 10
deep_nesting = 2

[scan]
exclude = ["vendor/**"]
```

Attention : les seuils sont transverses aux langages dans cette version. Limiter le périmètre du job aux Makefiles et vérifier que la configuration est effectivement appliquée aux scans unitaires et aux deltas. Ne pas durcir involontairement les contrôles Python existants. Vérifier les chemins exclus et les fichiers générés (l'outil peut ignorer les fichiers de plus de 1 Mio par défaut dans les scans de dépôt). Ne pas assimiler absence de résultat à succès.

Proposition pour le wrapper, si nécessaire : avertissement au-delà de 10 lignes utiles par recette / 15 par macro ; erreur au-delà de 25 / 30 respectivement ; complexité cognitive avertissement > 5, erreur > 10 ; imbrication avertissement > 2, erreur > 4. Ces niveaux distincts par type d'unité ne sont pas des clés natives vérifiées ; le wrapper devra calculer ou récupérer les métriques nécessaires, sans inventer des options. Calibrer ces seuils sur des exemples réels. Prévoir des exceptions ciblées, justifiées et revues pour les templates purement déclaratifs.

#### 3. Intégration locale et GitLab CI

Adapter les noms et chemins aux conventions existantes, ne pas introduire un deuxième mécanisme d'installation des outils si un mécanisme existe déjà.

Interfaces proposées :
- make lint-make-complexity : analyse des Makefiles versionnés, affiche les anomalies avec chemin, ligne, cible ou macro, métrique et seuil.
- scripts/check_make_complexity.py : wrapper optionnel, inventaire Git NUL-safe, sélection explicite Makefile/makefile/GNUmakefile/*.mk, exécution locale de la CLI et normalisation JSON. Distinguer erreurs d'analyse et violations. Ne pas suivre les symlinks hors dépôt. Éviter d'exécuter Make sur des sources non fiables.
- reports/make-complexity/ : JSON brut, synthèse et éventuellement rapport compatible GitLab Code Quality (conversion et schéma à valider).

```makefile
.PHONY: lint-make-complexity
lint-make-complexity:
	python3 scripts/check_make_complexity.py
```

Exemple de job à adapter (le runner doit déjà disposer des outils approuvés ; wrapper à implémenter si nécessaire) :

```yaml
make-complexity:
  stage: test
  script:
    - make lint-make-complexity
  artifacts:
    when: always
    paths:
      - reports/make-complexity/
  allow_failure: true
```

Phase 1 : non bloquante, baseline et calibration. Phase 2 : blocage sur les nouvelles violations critiques et sur les erreurs d'analyse inattendues, après validation. Phase 3 : réduction progressive de la dette existante. Ne pas utiliser allow_failure: true durablement si le contrôle devient obligatoire.

La CLI documente également :
```bash
aihealth delta
aihealth delta --staged
aihealth delta --base main --head HEAD lib/
aihealth scan . --fail-under 7
```
Le dernier exemple est un seuil global de score, pas un seuil par macro. Le delta peut échouer lorsque la santé se dégrade ; vérifier sa sémantique exacte avec les fixtures et choisir les refs source/cible du pipeline (merge-base pertinente et historique disponible, notamment pour clones shallow). Ne pas appliquer un delta multilangage à ce job sans décision explicite. Une grosse base peut masquer une macro problématique dans le score global : vérifier les findings individuels, le seuil et les lignes, et mettre en place une baseline stable des violations si nécessaire. Une erreur de parsing ou une absence de fichier attendu doit être visible, pas convertie en succès par un || true.

#### 4. Refactoring et préservation des contrats

Exemple fictif d'une macro d'installation contenant des dizaines de lignes de conditions, boucles et expansions : extraire les traitements dans un module Python ou un script Shell, conserver le nom de la cible et l'interface publique.

```makefile
.PHONY: install-tools
install-tools:
	python3 -m tools.install --version "$(TOOLS_VERSION)"
```

Python pour le parsing, les données structurées, la configuration, les erreurs et la logique non triviale ; Shell pour une séquence courte de commandes système. Les scripts restent soumis à Ruff/SonarQube/Pytest ou ShellCheck/Bats selon le langage. Le déplacement de logique ne doit pas être un simple transfert de complexité.

Préserver les variables et leur précédence, les paramètres, chemins et répertoires de travail, quotes et espaces, codes de retour, dépendances, exécution parallèle, propagation des signaux, comportement de make -n (attention : certaines expansions et recettes récursives peuvent s'exécuter), idempotence, clones et worktrees. Utiliser des tests de contrat plutôt qu'un remplacement massif automatique. Ajouter une règle d'architecture générique au référentiel ADR/rules interne si pertinent.

#### 5. Reporting et adoption

Localiser les anomalies à la source. Produire au minimum : version de l'outil, SHA audité, config, inventaire (analysés/exclus/erreurs), unité, chemin/ligne, smell, valeur et seuil si disponible, décision de gate, durée. Vérifier le format JSON réel avant de définir le schéma normalisé. Optionnel : rapport GitLab Code Quality, import de findings externes dans SonarQube si les Makefiles sont indexés ; cela ne crée pas de métrique native Sonar de complexité Makefile.

### Limites, risques et alternatives

- La documentation et la configuration ont été vérifiées, mais aucun scan réel ou test de performance du framework n'a été exécuté. La couverture des macros 50–100 lignes est à démontrer expérimentalement.
- GNU Make est dynamique : eval, call, includes conditionnels, expansions imbriquées, .ONESHELL, .RECIPEPREFIX, recettes multilignes, heredocs, $$ et $(shell ...) peuvent limiter la précision d'un analyseur statique. Mesurer la couverture et signaler les erreurs ; éviter d'évaluer/exécuter les macros pour les analyser.
- Les métriques ne sont pas équivalentes à celles de SonarQube sur Python ; les seuils sont une politique interne, pas une norme.
- Le score agrégé, les recommandations et les seuils peuvent changer entre versions ; verrouiller version/config et recalibrer lors d'une mise à jour.
- Alternative si couverture insuffisante : petit analyseur Python basé sur [tree-sitter-make](https://github.com/alemuller/tree-sitter-make), avec AST, comptage des lignes utiles, profondeur des fonctions et extraction prudente des recettes ; fixtures et diagnostics des nœuds non reconnus. Ne pas créer un parseur regex complet de GNU Make. Évaluer [ast-grep](https://ast-grep.github.io/advanced/custom-language.html) avec une grammaire compatible si les règles sont essentiellement structurelles.
- Conserver Checkmake et ShellCheck. [makefile2graph](https://github.com/lindenb/makefile2graph) est une aide à la cartographie, pas un substitut à la mesure de complexité ; attention aux effets de l'invocation de Make sur des sources non fiables.
- Rollback : désactiver le nouveau job/gate ou revenir à la version approuvée précédente, sans supprimer les linters existants ni modifier les cibles publiques.

### Scénarios de test

| ID | Fixture / action | Attendu |
|---|---|---|
| T01 | Cible de 2–5 lignes appelant un script | Pas de violation critique de complexité |
| T02 | Recette de 50 puis 100 lignes utiles, avec continuations | Finding localisé et gate conforme aux seuils |
| T03 | define/endef de 50 puis 100 lignes Shell | Macro détectée, nom et ligne exploitables |
| T04 | Macro Make avec if/foreach imbriqués et call | Mesures exploitables ; absence de couverture documentée si non détecté |
| T05 | Recette avec if/for/case et chaînes &&/|| | Complexité et profondeur distinctes de la seule longueur |
| T06 | Template déclaratif de 100 lignes, commentaires/blancs | Mesurer faux positifs ; exception ciblée si justifiée |
| T07 | Recettes sous .ONESHELL, CRLF, heredoc, $$ et fichiers *.mk inclus | Pas de perte silencieuse ; support ou limitation explicite |
| T08 | Fichier syntaxiquement non compris / outil absent / JSON invalide | Erreur explicite, aucun faux PASS |
| T09 | Ajout d'une violation dans une MR, dette historique inchangée | Gate de phase 2 échoue sur nouvelle violation critique |
| T10 | Nouvelle modification saine avec dette inchangée | Gate passe, dette reste visible |
| T11 | Deux scans même SHA/version/config, réseau désactivé | Findings reproductibles hors métadonnées variables, aucun appel réseau requis |
| T12 | Refactoring avant/après d'une macro | Métriques améliorées, contrats et tests fonctionnels inchangés |
| T13 | Checkmake/ShellCheck avant et après intégration | Contrôles existants préservés |
| T14 | Exécution locale, CI et checkout/worktree | Même politique, chemins résolus correctement, rapports accessibles |

Pour chaque test : PASS, FAIL, PARTIAL, BLOCKED ou NOT RUN ; conserver commande, version, SHA, résultat observé et justification. Ne pas prétendre avoir testé les cas réels avant exécution.

## Critères d'acceptation

- [ ] **AC01 — Reproductibilité et sécurité.** Version et dépendances approuvées/verrouillées ; analyse sans LLM ni egress après installation. Preuve : deux scans contrôlés (T11) et note de sécurité.
- [ ] **AC02 — Détection des macros et recettes longues.** Les fixtures 50 et 100 lignes sont détectées, avec localisation et seuil ; sinon complément ciblé ou décision no-go documentée. Preuve : T02/T03.
- [ ] **AC03 — Complexité réelle.** Les conditions et boucles imbriquées sont mesurées, indépendamment de la longueur ; support/limites des expansions Make explicités. Preuve : T04/T05/T07.
- [ ] **AC04 — Politique versionnée.** Seuils calibrés sur les Makefiles existants, exclusions documentées et templates déclaratifs traités de façon explicite. Preuve : configuration et T01/T06.
- [ ] **AC05 — Intégration.** Commande locale et job GitLab produisent des rapports exploitables ; inventaire complet ou exclusions justifiées. Preuve : T14 et artefacts.
- [ ] **AC06 — Gate fiable.** En mode bloquant, une nouvelle violation critique échoue, une modification saine avec dette inchangée passe, les erreurs inattendues ne sont pas masquées. Preuve : T08–T10.
- [ ] **AC07 — Préservation.** Checkmake et ShellCheck restent actifs ; un refactoring pilote conserve l'interface et les comportements, tests réussis. Preuve : T12/T13.
- [ ] **AC08 — Décision et maintenance.** Rapport de POC avec performances, limites, faux positifs/négatifs, stratégie de baseline, passage en blocage et rollback. Preuve : décision documentée et revue.

## Livrables attendus

- Ticket Jira interne (user story et critères ci-dessus).
- Rapport POC comparatif avec fixtures, preuves, version/commit, seuils et décision go/no-go.
- Configuration .aihealth.toml ou configuration ciblée équivalente, dépendance verrouillée, commande Make et wrapper si justifié.
- Job CI, rapports JSON et documentation d'utilisation locale/CI.
- Tests de fixtures et de contrat, exemple avant/après et liste priorisée de refactorings à traiter séparément.
- Proposition de règle d'architecture interne Thin Makefile — Fat Scripts et politique d'exception.

## Instructions d'exécution

Lire les AGENTS.md, règles du dépôt, conventions de contribution, mécanismes d'installation et workflow AIDD si applicable. Inspecter le vrai framework avant de choisir les chemins et d'écrire le wrapper. Vérifier les versions/options au moment du POC. Travailler dans un environnement temporaire ou une branche interne autorisée. Commencer par des fixtures synthétiques, puis le code interne dans son périmètre approuvé. Ne pas publier de données internes, rapports, configuration ou secrets dans ce dépôt public. Ne pas désactiver les contrôles existants et ne pas refactorer massivement sans validation.

Les seules vérifications réalisées lors de la rédaction sont la lecture du README et de config.py au tag v0.3.1, ainsi que l'identification du problème Checkmake #269. Tous les scénarios sont NOT RUN. Distinguer les hypothèses, les capacités documentées et les résultats effectivement observés. Livrer d'abord le diagnostic puis proposer l'activation du gate bloquant pour revue.

## Références publiques

- [aihealth — dépôt](https://github.com/epatel/ai-health)
- [README v0.3.1 — CLI, Makefiles, configuration](https://github.com/epatel/ai-health/blob/v0.3.1/README.md)
- [Configuration et seuils natifs v0.3.1](https://github.com/epatel/ai-health/blob/v0.3.1/src/aihealth/config.py)
- [Checkmake](https://github.com/checkmake/checkmake)
- [Checkmake #269 — maxbodylength et continuations](https://github.com/checkmake/checkmake/issues/269)
- [ShellCheck](https://www.shellcheck.net/)
- [GNU Make — manuel](https://www.gnu.org/software/make/manual/)
- [Tree-sitter Make](https://github.com/alemuller/tree-sitter-make)
- [GitLab Code Quality](https://docs.gitlab.com/ci/testing/code_quality/)
- [On the Maintenance Complexity of Makefiles](https://research.cs.queensu.ca/home/cordy/Papers/MC_WETSOM16_Complexity.pdf)
