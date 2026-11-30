# Tester les contrôles de contrat AIDD avec Qwen (v5.15.0)

- Statut : à faire
- Priorité : moyenne
- Créée le : 2026-11-30
- Échéance : à définir

## Objectif

Mesurer si les contrôles déterministes du framework améliorent la conformité des artefacts produits par Qwen sans modèle externe ni augmentation disproportionnée du rework. Distinguer validité structurelle, qualité métier et respect des gates humains ; un fichier conforme au contrat peut être fonctionnellement incorrect.

## Travaux à réaliser

- [ ] Inventorier les contract.json présents au tag v5.15.0, leurs scopes, templates, checks et hooks par plugin.
- [ ] Établir des fixtures valides/invalides et tester les checkers directement sans LLM.
- [ ] Réaliser des essais AIDD avec Qwen dans Kilo, puis OpenCode si autorisé, avec mêmes entrées et versions.
- [ ] Comparer première génération, diagnostics, corrections, reprises et conformité finale ; tester les cas non couverts.
- [ ] Produire une matrice de couverture et une recommandation pour les modèles internes et la CI.

## Détails techniques

### Contexte et prérequis

#1149 est clôturée comme réalisée. Un contrat par artefact est stocké dans skills/<name>/scripts/contract.json ; scripts/check/engine/ fournit le moteur partagé. Le skill embarque une copie pour vérifier sa production ; le hook embarque une copie pour recontrôler à la fin du tour. Les scopes décident quels fichiers utilisateur sont examinés. L'événement PostToolUse marque les artefacts, Stop produit les constats ; aidd-context porte ses constats sur la réponse Stop de memory.cjs. Les checks structurels peuvent couvrir frontmatter, taille, sections, ordre, templates ou règles spécifiques selon le contrat. Ne pas supposer que tous les formats host sont couverts ou que tous les contrats sont reliés au hook.

#1249 décrit des essais sur qwen3.8-flash, Mistral et Haiku ; les petits modèles peuvent ignorer des étapes ou se confirmer eux-mêmes. #1273 améliore certains générateurs (choix des hosts, rapport des chemins réellement écrits, vérification observable). Ces essais ne prouvent pas le comportement du modèle interne réellement utilisé.

### Mise en œuvre

1. Obtenir les versions autorisées du framework et des modèles, sans les publier. Sur une copie du source au tag, inventorier `find plugins -path '*/scripts/contract.json' -print`, lire docs/ARCHITECTURE.md, les scripts/check/engine, les manifests hooks et les scripts de chaque skill. Identifier les commandes exactes dans package.json/Makefile ; ne pas inventer de CLI générique. `node scripts/check/engine/sync.cjs` sert à synchroniser les copies lors d'une contribution framework, pas à l'exécution quotidienne dans un produit.
2. Choisir au minimum : skill généré, rule, agent/command Kilo, user story, plan/phase, review/assert/audit, challenge/brainstorm si installés et couverts. Créer un exemple conforme à son template, puis une mutation à la fois (section manquante, frontmatter invalide, ordre, nom, taille, format hôte, lien si applicable). Enregistrer stdout/stderr/exit, fichier et règle en cause. Exécuter deux fois pour vérifier la stabilité ; les résultats observables peuvent différer par chemin mais pas par verdict.
3. Dans une sandbox, `aidd setup --ide kilo --plugins all` et `aidd doctor` après validation des options. Sélectionner Qwen via la configuration approuvée de l'hôte ; ne pas supposer que --provider qwen existe. Identifier le modèle effectif pour session et sous-agents. Lancer les skills via les noms réellement exposés.
4. Exemple de cas : demander une user story avec critères mesurables, approuver explicitement le cadrage puis le plan, produire le fichier, introduire une mutation via une écriture native autorisée, observer PostToolUse/Stop, demander au modèle de corriger si le diagnostic est reçu. Rejouer avec un artefact conforme, plusieurs artefacts, un fichier hors scope et une modification manuelle hors tour. Tester la spec locked séparément avec la tâche hooks.
5. Protocole comparatif : même prompt, corpus, commit de fixture et modèle, au moins 3 répétitions par cas. Comparer l'ancienne version épinglée (v5.14.0 ou la baseline approuvée) et v5.15.0. Les contrats existaient déjà en partie : relever la couverture réelle de chaque version. Si nécessaire comparer hook actif/inactif seulement dans la sandbox avec configuration documentée et sans altérer la baseline de sécurité. Ne pas confondre changement de modèle et changement AIDD.
6. Mesurer conformité premier passage et finale, diagnostics vrais/faux, nombre de tours de correction, temps, tokens si disponibles, violations de gates humains, qualité fonctionnelle évaluée indépendamment. Définir des seuils avant les essais, pas de pourcentage de gain supposé.

