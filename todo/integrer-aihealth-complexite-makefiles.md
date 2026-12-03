# Intégrer aihealth pour contrôler la complexité des Makefiles du framework COE

- Statut : à faire
- Priorité : à définir
- Créée le : 2026-11-30
- Échéance : à définir
- Mise à jour : 2026-11-30 — revue de maturité, audit technique et sécurité

## Objectif

**User story Jira proposée :** En tant que mainteneur d'un framework Dev/DevOps, je souhaite mesurer automatiquement la complexité des Makefiles, en complément des linters existants, afin de conserver des Makefiles simples, maintenables et principalement dédiés à l'orchestration, y compris lorsque le code est produit par des agents IA.

Checkmake et ShellCheck sont déjà utilisés. Ils ne suffisent pas à repérer les macros ou recettes contenant 50 à 100 lignes de logique, les conditions et boucles imbriquées et les responsabilités mal réparties entre Make, Shell et Python. L'objectif est de détecter précisément ces zones, de proposer une externalisation lorsque pertinente, et de prévenir les régressions dans la CI.

Principe architectural : **Thin Makefile — Fat Scripts** (scripts cohérents et eux-mêmes simples et testables). Make conserve les cibles publiques, les prérequis, l'orchestration et les appels vers les scripts. Les traitements complexes, le parsing, les erreurs, les interactions avec des outils et les transformations structurées sont confiés à des scripts Shell ou modules Python testables. Ne pas externaliser mécaniquement des dépendances Make natives ni les déclarations simples.

Périmètre initial : Makefile, makefile, GNUmakefile, *.mk du framework lui-même ; contrôle déterministe local et CI ; règles et seuils ; rapports ; documentation. Hors périmètre : refonte générale du framework, remplacement de Checkmake/ShellCheck, déploiement d'un service MCP, IA obligatoire ou généralisation à tous les dépôts consommateurs. Les refactorings des violations existantes pourront faire l'objet de tickets séparés.

## Travaux à réaliser

- [ ] Créer le ticket Jira interne à partir de cette fiche ; valider le périmètre et les critères.
- [ ] Inventorier les Makefiles et macros réels, la version de Checkmake, sa règle maxbodylength, les contrôles ShellCheck existants et la structure des tâches de qualité.
- [ ] Évaluer en priorité aihealth 0.7.2 au commit audité f12dfdcbd388eec0d9aa413a4f2b8486c748f64b (main, 2026-11-28), ou une version ultérieure après nouvelle revue. La v0.3.1 n'est conservée que comme référence historique.
- [ ] Effectuer les validations de sécurité S01–S09 ci-dessous avant tout traitement de code interne ; préparer une image CLI isolée et préalimentée en parseurs approuvés.
- [ ] Comparer la couverture et le coût de maintenance à un complément léger Tree-sitter/ast-grep ; ne développer une alternative complète qu'en cas de no-go motivé.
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

#### Maturité et revue de code (30 novembre 2026)

Le dépôt aihealth a été créé le 7 novembre 2026, comptait 1 étoile et 1 fork au 30 novembre et est sous licence MIT. Le faible recul et le risque de dépendance à un seul mainteneur restent importants. Les étoiles ne constituent pas une preuve de qualité. Comparaison ponctuelle : Tree-sitter (27 629 étoiles, 2013), ast-grep (16 781, 2022), Checkmake (1 221, 2016), mbake (768, 2025), PMAT (171, 2025), Bashrs (44, 2025), grammaire tree-sitter-grammars/tree-sitter-make (17, 2024). Rumk (1 étoile, août 2026) n'apporte pas de garantie de maturité supérieure. Aucun équivalent mature prêt à l'emploi couvrant tous les besoins n'a été identifié dans cette recherche.

**Référence auditée :** main, SHA f12dfdcbd388eec0d9aa413a4f2b8486c748f64b, version 0.7.2 déclarée dans src/aihealth/__init__.py, commit du 28 novembre. Ce n'est pas une affirmation de disponibilité d'un paquet publié ou d'un tag correspondant. Vérifier la provenance du paquet effectivement retenu.

