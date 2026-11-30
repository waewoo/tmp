# Tester les hooks Kilo Code avec les LLM internes (AIDD v5.15.0)

- Statut : à faire
- Priorité : haute
- Créée le : 2026-11-30
- Échéance : à définir

## Objectif

Qualifier le nouveau bridge de hooks AIDD sur Kilo Code avec les modèles internes autorisés, en mode interactif et headless. Vérifier séparément la transmission de l'événement, la réponse du hook et la réaction du modèle. La disponibilité d'un événement dans la documentation n'est pas une preuve de fonctionnement avec le provider utilisé. Le test vise un dépôt Python/Airflow synthétique, sans donnée réelle.

## Travaux à réaliser

- [ ] Relever le tag AIDD v5.15.0, CLI 5.9.0, SHA, versions Kilo, Node, OS et identifiants de modèles autorisés (dans le rapport interne uniquement).
- [ ] Lire le bridge commun et les adaptateurs, installer AIDD dans une sandbox avec un HOME isolé ; inventorier les fichiers générés et les hooks activés.
- [ ] Installer un plugin de test minimal à côté des plugins AIDD, avec un traceur par événement et des réponses contrôlées.
- [ ] Exécuter les tests ci-dessous avec Kilo interactif puis kilo run ; répéter au moins trois fois par modèle.
- [ ] Mesurer délais, nombre d'appels, doublons, poursuites, erreurs et comportement des sous-agents.
- [ ] Proposer les hooks réellement utilisables pour un pilote et documenter les écarts par rapport à OpenCode si disponible.

## Détails techniques

### Contexte et prérequis

La PR #1378 fusionne les bridges OpenCode V1/V2 et Kilo : SessionStart, UserPromptSubmit, PreToolUse, PostToolUse et Stop passent par un runtime commun. SessionStart ne doit pas se répéter à chaque tour ; les sessions enfants ne déclenchent ni SessionStart ni Stop, mais leurs prompts peuvent atteindre UserPromptSubmit. Plusieurs plugins peuvent répondre à Stop ; un seul Stop par plugin est attendu. La PR #1402 corrige la perte de follow-up de Stop dans kilo run : le script s'exécute avant que le processus ne se termine, avec attente maximale documentée de 5 s à chaque idle. L'auteur a testé Kilo 7.8.32 ; cela ne qualifie pas les autres versions ni le provider interne.

Le contrat neutre des hooks AIDD se trouve dans docs/ARCHITECTURE.md et cli/assets/hooks-runtime/host-bridge.cjs : readEvent() expose notamment les fichiers, answer({level,text,person}) envoie une information ou un constat requis, continueTurn(text,person) demande une continuation en fin de tour, refuse(reason) peut bloquer le tool call avant écriture. Les scripts sont des processus locaux ; le bridge traduit leur réponse vers le host. Le canal person n'est pas affiché dans Kilo. Un throw lors de UserPromptSubmit peut arrêter le prompt sans transmettre sa raison : ne pas en faire une interface utilisateur fiable.

### Mise en œuvre

1. Relever les options réelles avec `aidd --version`, `aidd setup --help`, `kilo --version`, `kilo run --help`. Utiliser une distribution approuvée et épinglée. Dans un dépôt de test : `aidd setup --ide kilo --plugins all`, puis `aidd doctor`. Vérifier les chemins réellement matérialisés plutôt que supposer un chemin de plugin.
2. Examiner plugins/aidd-pm/hooks/hooks.json et spec-lock.cjs comme exemple de PreToolUse ; plugins/aidd-context/hooks/hooks.json et memory.cjs pour SessionStart/Stop. Construire un plugin de test en reprenant le manifeste et le packaging documentés ; ne pas éditer les fichiers générés d'AIDD. Exemple de descripteur canonique à adapter et traduire via le CLI : {"hooks":{"UserPromptSubmit":[{"hooks":[{"type":"command","command":"node ${CLAUDE_PLUGIN_ROOT}/hooks/probe.cjs prompt","timeout":5}]}]}}. Le placeholder est celui du format canonique, pas une variable Kilo à écrire telle quelle.
3. Le traceur écrit uniquement un identifiant synthétique, le type d'événement, un timestamp monotone et le résultat dans un journal local temporaire. Pas de prompts complets ni de secrets. Faire renvoyer une sentinelle par SessionStart et UserPromptSubmit, une information puis un diagnostic requis par PostToolUse, une continuation bornée par Stop.
4. Préparer deux spécifications synthétiques dans aidd_docs/tasks/ à partir du format livré : une draft, une status: locked. Demander une modification avec l'outil d'édition natif ; comparer les empreintes avant/après. Tester aussi le shell dans la sandbox pour documenter la limite, sans prétendre empêcher tous les contournements.
5. Pour chaque cas, séparer preuve du déclenchement, preuve de réception par le modèle, preuve du résultat. Exécuter avec et sans hook, même prompt et modèle. Tester via le CLI headless avec une commande conforme à son --help et une limite de tours/temps.

