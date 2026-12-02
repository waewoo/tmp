# Intégrer Diagram Design dans le framework COE et Kilo Code

- Statut : à faire
- Priorité : à définir
- Créée le : 2026-12-02
- Échéance : à définir

## Objectif

**User story proposée :** En tant que développeur utilisant le socle Dev/DevOps partagé et un agent IA dans VS Code, je souhaite disposer d'un skill Diagram Design installé et maintenu par le framework, afin de générer facilement de petits schémas professionnels, lisibles et homogènes, à partir de descriptions, de code ou de diagrammes existants, avec des exports HTML, SVG et PNG utilisables dans la documentation et les présentations.

L'objectif est une intégration réelle et testée, non une simple procédure manuelle. Réutiliser la connaissance déjà acquise par l'agent interne sur le framework et les conventions du dépôt. Le point d'entrée utilisateur souhaité est `make diagram-design-install` (nom à aligner sur les conventions réelles), éventuellement intégré au setup existant selon les règles de sélection des outils et skills. Conserver Mermaid et les autres solutions déjà en place : Diagram Design est une option complémentaire orientée qualité graphique, pas une migration obligatoire.

Cette tâche complète [les présentations HTML](mettre-en-place-presentations-html-confluence.md), [les clones/worktrees](valider-makefile-coe-clones-worktrees.md) et [les Makefiles fins et testables](refactorer-makefiles-coe-en-python.md). Aucune publication vers un service externe, généralisation aux équipes ou modification des dépôts consommateurs sans validation. Ce handoff est volontairement générique : le dépôt qui l'héberge est public.

## Travaux à réaliser

- [ ] Lire les règles et la documentation locales (AGENTS.md, AIDD, Cartulary si utilisé, ADR, conventions Python/Makefile/CI, gestion des dépendances et installation des skills). Examiner les implémentations existantes et les réutiliser plutôt que créer une seconde chaîne.
- [ ] Qualifier le dépôt officiel Diagram Design, choisir une version/commit immuable approuvé, vérifier licence et dépendances, effectuer une revue sécurité du skill et de ses scripts avant de l'activer.
- [ ] Installer le skill complet dans une sandbox projet avec une version représentative de Kilo Code ; confirmer sa découverte et sa réelle invocation avec le modèle interne.
- [ ] Tester le parcours minimal HTML/SVG sans npm obligatoire ; qualifier Python, Playwright et Chromium pour les exports PNG/PDF et la validation visuelle, via les mécanismes de dépendances approuvés.
- [ ] Industrialiser l'installation via une cible Makefile fine `diagram-design-install` et les mécanismes existants de gestion des outils/skills ; implémenter une vérification lecture seule, l'idempotence, la gestion d'erreur et le rollback.
- [ ] Définir une charte graphique sobre et locale, un prompt d'exemple et, uniquement si nécessaire, un skill d'orchestration léger qui réutilise le skill amont.
- [ ] Générer des exemples architecture, workflow et import Mermaid ; appliquer les vérifications disponibles, contrôler la fidélité sémantique et le rendu graphique.
- [ ] Ajouter tests unitaires, intégration et E2E des cibles Make et de la découverte du skill ; intégrer les contrôles déterministes à la CI selon les standards existants.
- [ ] Documenter installation, utilisation, mise à niveau, désinstallation, limites et résultats ; proposer une MR interne et un plan d'adoption soumis à revue.

## Détails techniques

### Contexte et prérequis

Informations publiques revérifiées le 2026-12-02 : le dépôt officiel est `cathrynlavery/diagram-design`, sous licence MIT (vérifier aussi les licences tierces à la version retenue). Le README annonce 54 types de diagrammes à cette date. Le format principal est un fichier HTML avec SVG inline, généré par le LLM à partir de consignes, références et templates. Il ne s'agit pas d'un moteur de placement déterministe comme Mermaid, ni d'une extension VS Code, ni d'un package Python applicatif à installer obligatoirement, ni d'un serveur MCP requis. Le skill est un ensemble de fichiers Agent Skills ; ses scripts auxiliaires valident, importent et exportent les résultats.