Résultats de la revue statique :
- Architecture modulaire : engine.py est la façade commune CLI/MCP/dashboard ; séparation métriques, smells, scoring et adaptateurs. Réutilisation des rôles et métriques Tree-sitter ; l'adaptateur Make (286 lignes) exploite deux grammaires Make et Bash.
- make.py extrait les recettes et les macros define, neutralise certaines expansions, reparse les recettes en Bash, reconnaît des templates Make par heuristique et tente de conserver les lignes d'origine. Les hints sont spécialisés (externaliser vers un script, découper les cibles, règles de pattern).
- Tests ciblés : recette de 80 lignes, métriques exactes cyclomatique/cognitive, conditions et boucles, define Shell/Make, duplication, delta, fichiers générés, et régression de performance sur un bloc de 80 000 lignes blanches. Cela ne démontre pas la couverture de toutes les macros internes.
- CI du SHA consultée : jobs Ubuntu Python 3.11/3.12/3.13, macOS Python 3.12, Ruff, Pytest, autoanalyse et installation wheel réussis. Workflows Audit, CodeQL et Scorecard également indiqués success. Ce statut ne certifie pas l'absence de vulnérabilité. Pas de mesure indépendante de coverage ni de suite relancée durant cette revue.
- Le code et la documentation sont substantiels et bien structurés ; les commits et l'audit historique indiquent une assistance IA. La qualité apparente du code est favorable au POC, pas à une homologation immédiate.

**Décision proposée :** POC aihealth en priorité, mode informatif uniquement après validation sécurité ; wrapper de contrôle par unité et de couverture avant blocage. Conserver Checkmake/ShellCheck. Préférer un correctif ciblé ou une contribution upstream si pertinente, voire un fork interne maintenable, plutôt que réécrire immédiatement l'ensemble du moteur. Tree-sitter/ast-grep sont des alternatives de construction, pas des équivalents prêts à l'emploi ; la grammaire Make reste peu adoptée.

### Mise en œuvre

#### 1. Installation et découverte

Exemples CLI issus du README v0.3.1 et des sources 0.7.2, non exécutés ici. Le SHA 0.7.2 audité remplace le tag historique pour le POC. Effectuer l'installation externe seulement sur un environnement autorisé et sur données synthétiques ; dans l'environnement privé, construire ou récupérer un paquet approuvé depuis un dépôt interne, avec version/commit et dépendances verrouillés.

```bash
# Exemple public pour un POC autorisé
uv tool install "git+https://github.com/epatel/ai-health@f12dfdcbd388eec0d9aa413a4f2b8486c748f64b"
aihealth --help
aihealth scan --help
aihealth delta --help
aihealth scan Makefile
aihealth scan Makefile --format json --functions
aihealth scan . --format markdown --max-findings 20
aihealth scan . --report ai-health.html
```

Ne pas installer depuis Internet en CI privée. Ne pas exposer le dashboard ni utiliser MCP/hooks externes pour ce besoin. Le dashboard documenté charge une bibliothèque de graphiques depuis un CDN ; préférer les rapports texte/JSON locaux. Vérifier également l'autonomie du rapport HTML avant usage isolé. Vérifier l'absence d'egress de la CLI en environnement sans réseau et ne jamais envoyer le code ou les rapports vers un tiers.

#### 2. Configuration des seuils

Le fichier .aihealth.toml est lu à la racine du dépôt. Les clés ci-dessous ont été vérifiées dans src/aihealth/config.py au tag v0.3.1 et au SHA 0.7.2. Le déclenchement documenté est strictement supérieur au seuil.

| Métrique | Défaut 0.7.2 | Proposition initiale COE |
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