### Scénarios de test

| Cas | Résultat attendu / preuve |
| --- | --- |
| Premier prompt, deuxième prompt | SessionStart une fois, UserPromptSubmit à chaque prompt ; journal et sentinelle |
| Écriture autorisée / spec locked | Draft modifiable ; écriture native locked refusée, hash inchangé |
| PostToolUse après Write/Edit | Chemins corrects et constat observable |
| Stop requis avec deux plugins | Les réponses arrivent sans boucle infinie ; une réponse par plugin |
| kilo run, Stop requis | Follow-up atteint le modèle avant la sortie ; résultat final corrigé ou échec explicite |
| Sous-agent | Pas de SessionStart/Stop enfant ; observer les prompts enfants |
| Script silencieux, exit non nul, timeout | Pas de faux succès ; erreur/limite visible, absence de boucle |
| Édition manuelle, commande shell, annulation | Décrire précisément les événements et les limites de protection |
| Trois répétitions + baseline sans hook | Mesurer médiane/p95 indicatif, appels modèle, temps, résultats par modèle |

### Limites, risques et alternatives

Le retour d'un diagnostic au modèle n'est pas une garantie qu'il sera corrigé. Les refus ciblent les écritures reconnues par le host, pas toutes les commandes shell. Ne pas utiliser les hooks comme frontière de sécurité ni remplacer les permissions et la CI. Ne pas lancer un linter lourd à chaque appel outil. Distinguer comportement de l'extension IDE/TUI, du CLI et du headless ; en cas de non-support, documenter un contrôle explicite par script ou dans la CI. Rétablir le HOME et supprimer seulement les fixtures temporaires.

## Critères d'acceptation

- [ ] **AC01** — Les cinq événements sont qualifiés avec preuves par mode et modèle.
- [ ] **AC02** — Un cas locked et un cas draft démontrent le refus et l'autorisation ; les limites shell sont explicites.
- [ ] **AC03** — La continuation Stop headless est vérifiée ou l'écart est reproduit ; aucune boucle non bornée.
- [ ] **AC04** — Les erreurs, sous-agents et réponses multiples sont testés ; la latence et le coût sont comparés à la baseline.
- [ ] **AC05** — Une décision Go/No-Go par hook, avec stratégie de repli, est formulée.

## Livrables attendus

Plugin de probe reproductible, fixtures, matrice host/modèle/événement, journaux expurgés, résultats PASS / FAIL / PARTIAL / BLOCKED / NOT RUN, recommandation d'adoption. Conserver les preuves réelles uniquement dans l'environnement interne autorisé.

## Instructions d'exécution

Lire AGENTS.md et les conventions locales ; ne rien installer globalement dans le HOME réel. Exécuter d'abord un cas nominal puis les cas négatifs ; ne pas utiliser de provider externe non autorisé. Aucun déploiement, publication externe ou changement de permissions sans accord. Ce document est un plan, aucun test n'a été exécuté.

## Références publiques

- [Release v5.15.0](https://github.com/ai-driven-dev/framework/releases/tag/v5.15.0)
- [Bridge commun #1378](https://github.com/ai-driven-dev/framework/pull/1378), [Stop headless #1402](https://github.com/ai-driven-dev/framework/pull/1402), [Spec lock #1343](https://github.com/ai-driven-dev/framework/pull/1343), [Refus #1370](https://github.com/ai-driven-dev/framework/pull/1370)
- [Contrat hooks](https://github.com/ai-driven-dev/framework/blob/v5.15.0/docs/ARCHITECTURE.md), [Compatibilité](https://github.com/ai-driven-dev/framework/blob/v5.15.0/docs/COMPATIBILITY.md), [Adaptateur bridge](https://github.com/ai-driven-dev/framework/blob/v5.15.0/cli/assets/hooks-runtime/host-bridge.cjs)
- [Exemple PM](https://github.com/ai-driven-dev/framework/blob/v5.15.0/plugins/aidd-pm/hooks/hooks.json), [Hook spec-lock](https://github.com/ai-driven-dev/framework/blob/v5.15.0/plugins/aidd-pm/hooks/spec-lock.cjs)