### Scénarios de test

| Cas | Attendu |
| --- | --- |
| Checker direct : valide / invalide / répétition | Verdict stable, diagnostic actionnable pour invalide |
| Qwen écrit un artefact invalide couvert | Hook transmet le constat ; mesurer correction effective |
| Qwen écrit un artefact conforme | Pas de constat de non-conformité |
| Formats spécifiques et hors scope | Couverture explicitée, pas de faux sentiment de conformité |
| Plusieurs fichiers, plusieurs plugins | Constat unique par concern, pas de boucle non bornée |
| Arrêt humain, refus d'approbation | Pas d'écriture ou étape prématurée |
| Rapport structurellement valide mais affirmation fausse | Checker peut passer ; revue métier doit détecter |
| Contrat cassé, timeout, checker absent | Échec explicite ou limitation ; jamais classé PASS |
| CI et hook sur même artefact | Comparer verdicts, documenter différences de périmètre |

### Limites, risques et alternatives

Le hook Stop donne un retour au modèle et peut provoquer une continuation ; il n'est pas un gate CI bloquant universel. Le contrôle de spec locked est un refus avant écriture distinct. Un LLM peut ignorer le diagnostic ou passer un contrat sans satisfaire le besoin. La qualité, la sécurité, les tests et la revue restent nécessaires. Le provider interne, sa fenêtre de contexte et les identifiants de modèles ne sont pas connus ici ; documenter les blocages plutôt que simuler un résultat.

## Critères d'acceptation

- [ ] **AC01** — Matrice par artefact, contrat, scope, host et mode de contrôle, avec liens au code.
- [ ] **AC02** — Fixtures déterministes positives/négatives reproductibles, diagnostics et exit codes capturés.
- [ ] **AC03** — Essais Qwen répétés, distinction transport du hook/correction du modèle/gates humains.
- [ ] **AC04** — Mesures comparatives interprétables, limites et faux positifs/négatifs identifiés.
- [ ] **AC05** — Recommandation sur contrôles à activer, contrôle CI et remédiation des écarts.

## Livrables attendus

Fixtures et scripts reproductibles, matrice de couverture, rapport par modèle/version, exemples expurgés, décision d'adoption. Statuts PASS / FAIL / PARTIAL / BLOCKED / NOT RUN.

## Instructions d'exécution

Respecter le workflow AIDD et les validations humaines, utiliser le provider interne autorisé, aucune donnée ou configuration privée dans le dépôt public. Vérifier les scripts réellement disponibles ; ne pas modifier le moteur upstream pour faire passer les tests. Les résultats restent à produire.

## Références publiques

- [Release](https://github.com/ai-driven-dev/framework/releases/tag/v5.15.0), [Contrats #1149](https://github.com/ai-driven-dev/framework/issues/1149), [Essais petits modèles #1249](https://github.com/ai-driven-dev/framework/pull/1249), [Générateurs #1273](https://github.com/ai-driven-dev/framework/pull/1273)
- [Architecture des contrats](https://github.com/ai-driven-dev/framework/blob/v5.15.0/docs/ARCHITECTURE.md), [Moteur](https://github.com/ai-driven-dev/framework/blob/v5.15.0/scripts/check/engine), [Hooks Context](https://github.com/ai-driven-dev/framework/blob/v5.15.0/plugins/aidd-context/hooks/hooks.json), [Hooks PM](https://github.com/ai-driven-dev/framework/blob/v5.15.0/plugins/aidd-pm/hooks/hooks.json)
- [Bridge #1378](https://github.com/ai-driven-dev/framework/pull/1378), [Tâche historique](evaluer-aidd-5.8.0.md)
