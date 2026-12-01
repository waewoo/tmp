# Refactorer les Makefiles COE en modules Python testables

- Statut : à faire
- Priorité : haute (proposée)
- Créée le : 2026-12-01
- Échéance : à définir

## Objectif

**User story Jira proposée :** En tant que mainteneur d'un framework Dev/DevOps, je souhaite conserver des Makefiles fins et externaliser leur logique complexe dans des modules Python testables, afin de réduire la complexité, mesurer réellement la couverture des tests, sécuriser les refactorings et faciliter les contributions humaines et assistées par IA.

Les Makefiles peuvent contenir des macros define/endef ou recettes de 50 à 100 lignes. Checkmake et ShellCheck ne suffisent pas à garantir leur testabilité. Aucun outil généraliste mature de couverture du langage GNU Make n'a été identifié lors des recherches précédentes ; ce constat n'est pas une preuve d'inexistence. Il est préférable de concentrer les efforts sur une architecture testable avec des outils standard plutôt que de développer immédiatement un moteur de coverage Make.

Principe : **Thin Makefile — Tested Python modules**. Make conserve son rôle d'interface stable, d'orchestrateur et de gestionnaire des dépendances ; Python porte la logique procédurale complexe. Ne pas imposer un fichier Python par macro ni réécrire les mécanismes natifs de Make.

Tâche complémentaire à [intégrer aihealth](integrer-aihealth-complexite-makefiles.md) (détection de dette) et [valider les clones/worktrees](valider-makefile-coe-clones-worktrees.md) (contrats fonctionnels à préserver). Cette fiche porte sur le refactoring et sa stratégie de validation, pas sur l'installation d'aihealth ni sur une migration générale en une seule MR.

## Travaux à réaliser

