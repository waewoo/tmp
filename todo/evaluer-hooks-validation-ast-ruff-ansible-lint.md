# Évaluer les hooks de validation AST, Ruff et Ansible Lint avec AIDD

- Statut : à faire
- Priorité : moyenne
- Créée le : 2026-11-30
- Échéance : à définir

## Objectif

Définir une boucle courte de contrôle du code assisté par IA, complémentaire des contrats d'artefacts AIDD et de la CI finale. Détecter rapidement les violations de règles d'architecture (AST), les défauts Python (Ruff) et Ansible, sans ralentir chaque interaction ni permettre au modèle de contourner un contrôle. Qualifier la pertinence des moments PreToolUse/PostToolUse/Stop et d'un contrôle explicite en fin d'étape.

## Travaux à réaliser

- [ ] Inventorier les linters et règles déjà disponibles dans le socle, les configurations et les cibles CI ; éviter les duplications.
- [ ] Qualifier les hooks Kilo avec la tâche tester-hooks-kilo-llm-internes.md.
- [ ] Concevoir des commandes communes locales/CI et des fixtures représentatives (Airflow Python, Ansible, éventuellement Terraform).
- [ ] Prototyper un hook ciblé, comparer déclenchements et coûts, qualifier les erreurs et la boucle de correction.
- [ ] Proposer une politique de déclenchement, des budgets et une intégration CI, sans déployer en production.

## Détails techniques

### Contexte et prérequis