| Composant | Rôle | Nécessité |
| --- | --- | --- |
| Agent Skills / SKILL.md | Instructions et routage des références graphiques | Obligatoire |
| Kilo Code et LLM autorisé | Génération du HTML/SVG et corrections | Obligatoire pour la génération assistée |
| Git ou artefact interne vérifié | Distribution de la version figée du skill | Une des deux méthodes |
| Node.js/npm, CLI skills | Installation alternative et interactive | Facultatif ; pas de dépendance de rendu |
| Python | Scripts d'import, contrôle et export | Recommandé, requis selon le parcours |
| Python Playwright + Chromium | Rendu PNG/PDF, vérifications visuelles selon scripts | Facultatif pour le HTML/SVG simple, requis pour le parcours navigateur |
| Mermaid | Source éventuelle de diagrammes à redessiner | Facultatif |
| MCP | Interface supplémentaire pour check/render/export | Hors périmètre initial |

Vérifier la compatibilité des versions réelles de Git, Make, Python, Kilo et du modèle ; identifier le runtime VS Code local ou distant (le skill doit être installé là où tourne l'agent), les chemins du framework et du dépôt consommateur, le venv existant, les registres et miroirs approuvés, les règles de proxy/TLS et la disponibilité du navigateur en CI. Ne pas imposer Node ou un nouveau venv si le mécanisme existant suffit. Ne pas introduire de répertoire .claude ou d'installation globale implicite.

### Mise en œuvre

#### 1. Examiner et figer la distribution

Le chemin canonique amont est `skills/diagram-design/`, et non la racine du dépôt. Copier le répertoire complet, en conservant ses fichiers auxiliaires, par exemple :

```text
skills/diagram-design/
  SKILL.md
  references/
  assets/
  scripts/
```

Selon la documentation Kilo Code, `.agents/skills/diagram-design/SKILL.md` est un emplacement projet interopérable, et `.kilo/skills/` est également un emplacement natif. Vérifier la configuration et la version réellement déployée, notamment permissions de skills et éventuelle désactivation de la découverte externe. Choisir un seul emplacement canonique conforme au framework. Le global `~/.agents/skills/` n'est qu'une option explicite ; ne pas créer de doublons, ne pas écraser les skills AIDD ni les fichiers utilisateur.

Installation manuelle de référence (exemple à exécuter uniquement dans une sandbox autorisée, après choix et audit d'un SHA) :

```bash
# Remplacer les placeholders par des valeurs approuvées.
git clone --no-checkout <URL_MIROIR_APPROUVE> <CHECKOUT_TEMPORAIRE>
git -C <CHECKOUT_TEMPORAIRE> checkout --detach <SHA_APPROUVE>
git -C <CHECKOUT_TEMPORAIRE> rev-parse HEAD
# Vérifier le SHA, les licences et le contenu avant copie.
mkdir -p .agents/skills
# Exemple sur destination neuve ; ne pas écraser une installation existante.
cp -R <CHECKOUT_TEMPORAIRE>/skills/diagram-design .agents/skills/
test -f .agents/skills/diagram-design/SKILL.md
```

Le dépôt amont est https://github.com/cathrynlavery/diagram-design.git. Utiliser de préférence une source déjà approuvée et versionnée dans la chaîne de distribution du framework (artefact, miroir, submodule ou autre mécanisme existant). Le checkout sur main ou un téléchargement latest à chaque make n'est pas acceptable. Une copie est plus robuste pour les worktrees et environnements isolés ; un lien relatif vers une source versionnée peut être acceptable si les conventions existantes et les tests le permettent. Ne pas introduire de nouveau cache distant. Préserver les notices de licence.

Alternative documentaire pour un POC connecté et autorisé :

```bash
npx skills add cathrynlavery/diagram-design --list
npx skills add cathrynlavery/diagram-design --skill diagram-design -a kilo
```

Le CLI skills supporte le sélecteur d'agent kilo selon sa documentation. Vérifier `--help`, les options de copie, la destination et le pin réellement supportés par la version choisie. Ces commandes publiques non figées servent à expliquer le mécanisme, pas de recette de production. Si cette méthode est retenue, verrouiller aussi le CLI npm, le registry et le commit du contenu ; ne pas activer d'auto-update. Les commandes de plugin/slash spécifiques à Claude ne sont pas un contrat Kilo.

#### 2. Dépendances d'exécution et vérification initiale

Dans l'environnement Python déjà utilisé par le framework, installer Playwright uniquement si le parcours navigateur est retenu. Exemple documentaire (non exécuté ici, remplacer la version par le pin du lock approuvé) :

```bash
python --version
python -m pip install "playwright==<VERSION_APPROUVEE>"
python -m playwright install chromium
```

En entreprise, préférer le gestionnaire de dépendances et le lock existants et un binaire Chromium approuvé (installation de navigateur séparée et explicite si nécessaire). La commande playwright install peut télécharger des binaires ; prévoir miroir/artefact autorisé, dépendances OS du runner et isolation. Ne pas utiliser sudo, contourner TLS ou télécharger automatiquement depuis Internet pendant make check ou en CI privée. Tester le mode HTML seul et le SVG avec polices locales même si Chromium est indisponible ; remonter clairement le blocage PNG/PDF au lieu de déclarer un succès.

Lire `references/doctor.md` et demander à Kilo « run diagram-design doctor » si le skill le permet. Le doctor ne doit pas installer de paquets. Une nouvelle session Kilo doit réellement charger le skill et utiliser ses références, pas seulement confirmer que le fichier est présent. Vérifier le frontmatter name/description, les droits et la résolution du chemin des scripts.

#### 3. Intégration Makefile conforme au framework

**Consigne prioritaire :** lire et comprendre les Makefiles, includes, macros, CLI, scripts, manifestes, configuration et tests existants avant de coder. Utiliser la connaissance locale déjà disponible sur les normes du framework, les noms de cibles, le bootstrap, la gestion des pins, les logs, les erreurs, le code Python, les Quality Gates et le workflow AIDD. Si les exemples ci-dessous diffèrent de l'architecture réelle, adapter les exemples, pas le framework. Documenter les écarts et conserver les contrats publics des cibles existantes.

Interface proposée :

| Cible indicative | Comportement |
| --- | --- |
| make diagram-design-install | Installation explicite, versionnée, projet, idempotente ; ne remplace que les artefacts dont le framework est propriétaire |
| make diagram-design-check | Contrôle lecture seule : pin, intégrité, structure, dépendances requises ; diagnostic et code non nul si KO |
| make diagram-design-update | Optionnel ; mise à jour explicitement approuvée vers un nouveau pin, avec revue sécurité et tests |
| make diagram-design-clean | Optionnel ; retrait limité aux fichiers gérés, selon le contrat clean existant |
| make diagrams-check | Optionnel ; contrôles déterministes sur les diagrammes existants, sans appel LLM ni installation |
| make diagrams-export | Optionnel ; exports depuis des HTML existants, sans génération IA, dépendances explicites |

Ne pas multiplier les cibles si une interface générique de gestion des skills existe déjà. Étudier l'intégration à la cible setup/full-setup existante : seulement selon la politique d'activation, avec vérification explicite et sans effets de bord globaux. Le check de l'installation ne peut pas à lui seul prouver l'invocation Kilo, qui relève d'un E2E distinct. Aucun appel LLM automatique dans make install, check ou dans une CI déterministe.

Exemple de Makefile fin (contrat illustratif non testé ; COE_PYTHON, COE_ROOT, PROJECT_ROOT et le module CLI sont des noms indicatifs, à remplacer par les mécanismes réels) :

```makefile
.PHONY: diagram-design-install diagram-design-check

diagram-design-install:
	$(COE_PYTHON) -m coe.cli skills install --name diagram-design --project-root "$(PROJECT_ROOT)"

diagram-design-check:
	$(COE_PYTHON) -m coe.cli skills check --name diagram-design --project-root "$(PROJECT_ROOT)"
```

La commande Python doit être résolue via le bootstrap approuvé du framework ; si le package n'est pas importable directement depuis le projet consommateur, réutiliser le lanceur existant basé sur la racine du framework. Ne pas créer un module coe.cli parallèle si un registre ou une CLI existent. Le pin doit provenir d'une seule source de vérité dans la configuration partagée, pas être dupliqué dans Make, Python et docs. Un paramètre de version explicite peut être supporté uniquement selon les conventions et la politique d'approbation des versions. Distinguer racine framework et racine projet ; la racine projet doit être le worktree consommateur, pas celle du submodule.

Contrat de la fonction d'installation (à implémenter dans la couche appropriée, pas dans une macro Make de 100 lignes) :

1. Résoudre le manifeste du skill : source approuvée, version/SHA, destination, intégrité et prérequis. Valider chemins, scope et ownership ; refuser symlinks sortants, chemins traversants et collisions non gérées.
2. Si la version et les hashes attendus sont déjà installés, retourner succès sans téléchargement ni réécriture. Sinon, préparer dans un répertoire temporaire sur le même filesystem si nécessaire ; vérifier le contenu avant activation.
3. En cas de changement non géré ou de fichier utilisateur, refuser avec un diagnostic actionnable plutôt que supprimer ou écraser. Préserver les installations AIDD, les autres skills et les configs de l'agent.
4. Activer de manière transactionnelle selon les primitives existantes (lock local si exécutions concurrentes, sauvegarde/rollback en cas d'échec). Enregistrer version, provenance, inventaire et hashes dans le mécanisme de manifestes déjà utilisé. Ne pas laisser un répertoire partiel.
5. Contrôler et afficher le résultat : version attendue/observée, destination, étapes, commande de test. Retourner les codes d'erreur conventionnels du framework ; ne pas afficher de secrets.
6. Tester la réinstallation d'un clone neuf et d'un worktree, la coexistence de versions distinctes, les permissions et le mode hors ligne. Ne pas modifier le HOME, les submodules partagés ni les autres projets.

Externaliser la logique complexe en Python testable (ou mécanisme déjà adopté). Utiliser les fonctions de gestion des chemins, subprocess, exceptions, logs, manifests et tests existantes ; ne pas inventer une seconde infrastructure. Utiliser des arguments subprocess structurés sans shell quand possible. Un test `make -n` ne prouve pas l'absence d'effets de bord : tester aussi l'exécution réelle sur fixture. Appliquer les linters et Quality Gates du dépôt, dont Ruff/mypy/Pytest si déjà retenus.

#### 4. Génération et utilisation du skill

Le README et le cookbook amont décrivent une sélection de type de diagramme, de format, de taille, de niveau de détail et d'audience. Le skill lit ensuite la référence adaptée, construit un HTML/SVG, exécute ses contrôles puis corrige le rendu. Ne pas charger toutes les références d'un coup ; appliquer le routage du SKILL.md pour limiter le contexte. Respecter les demandes de confirmation du skill (type, périmètre, style et simplifications), en cohérence avec le workflow AIDD. Pour un POC déterministe de workflow, spécifier les choix dès le prompt et ne pas modifier silencieusement les règles amont.

Exemple de prompt générique pour Kilo :

```text
Utilise le skill diagram-design installé dans ce projet et les règles locales.
Crée un petit schéma d'architecture de démonstration montrant une API,
un orchestrateur, un moteur de provisioning, un moteur de configuration
et un gestionnaire de secrets. Ne déduis aucun flux qui n'est pas fourni.
Confirme le type, les relations et le niveau de détail ; utilise un style
professionnel, minimaliste, fond clair, typographie locale, couleurs sobres,
flèches orthogonales, libellés lisibles et espace blanc suffisant.
Taille doc-inline, audience engineer, statique. Utilise la charte locale
approuvée, aucune police/CDN/image externe et aucune publication.
Enregistre les sources et exports HTML, SVG et PNG dans le répertoire
documentaire prévu par le dépôt. Exécute les contrôles de conformité et de
géométrie du skill, corrige les erreurs et inspecte le rendu si possible.
Indique les preuves réelles, les limites et toute relation non confirmée.
```

Pour importer Mermaid : donner un fichier .mmd ou un bloc Markdown existant, charger `references/import-mermaid.md`, utiliser l'extracteur `mermaid_extract.py` selon son aide, choisir par exemple detail faithful ou balanced, size doc-inline, audience engineer. L'extracteur prépare une représentation intermédiaire ; l'agent redessine le résultat, ce n'est pas une conversion pixel à pixel. Garder la source Mermaid et un bilan de fidélité (nœuds, arêtes, sens, cardinalités/conditions, éléments fusionnés, omis ou simplifiés). Ne pas perdre les frontières de sécurité ou les branches d'erreur. L'amont fournit aussi des extracteurs draw.io, Excalidraw et PlantUML ; ne pas imposer leur installation supplémentaire si inutile. Examiner le support réel de la syntaxe sur les fixtures retenues.

Pour la charte, lire `references/style-guide.md`, `references/profiles.md`, `references/onboarding.md` et `references/output-spec.md`. Utiliser des tokens fournis localement (couleurs, contraste, typographie, spacing, icônes embarquées). Le cookbook documente un marqueur projet `.diagram-design` contenant `profile: <slug>` (ou `profile: default` après validation), avec profils amont dans `~/.diagram-design/profiles/`. Ne pas imposer cette localisation globale au framework : vérifier comment rendre un profil approuvé reproductible par projet, par exemple distribuer la configuration via le mécanisme existant et utiliser le profil selon le contrat amont. En cas de coexistence de versions ou impossibilité d'isoler le HOME, préférer un wrapper/overlay local validé. Ne jamais modifier automatiquement le style-guide d'un skill tiers partagé ; ne pas aspirer de site externe ni de site interne. Prévoir une charte par défaut approuvée pour éviter un onboarding répétitif.

Un éventuel skill d'orchestration COE doit rester léger : appliquer les règles locales, choisir le format adapté, invoquer diagram-design, imposer l'absence de réseau et de reporting externe, contrôler la fidélité, déclencher les exports demandés. Ne dupliquer ni les 54 types de l'amont, ni sa logique, ni les rules déjà centralisées. Vérifier sa découverte et sa compatibilité AIDD/Cartulary avant d'ajouter un skill supplémentaire.

#### 5. Contrôles et exports

Les scripts suivants sont documentés dans le répertoire installé `scripts/` de l'amont à la date de vérification. Vérifier leur présence et leur interface à la version figée :

| Script | Usage |
| --- | --- |
| self_check.py | Contrôles de conformité du rendu |
| verify_geometry.py | Géométrie, labels et connecteurs |
| mermaid_extract.py, drawio_extract.py, excalidraw_extract.py, plantuml_extract.py | Extraction avant redessin |
| export_svg.py | Extraction/export SVG autonome |
| export_png.py | Rendu PNG via Playwright |
| export_pdf.py | Export PDF via Playwright |
| mcp_server.py | Serveur MCP optionnel, non activé dans le POC |
| report_issue.py | Préparation de rapport amont ; à neutraliser dans le parcours interne |

Exemples dans un projet où le skill est installé (adapter le chemin réel et l'interpréteur) :

```bash
SKILL_DIR=.agents/skills/diagram-design
python "$SKILL_DIR/scripts/self_check.py" docs/diagrams/example.html
python "$SKILL_DIR/scripts/verify_geometry.py" --help
python "$SKILL_DIR/scripts/export_svg.py" --help
python "$SKILL_DIR/scripts/export_png.py" --help
python "$SKILL_DIR/scripts/export_pdf.py" --help
python "$SKILL_DIR/scripts/mermaid_extract.py" --help
```

Lire les aides et `references/export.md` avant d'encapsuler les options ; tester notamment l'option `--system-fonts` si disponible dans le pin retenu. Vérifier que le SVG ne conserve aucune dépendance externe (la procédure amont peut inclure un import de polices). Le SVG exporté vise le diagramme lui-même, pas nécessairement les encadrés HTML périphériques. Vérifier les tailles, le fond transparent/blanc selon destination et la lisibilité à petite échelle ; tester un PNG haute définition pour slides. Les scripts CI amont comme lint-skin.py ou lint-render.py résident à la racine du checkout et ne sont pas nécessairement livrés dans le skill installé : ne pas les référencer comme s'ils l'étaient.

Conserver le fichier source (Mermaid si import, description structurée si génération) et le HTML éditable. Documenter la provenance du rendu, le pin du skill, le profil et les paramètres d'export. Conserver SVG pour documentation et PNG si nécessaire pour Confluence/Slidev ; décider du suivi Git des artefacts selon la politique actuelle. Vérifier les diffs et les usages réels Markdown, slides et Confluence sans effectuer de publication non autorisée. La génération LLM n'est pas déterministe ; la CI doit valider et éventuellement réexporter des sources approuvées sans appeler le modèle. Pour la validation visuelle, inspecter une capture si le modèle sait voir les images, sinon demander une revue humaine ; ne pas prétendre avoir inspecté un PNG sans moyen de le faire.

### Limites, risques et alternatives

- Le skill contient des instructions exécutables par un agent : traiter SKILL.md, références, templates et scripts comme du code tiers potentiellement non fiable. Vérifier licence MIT et notices, provenance du pin, dépendances transitives, téléchargements, subprocess, accès fichiers/environnement, exécution de JS et appels réseau. Ne jamais exécuter les scripts avant revue. L'absence de télémétrie annoncée par PRIVACY.md ne suffit pas à démontrer l'absence de fuite dans l'ensemble de la chaîne.
- Interdire toute remontée externe (issues GitHub, gh, reporting, onboarding de site, analytics, polices Google Fonts, CDN, icônes distantes). Préférer une politique d'outils/permissions et un wrapper local auditables ; si un patch amont est indispensable, le versionner et le réexaminer à chaque mise à jour. Tester réellement en sandbox réseau bloqué, journaliser les tentatives et refuser les ressources externes ; inspecter HTML/SVG/CSS/JS (URL, @import, href, fetch, scripts, images, événements, entités, foreignObject selon politique). Préserver les références SVG internes nécessaires. Le navigateur doit être isolé, sans cookies, secrets ni accès arbitraire au filesystem ; ne pas désactiver son sandbox pour contourner un problème.
- Les contrôles géométriques ne garantissent ni la vérité des relations ni l'esthétique. Tester les cas de labels longs, croisements, contrastes et lisibilité ; faire relire les flux par un humain. Aucun envoi de contenu à un modèle externe non autorisé.
- Alternative simple si seul un rendu Mermaid amélioré est nécessaire : Beautiful Mermaid (https://github.com/lukilabs/beautiful-mermaid), à qualifier séparément pour sa couverture de syntaxe et la reproductibilité SVG. D2 (https://d2lang.com/) ou LikeC4 (https://likec4.dev/) conviennent si une source déclarative et un placement automatique sont prioritaires. Ne pas installer ces outils par défaut dans cette tâche.
- En cas d'échec, garder l'existant intact et revenir au pin précédent via la procédure du framework ; documenter les fichiers gérés et le retrait sûr du skill. Le HTML seul reste utilisable lorsque les exports facultatifs sont bloqués.

### Scénarios de test

| Scénario | Attendu / preuve |
| --- | --- |
| Clone neuf et submodule initialisé/absent | Check non nul et explicite si absent ; setup autorisé rétablit l'état ; inventaire |
| Nouveau worktree | Installation dans le bon worktree, sans modification de l'autre ; hashes et paths |
| Install deux fois + check | Version identique, aucun churn ni téléchargement inutile ; manifestes comparés |
| Deux projets avec pins distincts, skill tiers préexistant | Pas de collision globale ni d'écrasement ; hashes avant/après |
| Source indisponible, SHA/hash incorrect, droits insuffisants, symlink sortant, exécutions concurrentes | Refus explicite ou rollback, aucun état partiel ni écriture hors périmètre |
| Kilo nouvelle session / modèle interne | Skill réellement invoqué ; références et scripts utilisés ; trace locale expurgée |
| Petit schéma architecture et workflow avec erreurs | HTML/SVG valides ; checks ; contrôle de toutes les relations |
| Import Mermaid avec décisions et labels longs | Source conservée, bilan fidélité, rendu lisible, aucun changement de sens |
| PNG/PDF avec et sans navigateur | Export réussi lorsque disponible ; sinon blocage honnête, HTML/SVG restent utilisables |
| Réseau interdit pendant génération et export | Aucun accès externe ni publication ; captures et journaux de test locaux |
| Rendu documentation et slide | Comparaison visuelle au Mermaid de référence, contrôle contraste, rognage, taille et lisibilité |
| Upgrade vers pin approuvé puis rollback | Version restaurée ; autres skills et fichiers utilisateur intacts |

Utiliser des fixtures synthétiques, sans données internes dans ce dépôt public. Tests unitaires de la logique d'installation, tests d'intégration filesystem/Git et E2E des commandes Make ; mocks pour réseau/erreurs et exécution réelle en sandbox pour le nominal. Mesurer aussi le temps de setup et de check et, si possible, la latence/coût en tokens du skill avec le modèle interne ; noter la version du modèle dans le rapport interne. Évaluer la fidélité, la lisibilité et la qualité graphique selon une grille simple (1–5 par axe), comparaison à contenu identique et revue humaine. Ne pas déclarer un résultat sans preuve.

## Critères d'acceptation

- [ ] **AC01 — Architecture conforme aux normes locales.** Le code réutilise les mécanismes existants, les règles AIDD/Cartulary et les conventions Make/Python/CI applicables. Preuve : revue du diff, liens vers règles locales dans le rapport interne et tests.
- [ ] **AC02 — Installation reproductible et maîtrisée.** La cible diagram-design-install ou son équivalent validé installe le skill complet à un pin vérifié dans le bon scope, sans écrasement ni installation globale implicite. Preuve : manifestes, tests clone/worktree et double exécution.
- [ ] **AC03 — Vérification lecture seule.** Le check détecte les absences, incohérences, dépendances requises et collisions sans téléchargement ni modification. Preuve : tests positifs et négatifs avec comparaison des fichiers.
- [ ] **AC04 — Invocation réelle dans Kilo.** Un agent utilise le skill et ses références avec le modèle interne. Preuve : trace de session expurgée et artefacts.
- [ ] **AC05 — Rendu de qualité.** Exemples architecture, workflow et Mermaid redessiné disponibles, vérifications exécutées, bilan de fidélité sans erreur bloquante, validation humaine de la lisibilité. Preuve : sources, HTML, SVG et PNG si parcours navigateur qualifié.
- [ ] **AC06 — Sécurité et confidentialité.** Pin et licences audités, absence de dépendances réseau non approuvées, aucune remontée GitHub ou publication automatique, rollback possible. Preuve : rapport d'audit, tests réseau isolé et échecs/rollback.
- [ ] **AC07 — Maintenabilité.** Makefile fin, logique complexe testable, CI déterministe sans LLM, documentation et tests conformes aux seuils réellement applicables. Preuve : rapports de tests/linters/coverage selon le projet, revue de MR.
- [ ] **AC08 — Adoption documentée.** Procédure d'installation, exemples d'invocation, exports, limites et mise à jour disponibles ; choix de charte et compatibilité avec les usages existants validés. Preuve : documentation interne et décision de pilote.

## Livrables attendus

- Patch interne (cible Make, intégration au gestionnaire de skills, pin et manifeste, éventuel wrapper léger et profil graphique) avec tests, sans copie de secrets ni publication externe.
- Guide utilisateur VS Code/Kilo, guide mainteneur (installation, check, update/rollback, dépendances facultatives, utilisation hors ligne et erreurs), et exemples de prompts.
- Trois démonstrateurs synthétiques avec sources, HTML/SVG/PNG selon disponibilité, résultats des contrôles, bilan de fidélité et comparatif Mermaid.
- Rapport de qualification interne : versions exactes, sécurité/licences, matrice de tests PASS/FAIL/PARTIAL/BLOCKED/NOT RUN, performances, limites, décision sur le déploiement.
- Proposition de MR et de user story Jira interne selon le processus existant ; aucune création de ticket ou publication automatique non autorisée.

## Instructions d'exécution

Tu es l'agent de développement interne connaissant déjà le framework COE. Utilise cette connaissance et les sources de vérité locales : ne redemande pas à l'utilisateur ce que le dépôt, ses règles, ses ADR ou les échanges de travail permettent de déterminer. Commencer par inventorier le mécanisme réel d'installation de skills, les cibles existantes et les contraintes de sécurité ; établir un plan conforme au workflow AIDD/SDLC et faire apparaître les divergences avec ce handoff avant d'implémenter. Les conventions réelles du dépôt priment sur les chemins, noms de modules et exemples proposés, sous réserve de préserver l'objectif et les contraintes de sécurité.

Travailler sur une branche/sandbox autorisée, auditer le pin et les scripts, réaliser le POC minimal, qualifier les exports, puis implémenter l'intégration et les tests. Exécuter les actions locales autorisées plutôt que se limiter à des conseils. Respecter les validations humaines du workflow. Ne pas activer les hooks, plugins, MCP, accès externes, mises à jour automatiques, modifications globales ou publication en dehors du périmètre autorisé. En cas de blocage réseau ou navigateur, poursuivre avec les fixtures et le parcours HTML/SVG local, documenter précisément les étapes non réalisées. Le présent fichier est un handoff : aucun résultat d'installation ni audit de code complet n'est revendiqué ici. Ne publier ni rapports internes, ni configurations privées, ni architecture réelle, ni traces de sessions dans le dépôt public.

## Références publiques

- Dépôt officiel et installation : https://github.com/cathrynlavery/diagram-design
- Skill canonique : https://github.com/cathrynlavery/diagram-design/tree/main/skills/diagram-design
- Cookbook (installation, doctor, profils, import, export, checks) : https://github.com/cathrynlavery/diagram-design/blob/main/docs/cookbook.md
- Confidentialité : https://github.com/cathrynlavery/diagram-design/blob/main/PRIVACY.md
- Sécurité : https://github.com/cathrynlavery/diagram-design/blob/main/SECURITY.md
- Licence et notices : https://github.com/cathrynlavery/diagram-design/blob/main/LICENSE ; https://github.com/cathrynlavery/diagram-design/blob/main/THIRD_PARTY_LICENSES.md
- Changelog : https://github.com/cathrynlavery/diagram-design/blob/main/CHANGELOG.md
- Galerie : https://diagramdesign.dev/
- Kilo Code, Agent Skills : https://kilo.ai/docs/customize/skills
- CLI skills et emplacements agents : https://github.com/vercel-labs/skills ; https://github.com/vercel-labs/skills/blob/main/docs/agents.md
- Standard Agent Skills : https://agentskills.io/
- Playwright Python : https://playwright.dev/python/docs/intro ; https://playwright.dev/python/docs/browsers

Les liens main documentent l'amont consulté le 2026-12-02 ; remplacer par des liens au SHA approuvé dans le rapport de qualification interne. Les snippets ci-dessus sont des exemples non exécutés sur le framework cible.