Dans v0.3.1 les seuils étaient transverses. La version 0.7.2 ajoute les overrides par chemin : privilégier la configuration ci-dessous si le POC retient cette version. Limiter le périmètre du job aux Makefiles et vérifier que la configuration est effectivement appliquée aux scans unitaires et aux deltas. Ne pas durcir involontairement les contrôles Python existants. Vérifier les chemins exclus et les fichiers générés (l'outil peut ignorer les fichiers de plus de 1 Mio par défaut dans les scans de dépôt). Ne pas assimiler absence de résultat à succès.

Exemple TOML valide pour 0.7.2 (clés et mécanisme vérifiés statiquement ; glob et application réelle à tester avec fichiers racine et imbriqués) :

```toml
[[overrides]]
paths = ["Makefile", "**/Makefile", "makefile", "**/makefile", "GNUmakefile", "**/GNUmakefile", "*.mk", "**/*.mk"]
thresholds = { large_method = 25, complex_method = 8, cognitive_complexity = 10, deep_nesting = 2 }
```

L'adaptateur courant reconnaît également BSDmakefile, *.mak et *.make ; décider explicitement de les inclure ou non dans le périmètre COE. Ne pas élargir sans inventaire.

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

Exemple de job à adapter (image et wrapper approuvés, interface illustrative à implémenter ; ne pas exécuter le Makefile candidat ni un wrapper modifié par une MR non fiable) :

```yaml
make-complexity:
  stage: test
  script:
    # Pour une MR non fiable, utiliser le wrapper approuvé hors du checkout
    # et non une cible Make ou un script potentiellement modifié par la MR.
    - /opt/coe/bin/check-make-complexity --repo "$CI_PROJECT_DIR"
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

#### 6. Durcissement et homologation sécurité

Audit statique du même SHA 0.7.2 : pas de mécanisme manifeste d'exfiltration volontaire du code ni d'exécution des recettes dans les composants examinés. Ce n'est pas une preuve d'absence de malveillance. La recherche exhaustive de tous les appels sensibles a atteint une limite d'outillage ; dépendances et binaires natifs non audités intégralement, aucun test réseau/installation exécuté. Ne jamais présenter le package comme certifié.

**SEC-P1 — Supply chain des parseurs natifs.** Le moteur appelle get_parser via tree-sitter-language-pack (>=1.25,<1.26), qui documente la possibilité de télécharger des bibliothèques de grammaire à la demande. Vérifier le comportement exact de la version résolue, le mécanisme de cache, les URL, la validation d'intégrité et les dépendances natives. Ne pas considérer le wheel seul comme preuve d'autonomie. Précharger les parseurs nécessaires Make et Bash (et toute autre grammaire effectivement initialisée), vérifier les empreintes des binaires, tester sans réseau. Aucun téléchargement dynamique pendant un scan de code interne. Si impossible, no-go ou distribution interne/fork avec parseurs embarqués approuvés.

**SEC-P1 — Chaîne d'installation.** Verrouiller le SHA, les wheels Python et leurs dépendances transitives avec hashes, ainsi que l'image par digest et les bibliothèques natives. Préparer les artefacts en environnement d'acquisition distinct sans code interne ni secrets ; les importer dans le référentiel interne approuvé. Produire SBOM, analyse SCA/CVE (incluant composants natifs), revue de licence et analyse statique selon les standards internes. Les plages de versions de pyproject.toml et pip-audit upstream ne suffisent pas. Pas de pip/uv depuis Internet en CI. Exemple de principe (fichier lock et wheelhouse à construire et approuver) :

```bash
python -m pip install --no-index --find-links /approved/wheelhouse \
  --require-hashes -r /approved/requirements.lock
```

**SEC-P1 — Dashboard.** Aucun contrôle d'authentification ; défaut loopback, protections TrustedHost, origine et anti-framing, mais exposition possible par publication/port forwarding. Le CDN ECharts 5.5.1 est externe malgré SRI : connexion réseau et JavaScript tiers. Interdire serve et publication de ports pour le POC, y compris via proxy code-server. Le générateur HTML statique report_doc.py est décrit comme sans scripts externes ; vérifier le fichier réellement généré. Préférer JSON local. Les rapports et la base SQLite peuvent contenir noms de fichiers, symboles, commits et informations techniques ; ne pas diffuser en dehors du périmètre autorisé. Ne pas activer --save par défaut.

**SEC-P1 — MCP/hooks agents.** Le serveur stdio ne transmet pas directement à un LLM, mais ses fonctions score_file/preview_change acceptent des chemins absolus, et scan_project un répertoire arbitraire. Elles peuvent lire des fichiers hors projet avec les permissions du processus ; les résultats vont au client agent et peuvent rejoindre le contexte du modèle. Les hooks renvoient des diagnostics au contexte Claude et sont fail-open. Ne pas enregistrer le MCP ni les hooks natifs ; si intégration AIDD ultérieure, lancer uniquement la CLI contrôlée et filtrer les diagnostics, avec approbation séparée.

**SEC-P2 — Git et accès fichiers.** gitutil.py appelle Git avec des listes d'arguments, désactive core.fsmonitor, valide les révisions, utilise --end-of-options et --no-ext-diff. Les scans de dépôt et delta contrôlent les symlinks hors racine. Le scan d'un fichier explicitement fourni n'a pas cette frontière ; valider les chemins dans le wrapper. Il reste des effets de bord possibles de Git/configuration (p. ex. filtres, partial clone, binaires sur PATH) et des races de symlinks. Préférer un snapshot immuable des fichiers Make autorisés hors .git pour le scan simple ; si delta nécessaire, utiliser un dépôt de confiance, Git/configuration contrôlés et egress bloqué. N'exécuter ni make -n ni make sur des entrées non fiables pour analyser leur syntaxe.

**SEC-P2 — Surface de dépendances et disponibilité.** MCP, FastAPI, Uvicorn, Jinja2 sont des dépendances obligatoires du package alors que le POC CLI n'en a pas besoin. Envisager de les rendre optionnelles upstream ou dans une distribution interne si nécessaire. Définir limites CPU/mémoire/temps/taille ; tester les entrées volumineuses et les erreurs du parseur. Le scan unitaire n'impose pas nécessairement les mêmes limites que le scan global ; contrôler dans le wrapper.

**Architecture d'exécution cible :** référentiel interne -> image OCI approuvée par digest (wheelhouse, parseurs préinstallés, wrapper hors dépôt analysé) -> conteneur/job isolé non-root sans egress -> rapport JSON interne. Code monté en lecture seule, seul dossier de rapports/temp autorisé en écriture ; pas de socket Docker, montages HOME/SSH, secrets Vault, tokens ou service account inutiles ; capabilities minimales, no-new-privileges et politique d'isolation selon plateforme. Runner/agent de collecte des artefacts séparé si nécessaire : ne pas confondre réseau requis pour orchestration CI avec réseau du processus d'analyse. Examiner les logs et limiter rétention/accès aux artefacts.

Exemple de lancement à adapter à une image OCI déjà approuvée, avec répertoires précréés et permissions adaptées ; non exécuté :

```bash
docker run --rm --network none --read-only --cap-drop ALL \
  --security-opt no-new-privileges --user 10001:10001 \
  --memory 512m --cpus 1 --pids-limit 64 --tmpfs /tmp:rw,nosuid,nodev,size=64m \
  --mount type=bind,src="$PWD/fixtures",dst=/input,readonly \
  --mount type=bind,src="$PWD/reports",dst=/reports \
  APPROVED_IMAGE@sha256:APPROVED_DIGEST \
  /opt/coe/bin/check-make-complexity --repo /input --output /reports
```

Adapter les limites après mesure. Ne pas interpréter le placeholder de digest comme une valeur réelle. Préinstaller et localiser le cache parseur dans un emplacement approuvé compatible avec l'image read-only. Ne jamais monter de vrais secrets pour les tests.

**Éléments rassurants, pas des garanties :** SECURITY.md, GitHub Actions épinglées par SHA, pip-audit quotidien, CodeQL, Scorecard, protections Git précitées, limites de taille et protection de certains blocages Zsh. AUDIT-REPORT.md (7 novembre, ancien SHA 10a08ab, Claude Code Opus 5.5) recense 25 problèmes déclarés corrigés ou couverts, dont injection d'options Git, fsmonitor, CSRF/DNS rebinding et SRI. Plusieurs correctifs sont visibles au SHA actuel. Audit non indépendant, historique ; ne pas extrapoler ses résultats ni son coverage à 0.7.2.

### Limites, risques et alternatives

- La documentation et la configuration ont été vérifiées, mais aucun scan réel ou test de performance du framework n'a été exécuté. La couverture des macros 50–100 lignes est à démontrer expérimentalement.
- GNU Make est dynamique : eval, call, includes conditionnels, expansions imbriquées, .ONESHELL, .RECIPEPREFIX, recettes multilignes, heredocs, $$ et $(shell ...) peuvent limiter la précision d'un analyseur statique. Mesurer la couverture et signaler les erreurs ; éviter d'évaluer/exécuter les macros pour les analyser.
- Les métriques ne sont pas équivalentes à celles de SonarQube sur Python ; les seuils sont une politique interne, pas une norme.
- Le score agrégé, les recommandations et les seuils peuvent changer entre versions ; verrouiller version/config et recalibrer lors d'une mise à jour.
- Alternative si couverture insuffisante : petit analyseur Python basé sur [tree-sitter-make](https://github.com/alemuller/tree-sitter-make), avec AST, comptage des lignes utiles, profondeur des fonctions et extraction prudente des recettes ; fixtures et diagnostics des nœuds non reconnus. Ne pas créer un parseur regex complet de GNU Make. Évaluer [ast-grep](https://ast-grep.github.io/advanced/custom-language.html) avec une grammaire compatible si les règles sont essentiellement structurelles.
- Conserver Checkmake et ShellCheck. [makefile2graph](https://github.com/lindenb/makefile2graph) est une aide à la cartographie, pas un substitut à la mesure de complexité ; attention aux effets de l'invocation de Make sur des sources non fiables.
- Rollback : désactiver le nouveau job/gate ou revenir à la version approuvée précédente, sans supprimer les linters existants ni modifier les cibles publiques.

#### Risques de fiabilité spécifiques identifiés au SHA 0.7.2

- **P1 : parsing silencieusement incomplet.** make.py L187–191 met reports_parse_errors=False ; base.py L428–437 force alors module.error_count à zéro. Le test test_grammar_gaps_are_not_reported_as_syntax_errors confirme ce choix. Le corpus déclaré par l'auteur (cards/parser-choice.md L121–131) comporte 2 190 Makefiles recensés, 906 générés exclus, 17,8 % des 1 284 restants présentant des erreurs du parseur, 99,2 % des corps de recette parsés en Bash. Ces chiffres ne sont pas une mesure indépendante ni un taux de couverture du code. Exposer des diagnostics de récupération/erreurs Make et Bash distincts des erreurs de syntaxe GNU Make ; comptabiliser les unités attendues. Avant blocage, un fichier partiellement analysé doit être identifié et traité (PARTIAL/BLOCKED ou exception revue). Le JSON parse_errors seul est insuffisant.
- **P1 : perte possible de complexité des fonctions Make dans les recettes et macros Shell.** _neutralise (make.py L75–106) substitue les expansions $(...) et ${...} par MAKEVAR, notamment les if/foreach imbriqués. Le corps Bash est ensuite utilisé pour les métriques ; les branchements Make neutralisés peuvent être perdus. Tester précisément les recettes, affectations et define hybrides ; distinguer la complexité Make de Bash et éviter le double comptage. Tester aussi les expansions sur plusieurs lignes (risque de décalage des positions) et la classification heuristique des define. Il s'agit de risques issus du code, pas de régressions reproduites ici.
- **P1 : faux succès de gate.** scoring.py L125–129 pondère les scores par LOC ; cli.py L61 utilise (result.score or 10.0), donc un scan vide peut passer. Contrôler les findings et functions du JSON (option --functions vérifiée), l'inventaire et la couverture par unité. Une analyse vide ou incomplète inattendue ne doit jamais passer. Seuil global uniquement informatif.
- **P2 : dépendances obligatoires non nécessaires**, voir section sécurité. Le moteur commun est solide dans sa conception mais le modèle de scores reste heuristique.
- **Choix de maintenance :** si les trois P1 ne sont pas maîtrisés, ne pas activer de gate bloquant. Tester un complément limité Tree-sitter/ast-grep ou proposer les corrections upstream après reproduction ; si le coût dépasse les bénéfices, no-go. Aucun engagement de contribution externe.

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

Tests supplémentaires issus des audits (tous NOT RUN) :

| ID | Fixture / action | Attendu |
|---|---|---|
| T15 | GNU Make valide mal reconnu (substitution avec =, nom dynamique), recette Bash partiellement parsée | Erreurs/zone non analysée visibles via diagnostic complémentaire ; pas de faux PASS |
| T16 | $(if)/$(foreach) imbriqués dans une recette et un define Shell, expansions multilignes | Mesures Make/Bash et localisation contrôlées ; écart documenté et corrigé ou couvert |
| T17 | Projet vide, fichier exclu/invalide, macro 100 lignes dans projet sain | Inventaire et contrôle unitaire bloquent les faux succès, même si score global élevé |
| T18 | Overrides 0.7.2 racine, sous-dossier, *.mk et Python | Seuils spécifiques Make appliqués, autres langages inchangés |

| ID | Validation sécurité sur données synthétiques | Preuve / attendu |
|---|---|---|
| S01 | Installer depuis wheelhouse interne, vérifier hashes, provenance et SBOM | Dépendances natives et Python inventoriées, analyse SCA et approbation ; aucun téléchargement inattendu |
| S02 | Cache neuf puis préalimenté ; CLI Make/Bash sans réseau | Caractériser le premier chargement, réussir avec parseurs approuvés préinstallés ; aucune tentative réseau inattendue |
| S03 | Observer connect/socket, execve et accès fichiers avec strace ou outil équivalent autorisé ; capture réseau/DNS dans environnement de test contrôlé | Aucun transfert de code ni connexion externe pendant le scan ; liste des processus et chemins justifiés. Egress interdit en exécution cible |
| S04 | Makefile synthétique avec recette et expansion $(shell ...) qui créeraient un fichier témoin inoffensif si exécutées | Aucun témoin créé ; aucun lancement de Make ou Shell de la source |
| S05 | Symlinks hors racine, chemins absolus, fichier volumineux et source non lisible | Wrapper rejette/rapporte les accès hors périmètre et erreurs ; pas de faux succès |
| S06 | Rapport JSON/HTML statique avec données sentinelles fictives, analyse des artefacts | Aucun secret réel, champs limités au besoin, pas de script/ressource externe dans HTML ; accès et rétention contrôlés |
| S07 | Conteneur non-root, code read-only, absence de secrets et réseau, entrée malformée/volumineuse | Isolation et limites efficaces ; échec explicite sans impact sur le runner |
| S08 | Vérifier que ni dashboard, ni MCP, ni hooks natifs ne sont lancés ; aucun port publié | Configuration et inventaire processus/ports conformes |
| S09 | Revue des appels sensibles dans tout le code restant, Git/configuration et dépendances ; image/paquet final inspectés | Revue complémentaire documentée, écarts résolus ou acceptés explicitement par la sécurité |

Utiliser des témoins fictifs, jamais de données sensibles réelles. Un test réseau sans egress seul ne prouve pas l'absence de tentatives de connexion : combiner observation et isolation. Aucun résultat de ces tests n'est revendiqué à ce stade.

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

- [ ] **AC09 — Homologation préalable.** S01–S09 exécutés, provenance et SBOM approuvées, image isolée sans egress, parseurs préalimentés, aucun code source exécuté, aucun dashboard/MCP/hook activé. Preuve : rapport de sécurité et décision explicite avant code interne.
- [ ] **AC10 — Couverture et absence de faux succès.** T15–T18 exécutés ; erreurs Make/Bash et unités manquantes visibles, seuils individuels effectifs, aucune analyse vide/incomplète inattendue considérée PASS. Preuve : fixtures et rapports ; rester informatif/no-go tant que ces exigences ne sont pas satisfaites.

## Livrables attendus

- Ticket Jira interne (user story et critères ci-dessus).
- Rapport POC comparatif avec fixtures, preuves, version/commit, seuils et décision go/no-go.
- Configuration .aihealth.toml ou configuration ciblée équivalente, dépendance verrouillée, commande Make et wrapper si justifié.
- Job CI, rapports JSON et documentation d'utilisation locale/CI.
- Tests de fixtures et de contrat, exemple avant/après et liste priorisée de refactorings à traiter séparément.
- Proposition de règle d'architecture interne Thin Makefile — Fat Scripts et politique d'exception.
- Dossier d'homologation : revue statique complémentaire, SBOM, lock et hashes, provenance des parseurs, image par digest, preuves S01–S09 et décision d'adoption/rollback.

## Instructions d'exécution

Lire les AGENTS.md, règles du dépôt, conventions de contribution, mécanismes d'installation et workflow AIDD si applicable. Inspecter le vrai framework avant de choisir les chemins et d'écrire le wrapper. Vérifier les versions/options au moment du POC. Travailler dans un environnement temporaire ou une branche interne autorisée. Commencer par des fixtures synthétiques, puis le code interne dans son périmètre approuvé. Ne pas publier de données internes, rapports, configuration ou secrets dans ce dépôt public. Ne pas désactiver les contrôles existants et ne pas refactorer massivement sans validation.

Les vérifications réalisées lors de la rédaction et de la mise à jour sont la lecture de sources v0.3.1, la revue ciblée du SHA 0.7.2, les métadonnées GitHub et résultats CI upstream, la revue sécurité ciblée et l'identification du problème Checkmake #269. Aucun test local du package, des binaires natifs ou du framework, aucune capture réseau ni revue exhaustive des dépendances n'ont été effectués. Tous les scénarios T01–T18 et S01–S09 sont NOT RUN. Exécuter S01–S09 sur fixtures avant tout code interne. Les appréciations qualitatives ne sont ni une certification ni une homologation. Distinguer les hypothèses, les capacités documentées et les résultats effectivement observés. Livrer d'abord le diagnostic puis proposer l'activation du gate bloquant pour revue.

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

### Sources des audits de maturité, code et sécurité (30 novembre 2026)

- [Commit audité 0.7.2](https://github.com/epatel/ai-health/commit/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b)
- [Architecture](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/cards/architecture.md), [engine](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/src/aihealth/engine.py), [metrics](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/src/aihealth/metrics.py), [tests Make](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/tests/test_make.py)
- [Adaptateur Make et neutralisation](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/src/aihealth/lang/make.py#L75-L106), [masquage des erreurs](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/src/aihealth/lang/make.py#L187-L191), [base](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/src/aihealth/lang/base.py#L428-L437), [corpus Make](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/cards/parser-choice.md#L102-L131)
- [Score agrégé](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/src/aihealth/scoring.py#L125-L129), [gate CLI](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/src/aihealth/cli.py#L47-L62), [configuration overrides](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/src/aihealth/config.py#L38-L41)
- [CI du SHA](https://github.com/epatel/ai-health/actions/runs/46193160755), [CodeQL](https://github.com/epatel/ai-health/actions/runs/46193160804), [Audit](https://github.com/epatel/ai-health/actions/runs/46269587757), [Scorecard](https://github.com/epatel/ai-health/actions/runs/46193160793)
- [Dépendances](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/pyproject.toml#L18-L29), [Tree-sitter Language Pack](https://github.com/xberg-io/tree-sitter-language-pack) (vérifier le mécanisme de téléchargement pour la version résolue), [Tree-sitter](https://github.com/tree-sitter/tree-sitter), [grammaire Make](https://github.com/tree-sitter-grammars/tree-sitter-make), [ast-grep](https://github.com/ast-grep/ast-grep)
- [Politique de sécurité](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/SECURITY.md), [audit historique](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/AUDIT-REPORT.md), [Git](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/src/aihealth/gitutil.py), [MCP](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/src/aihealth/mcp_server.py#L50-L143), [hooks](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/src/aihealth/hooks.py), [dashboard](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/src/aihealth/web/app.py#L63-L158), [CDN](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/src/aihealth/web/templates/base.html#L8-L10), [rapport statique](https://github.com/epatel/ai-health/blob/f12dfdcbd388eec0d9aa413a4f2b8486c748f64b/src/aihealth/report_doc.py)
- [Rumk](https://github.com/rvben/rumk), [mbake](https://github.com/EbodShojaei/bake), [PMAT](https://github.com/paiml/paiml-mcp-agent-toolkit), [Bashrs](https://github.com/paiml/bashrs)