AIDD v5.15.0 (PR #1378, #1402) relaie les événements Kilo et les constats au modèle ; ses contrats #1149 contrôlent principalement les artefacts AIDD, pas la qualité du code applicatif. Cartulary est une source de règles ; les contrôles AST/linters peuvent appliquer des règles vérifiables. PreToolUse peut refuser une écriture reconnue (ex. spec locked), mais il ne faut pas analyser un code futur à partir d'un fragment d'Edit. PostToolUse peut observer les fichiers écrits et enregistrer les chemins ; Stop convient à une validation légère de fin de tour, avec attente documentée maximale de 5 s par passage idle. Il n'est ni une fin de feature ni un gate CI absolu.

### Mise en œuvre

1. Réutiliser les versions et configs CI : pyproject.toml pour Ruff, config ast-grep (si installé), config Ansible Lint et cibles Make existantes. Vérifier les CLI avec --version/--help ; exemples non exécutés :
   - `ruff check path/to/file.py` ; `ruff format --check path/to/file.py` si la politique l'exige. Pas d'auto-fix dans un hook par défaut.
   - `ast-grep scan --rule path/to/rule.yml path/to/file.py` ; valider le nom de commande et les options de la version installée.
   - `ansible-lint path/to/playbook.yml` ; tenir compte des rôles, collections et dépendances autorisées. Ne pas télécharger au milieu d'un hook.
   - `terraform fmt -check -recursive` et `terraform validate` seulement dans un workspace préparé et selon les conventions ; les analyses lourdes restent à l'étape/CI.
2. Créer une règle AST synthétique pour un appel réseau connu au niveau module d'un DAG Airflow (ex. requests.get hors fonction/task), avec cas positif, alias/appel dynamique et cas négatif dans une task. Utiliser les capacités réelles de la grammaire AST pour exprimer le contexte top-level ; ne pas considérer une simple recherche de chaîne comme une preuve. Compléter par test de parsing isolé sans réseau si nécessaire. Pour Ruff, produire une violation délibérée d'une règle activée ; pour Ansible, un playbook violant une règle activée et un valide. Ne jamais exécuter le playbook ni contacter de serveur.
3. Architecture proposée : PostToolUse collecte les chemins écrits via readEvent().files (filtrer le workspace, extensions, exclusions, symlinks) ; Stop déduplique et lance seulement un contrôle rapide sur fichiers concernés avec délai borné. Renvoyer diagnostic chemin/ligne/règle/remédiation par l'interface answer/continueTurn du host adaptée. Aucun texte du modèle interpolé dans une commande shell : argv explicites, chemins validés, exécution locale sans réseau. Les outils lents ou ayant besoin d'un contexte complet sont déclenchés explicitement en fin de phase/feature, puis dans GitLab CI.
4. Tester quatre stratégies : aucun hook (baseline), linter à chaque PostToolUse, collecte PostToolUse + contrôle Stop, contrôle explicite par étape uniquement. Fixer avant mesure un budget indicatif (par exemple 1–2 s pour boucle courte, à arbitrer ; limite host 5 s). Mesurer latence p50/p95, nombre de déclenchements, fichiers analysés, vrais/faux constats, corrections et délais CI. Comparer petits changements et lots de fichiers ; tester en mode headless et interactif.
5. Éviter les boucles : empreinte du diagnostic, limite de reprises et escalade humaine ; ne pas supprimer un diagnostic non corrigé. Définir PASS/FAIL/BLOCKED/SKIPPED : outil absent, timeout, config invalide ou fichier illisible ne sont pas PASS. Le pipeline final rejoue les contrôles sur le commit réel, avec même configuration versionnée, et peut bloquer la MR selon la politique.
6. Définir la source canonique de chaque règle : Cartulary pour le principe et son ID, checker versionné pour l'implémentation, lien stable dans le rapport. Ne pas répliquer des règles dans les prompts, l'AST et la CI sans propriétaire et traçabilité.

### Scénarios de test

| Cas | Attendu |
| --- | --- |
| Python conforme / violation Ruff / violation AST | Diagnostics corrects, aucun faux blocage nominal |
| Appel réseau Airflow top-level vs fonction/alias | Couverture et angles morts explicites |
| Playbook Ansible conforme / invalide | Verdict réel, aucune exécution du playbook |
| Fichier non concerné / suppression / renommage / symlink | Pas de lecture hors scope, comportement sûr |
| Modification par shell vs outil natif | Couverture réelle, aucune garantie de détection exhaustive |
| Lot multi-fichiers / plusieurs tours | Déduplication, délais maîtrisés, pas de boucle |
| Outil absent, timeout, erreur config | BLOCKED ou FAIL explicite ; pas de faux succès |
| Modèle ignore le constat | Escalade, CI reste bloquante |
| Même commit en local et CI | Verdict équivalent ou divergence documentée |

### Limites, risques et alternatives

AST ne voit pas tous les comportements dynamiques. Ruff ne remplace ni les tests ni l'analyse de sécurité ; Ansible Lint dépend des versions/collections. Un hook ne doit pas masquer les violations, éditer les configs de qualité ou remplacer les permissions. Un contrôle lourd à chaque édition pénalise le flux ; préférer un contrôle explicite par phase si la latence ou le contexte de projet l'exige. Le bridge Kilo a des limites de couverture, et le canal person n'est pas affiché. Prévoir rollback par désactivation du plugin de POC uniquement.

## Critères d'acceptation

- [ ] **AC01** — Commandes partagées et fixtures positives/négatives reproductibles.
- [ ] **AC02** — Déclenchement par stratégie démontré ; erreurs et scopes qualifiés.
- [ ] **AC03** — Comparatif mesuré de latence, qualité et rework ; budget validable.
- [ ] **AC04** — Pas de boucle infinie, de fuite ou de faux PASS ; CI reste source de vérité.
- [ ] **AC05** — Proposition de plugin/checkers et matrice des moments de déclenchement avec rollback.

## Livrables attendus

POC de hook et scripts de test, règles AST de démonstration, matrice de déclenchement, rapport de performance, proposition d'intégration Makefile/CI et ADR. Statuts PASS / FAIL / PARTIAL / BLOCKED / NOT RUN.

## Instructions d'exécution

Lire les règles locales et la CI existante ; utiliser une sandbox, des fixtures sans données sensibles et des dépendances autorisées. Aucune publication ou modification des quality gates sans revue. Vérifier les options des outils et les limites host. Ne pas attribuer de résultats à ce plan non exécuté.

## Références publiques

- [Release AIDD](https://github.com/ai-driven-dev/framework/releases/tag/v5.15.0), [Bridge #1378](https://github.com/ai-driven-dev/framework/pull/1378), [Stop #1402](https://github.com/ai-driven-dev/framework/pull/1402), [Contrats #1149](https://github.com/ai-driven-dev/framework/issues/1149), [Architecture](https://github.com/ai-driven-dev/framework/blob/v5.15.0/docs/ARCHITECTURE.md), [Compatibilité](https://github.com/ai-driven-dev/framework/blob/v5.15.0/docs/COMPATIBILITY.md)
- [Ruff](https://docs.astral.sh/ruff/), [ast-grep](https://ast-grep.github.io/), [Ansible Lint](https://ansible.readthedocs.io/projects/lint/), [Terraform validate](https://developer.hashicorp.com/terraform/cli/commands/validate)