- [ ] Créer une user story Jira à partir de cette fiche et faire valider les objectifs, seuils et périmètre du pilote.
- [ ] Inventorier Makefile, GNUmakefile et *.mk, macros, cibles publiques, paramètres, dépendances, appels externes, usages récursifs, prérequis, effets de bord et contrats des dépôts consommateurs.
- [ ] Établir une baseline de complexité avec les outils déjà approuvés ; exploiter le POC aihealth si disponible, sans en faire un prérequis bloquant.
- [ ] Classer les éléments à conserver dans Make, à externaliser en Python ou à laisser sous forme de scripts Shell simples ; sélectionner une macro réelle représentative (par exemple une installation ou validation d'outillage).
- [ ] Écrire des tests de caractérisation avant refactoring, en sandbox : comportement nominal, erreurs, réexécution, versions, fichiers générés, clones et worktrees si concernés.
- [ ] Définir l'architecture Python, le mode de distribution du package et le bootstrap, compatibles avec l'utilisation via submodule versionné, sans installation globale implicite.
- [ ] Implémenter le pilote en conservant les contrats publics des cibles Make ; séparer logique métier, accès au système et interface CLI.
- [ ] Écrire les tests unitaires Pytest, tests d'intégration et tests E2E des cibles publiques ; collecter coverage Python et rapports JUnit.
- [ ] Intégrer les Quality Gates dans la CI existante ; adopter d'abord une baseline réaliste et des seuils progressifs.
- [ ] Formaliser une règle d'architecture applicable aux agents IA via Cartulary/AIDD selon les conventions réelles du dépôt ; vérifier sa découverte et sa prise en compte.
- [ ] Comparer avant/après, qualifier les performances, documenter les exceptions et le rollback ; présenter les résultats et ouvrir des tickets distincts pour les migrations suivantes.

## Détails techniques

### Contexte et prérequis

- GNU Make reste l'interface utilisée par les consommateurs. Préserver noms de cibles, variables, valeurs par défaut, dépendances, comportement de make -j, codes de retour et effets observables documentés. Une modification de contrat doit être explicitement revue et versionnée.
- Vérifier les versions réellement supportées de Python, Make, Git, Shell et des runners. Python doit être disponible avant toute cible qui en dépend, notamment le bootstrap ; conserver un bootstrap minimal en Make/Shell si nécessaire.
- Réutiliser la configuration Python et CI existante (pyproject.toml, verrouillage des dépendances, environnement virtuel et dépôt de paquets approuvé). Ne pas installer de dépendances depuis Internet pendant le build privé. Ne pas écrire dans un HOME partagé ni dans un submodule en lecture seule.
- Pour une utilisation depuis un dépôt consommateur, distinguer la racine du framework (emplacement des modules) et la racine projet (emplacement des opérations). Ne pas supposer que le cwd est toujours le bon, ni qu'un venv du développeur est actif.
- Les exemples ci-dessous sont génériques, non exécutés sur le framework réel. Aligner les noms de cibles, chemins et options sur les contrats existants.

### Mise en œuvre

#### 1. Répartition des responsabilités

| Conserver dans Make | Externaliser de préférence en Python |
| --- | --- |
| Cibles publiques, .PHONY, dépendances, règles de build | Conditions métier complexes, boucles et orchestration procédurale |
| Variables simples, valeurs par défaut, includes déclaratifs | Parsing JSON/YAML, validation de versions et configuration |
| Appels simples à des outils externes | Gestion d'erreurs, retries, rollback, transactions de fichiers |
| Recettes courtes, délégation à une CLI | Manipulation structurée de fichiers, appels Git et outils avec contrôle fin |
| Bootstrap minimal quand Python n'est pas encore disponible | Logique réutilisable entre plusieurs commandes et testable indépendamment |

Une boucle ou condition simple ne justifie pas automatiquement une externalisation. Conserver les dépendances natives dans Make au lieu de réimplémenter son DAG en Python. Shell reste acceptable pour des opérations courtes et portables, avec ShellCheck et tests adaptés.

#### 2. Architecture proposée

```text
framework/
  Makefile
  mk/
    tools.mk
  pyproject.toml
  src/
    coe/
      __init__.py
      cli.py
      aidd.py
      git.py
      versions.py
      prerequisites.py
      config.py
  tests/
    unit/
    integration/
    e2e/
```

Arborescence indicative : adapter à l'existant. Organiser par responsabilité, pas par ancienne macro. Utiliser argparse (stdlib) si suffisant. Les fonctions métier acceptent leurs entrées et dépendances explicitement, retournent des données ou lèvent des exceptions ; la CLI transforme les erreurs attendues en diagnostics et codes de sortie. Éviter les effets au moment de l'import, les globals mutables, os.chdir et les appels shell=True. Utiliser pathlib, subprocess.run avec liste d'arguments, timeouts et check=True ; préserver les codes utiles et distinguer l'erreur Python du code de sortie de Make, qui normalise généralement les échecs de recette.

Exemple de délégation, à adapter après audit du chemin de distribution et de la politique des variables :

```makefile
PYTHON ?= python3
.PHONY: aidd-setup

aidd-setup:
	$(PYTHON) -m coe.cli aidd setup --version "$(AIDD_VERSION)"
```

L'exemple suppose que le package coe est installé dans l'environnement Python sélectionné. Les paramètres non fiables doivent être transmis sans interpolation Shell dangereuse (par exemple via variables d'environnement exportées et lues par Python) ; la citation double de l'exemple ne constitue pas à elle seule une protection contre des entrées arbitraires. Vérifier espaces, caractères spéciaux, secrets et conventions existantes. Envisager un point d'entrée package, un venv dédié ou un lanceur local selon la distribution retenue ; tester depuis un clone vierge et un worktree.

#### 3. Tests et mesure de couverture

- Unitaires : fonctions pures (version, configuration, validation) et logique métier avec dépendances injectées ; pytest.mark.parametrize, tmp_path, monkeypatch et unittest.mock. Tester résultats et effets attendus, pas uniquement les appels de mocks. Mock au niveau de la frontière externe, pas de la fonction sous test.
- Intégration : vrais dépôts Git locaux temporaires et fichiers fixtures ; doubles contrôlés pour les services externes ; cas d'erreur, timeouts et permissions. Utiliser un HOME temporaire et bloquer les accès réseau non nécessaires.
- E2E : appeler les cibles Make publiques via subprocess dans un environnement isolé, vérifier état final, paramètres transmis, code retour et stderr, dépendances et répétition ; contrôler un vrai bootstrap avec artefacts locaux autorisés. Pour une installation deux fois, comparer fichiers/hashes/manifestes et exclure seulement les éléments légitimement volatils documentés.

Exemples de commandes (dépendances pytest et pytest-cov à installer via le mécanisme approuvé) :

```bash
python -m pytest tests/unit tests/integration \
  --cov=coe --cov-branch --cov-report=term-missing \
  --cov-report=xml:reports/coverage.xml \
  --cov-report=json:reports/coverage.json \
  --cov-report=html:reports/htmlcov \
  --junitxml=reports/junit-python.xml
python -m pytest tests/e2e --junitxml=reports/junit-e2e.xml
```

La commande suppose le package importable et reports/ créé. La couverture ne concerne que le code Python effectivement instrumenté. Les processus Python démarrés via Make ne sont pas automatiquement couverts dans toutes les versions/configurations de coverage.py ; si l'on souhaite les inclure, qualifier le mécanisme de subprocess coverage de la version verrouillée (configuration patch = subprocess si supportée), collecte des fichiers .coverage.* et combinaison. Ne pas fusionner des résultats non instrumentés ni prétendre couvrir les lignes Make avec Coverage.py.

Mesurer séparément :
- couverture des lignes Python : covered_lines / num_statements ;
- couverture des branches Python : covered_branches / num_branches ;
- couverture fonctionnelle des cibles publiques Make : cibles possédant au moins un test E2E avec assertions de contrat réussi / inventaire des cibles publiques du périmètre ;
- couverture des scénarios critiques : scénarios validés / scénarios identifiés.

Maintenir un inventaire versionné cibles → tests/scénarios, avec exclusions motivées, et vérifier automatiquement que toute nouvelle cible publique est associée à un test. Ne pas confondre présence d'un test, exécution d'une cible et succès du test. Un traceur GNU Make --trace peut compléter l'observation des recettes exécutées, sans fournir un coverage de branches ou de lignes Make. Ne pas développer MakeCov avant d'avoir évalué le gain du refactoring.

#### 4. Quality Gates locales et GitLab CI

Seuils initiaux proposés à calibrer sur la baseline :
- recettes Make : 10 lignes logiques maximum ; macros : 15 lignes logiques maximum ; au-delà, examiner la complexité, externaliser ou justifier une exception. Ne pas compter les déclarations, commentaires et continuations de manière trompeuse ; préciser la méthode du linter.
- Python : objectif 90 % de lignes et 85 % de branches sur le code migré, sans baisse non justifiée ; éviter une obligation de 100 % artificielle. Les branches non applicables doivent être indiquées comme telles.
- 100 % des cibles publiques du pilote et des scénarios critiques identifiés validés ; toute régression de contrat bloque.
- lint/format Python avec Ruff (complexité cyclomatique C901 si activée et calibrée), typage si convention existante, Checkmake/ShellCheck maintenus ; analyse de complexité Make complémentaire si qualifiée.

Attention : pytest-cov --cov-fail-under et coverage.py fail_under appliquent un seuil global de couverture, pas deux seuils indépendants lignes/branches. Pour des seuils distincts, lire reports/coverage.json avec un contrôle Python testable, vérifier les compteurs covered_lines, num_statements, covered_branches, num_branches, échouer si le rapport manque ou est invalide, traiter le dénominateur nul explicitement. Ne pas afficher un score artificiel en l'absence de données.

Exemple de job à intégrer à la CI existante, sans imposer une image externe ni une nouvelle convention de stages :

```yaml
test:coe-python:
  script:
    - mkdir -p reports
    - python -m pytest tests/unit tests/integration --cov=coe --cov-branch --cov-report=term-missing --cov-report=xml:reports/coverage.xml --cov-report=json:reports/coverage.json --junitxml=reports/junit-python.xml
    - python scripts/check_coverage.py reports/coverage.json
  artifacts:
    when: always
    reports:
      junit: reports/junit-python.xml
      coverage_report:
        coverage_format: cobertura
        path: reports/coverage.xml
    paths:
      - reports/
```

scripts/check_coverage.py est à implémenter et tester ; il n'existe pas nécessairement. Installer les dépendances avant le job selon les conventions internes. Prévoir un job E2E séparé et sa publication JUnit. Cobertura permet les annotations du diff Python dans GitLab ; un pourcentage global affiché dans la MR nécessite, si souhaité, une configuration coverage adaptée à une sortie déterministe. Ne pas inventer d'annotations de lignes Make. Vérifier les formats de rapports sur la version GitLab effectivement utilisée. Les rapports restent dans le périmètre autorisé.

#### 5. Règle Cartulary / AIDD proposée

Identifier le chemin et le format réellement supportés par Cartulary dans le dépôt, sans inventer de schéma ni dupliquer les règles existantes. Proposition de contenu à adapter dans la langue normative du projet :

> **Thin Makefile / Tested Python** — MUST conserver les cibles publiques, leurs contrats et les dépendances natives dans Make. MUST externaliser la logique procédurale complexe, les traitements structurés et la gestion d'erreurs non triviale dans des modules Python cohérents et testables, sauf exception motivée. MUST ajouter des tests de caractérisation avant un refactoring comportemental, puis des tests unitaires de la logique et des tests de contrat des cibles concernées. MUST préserver la compatibilité des clones/worktrees et la sécurité des paramètres. SHOULD maintenir des recettes de dix lignes logiques et macros de quinze lignes au plus ; un dépassement nécessite une revue et une justification, non une externalisation mécanique. MUST NOT considérer le coverage Python comme une preuve du coverage Make. MUST exécuter les contrôles locaux/CI approuvés et fournir les résultats réels.

Vérifier la découverte effective de la règle dans une nouvelle session de l'agent cible, y compris depuis un dépôt consommateur et un worktree si concernés. Tester une demande synthétique d'ajout d'une macro complexe : l'agent doit proposer une délégation Python et les tests associés. La règle IA ne remplace pas les contrôles déterministes de la CI.

#### 6. Migration progressive

1. Baseline et ADR : périmètre, choix de distribution, contrats et risques.
2. Tests de caractérisation du comportement existant.
3. Extraction d'une seule unité représentative ; tests Python et comparaison avant/après.
4. Passage de la cible à la CLI, vérification des consommateurs et des erreurs.
5. Intégration CI, observation des seuils puis activation des gates validées.
6. Revue et extension par lots indépendants ; éviter une réécriture globale.

Rollback : revert de la MR et restauration du pin/distribution antérieure, sans laisser d'état partiellement installé. Si la migration touche des fichiers générés ou configurations utilisateur, tester la restauration et la préservation des fichiers non détenus.

### Limites, risques et alternatives

- La logique déplacée n'est pas automatiquement de meilleure qualité : conserver des fonctions courtes, des modules cohérents et des interfaces stables. Ne pas créer un script par ancienne macro.
- Le coût de démarrage Python peut être significatif si une macro était appelée des centaines de fois pendant l'expansion ; mesurer les commandes courantes et éviter un subprocess Python par petite opération. Ne pas déplacer aveuglément une fonction d'expansion Make dans une CLI.
- L'ajout d'un runtime/de dépendances peut compliquer le bootstrap, l'usage via submodule et les environnements hors ligne ; comparer package interne, venv local et bootstrap minimal.
- Le coverage prouve le passage dans du code, pas la qualité des assertions. Examiner les scénarios, erreurs et branches importantes ; envisager tests de mutation ultérieurement si pertinent.
- Les tests E2E doivent être isolés des vrais services, dépôts et secrets. Ne pas journaliser tokens, environnement complet ou arguments sensibles. Vérifier les chemins, symlinks et limites de suppression.
- Alternatives : conserver une macro déclarative simple ; extraire en Shell avec Bats/ShellSpec et coverage Shell si qualifié ; utiliser un collecteur de target coverage avec Make --trace/Remake seulement si le besoin résiduel le justifie. Ne pas prétendre que ces outils couvrent nativement les fonctions et branches Make.

### Scénarios de test

| Scénario | Attendu / preuve |
| --- | --- |
| Cible nominale avant/après | Même état final et contrat de sortie documenté |
| Paramètres par défaut et surcharges | Même résolution, validation et transmission |
| Entrées invalides, espaces et caractères spéciaux | Refus ou traitement sûr, aucune exécution inattendue |
| Outil absent, erreur externe, timeout | Diagnostic exploitable, échec propagé à Make |
| Clone vierge et worktree, submodule initialisé/absent | Bootstrap prévisible, chemins et versions corrects |
| Exécution depuis différents cwd autorisés | Opérations dans le bon projet, modules résolus correctement |
| Installation répétée | Pas de churn ou écrasement non justifié ; comparaison hashes/manifestes |
| Fichier utilisateur préexistant, permissions, symlink | Préservation, refus sûr ou erreur explicite |
| Dépendances et make -j si supporté | Contrat d'ordre/parallelisme préservé, pas de course |
| Python absent ou incompatible | Message clair et bootstrap documenté |
| Rapport coverage absent / seuil non atteint | Quality Gate échoue ; seuils ligne et branche testés séparément |
| Nouvelle cible publique sans test | Contrôle d'inventaire échoue |
| Règle agent IA chargée / non chargée | Preuve de découverte et comportement attendu, limites signalées |
| Rollback du pilote | Ancien comportement restauré, état utilisateur préservé |

## Critères d'acceptation

- [ ] **AC01 — Inventaire et baseline établis.** Preuve : tableau des cibles, macros, complexités, contrats, risques et candidats à la migration.
- [ ] **AC02 — Architecture et distribution validées.** Preuve : ADR comparant les alternatives et démonstration depuis clone/worktree sans dépendance globale implicite.
- [ ] **AC03 — Pilote refactoré sans rupture.** Preuve : diff ciblé, comparaison avant/après, cible Make courte, module Python cohérent, tests de caractérisation.
- [ ] **AC04 — Tests unitaires et intégration pertinents.** Preuve : rapports Pytest/JUnit et cas nominaux, négatifs, limites et erreurs avec assertions.
- [ ] **AC05 — Couverture Python mesurée honnêtement.** Preuve : rapports JSON, HTML et Cobertura ; seuils distincts ligne/branche validés ou baseline/exception approuvée ; aucune assimilation au coverage Make.
- [ ] **AC06 — Contrats Make validés.** Preuve : inventaire cibles publiques du pilote → tests E2E réussis, tous scénarios critiques couverts, preuves d'idempotence et de propagation des erreurs.
- [ ] **AC07 — CI reproductible et bloquante selon la politique approuvée.** Preuve : pipeline réel, publication JUnit/Cobertura, test d'échec volontaire de chaque gate et traitement des rapports manquants.
- [ ] **AC08 — Règle Cartulary/AIDD intégrée et découverte.** Preuve : fichier de règle, test de découverte, exemple de comportement de l'agent et contrôles déterministes associés.
- [ ] **AC09 — Sécurité, performances et rollback qualifiés.** Preuve : tests en sandbox, vérification des effets de bord, mesure avant/après et procédure de retour arrière exécutée.
- [ ] **AC10 — Plan d'adoption progressive établi.** Preuve : priorisation des autres macros, estimation à partir du pilote, décisions et exceptions documentées.

## Livrables attendus

- User story Jira et ADR d'architecture Make/Python, avec baseline et plan de migration.
- Patch pilote : Makefiles, package Python, configuration de distribution et bootstrap, tests unitaires/intégration/E2E.
- Configuration des linters, collecteur de seuils coverage Python et inventaire versionné cibles/scénarios/tests.
- Jobs CI et rapports JUnit, Cobertura, JSON/HTML ; comparaison des complexités, performances et comportements.
- Règle Cartulary/AIDD et documentation de contribution, exceptions, rollback et stratégie d'adoption.
- Bilan de validation : statut PASS/FAIL/PARTIAL/BLOCKED/NOT RUN par AC, commandes exécutées, preuves et blocages.

## Instructions d'exécution

Lire AGENTS.md, les règles Cartulary/AIDD et les conventions Python/CI du dépôt cible avant toute action. Examiner le vrai Makefile et confirmer les chemins, contrats et versions. Commencer par une sandbox et les tests de caractérisation. Faire un pilote limité puis soumettre le patch et l'ADR à revue ; ne pas lancer de refonte globale ni modifier les dépôts consommateurs sans autorisation. Exécuter uniquement les actions locales approuvées, ne pas publier de code ou données internes, ne pas utiliser de secrets réels pour les tests. Conserver les résultats réels et les blocages, ne jamais déclarer une validation PASS sans preuve. Cette fiche publique ne contient que des exemples génériques ; compléter les détails propres au framework uniquement dans le périmètre interne autorisé.

## Références publiques

- [GNU Make — manuel](https://www.gnu.org/software/make/manual/)
- [GNU Make — options, dont --trace](https://www.gnu.org/software/make/manual/html_node/Options-Summary.html)
- [Pytest — documentation](https://docs.pytest.org/en/stable/)
- [pytest-cov — documentation](https://pytest-cov.readthedocs.io/en/latest/)
- [Coverage.py — branch coverage](https://coverage.readthedocs.io/en/latest/branch.html)
- [Coverage.py — configuration](https://coverage.readthedocs.io/en/latest/config.html)
- [Coverage.py — commande JSON](https://coverage.readthedocs.io/en/latest/commands/cmd_json.html)
- [Python — subprocess](https://docs.python.org/3/library/subprocess.html)
- [Ruff — règles](https://docs.astral.sh/ruff/rules/)
- [GitLab — unit test reports](https://docs.gitlab.com/ci/testing/unit_test_reports/)
- [GitLab — coverage visualization](https://docs.gitlab.com/ci/testing/code_coverage/coverage_visualization/)
- [Checkmake](https://github.com/checkmake/checkmake)
- [ShellCheck](https://github.com/koalaman/shellcheck)
- [Remake](https://github.com/Trepan-Debuggers/remake)
- [AIDD](https://github.com/ai-driven-dev/framework)
