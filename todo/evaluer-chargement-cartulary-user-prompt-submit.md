# Évaluer le chargement Cartulary via UserPromptSubmit (AIDD v5.15.0)

- Statut : à faire
- Priorité : haute
- Créée le : 2026-11-30
- Échéance : à définir

## Objectif

Vérifier si les règles globales et locales gérées dans Cartulary peuvent être résolues et rendues disponibles au modèle à chaque prompt Kilo sans dépendre de l'initiative du LLM. Conserver Cartulary comme source canonique et éviter la duplication dans les rules AIDD. Comparer le skill de chargement existant, un hook UserPromptSubmit et une stratégie hybride ; ne pas modifier le framework upstream.

## Travaux à réaliser

- [ ] Lire le skill Cartulary réellement utilisé, les conventions du dépôt et le format des règles ; établir ce qu'il charge, quand et comment.
- [ ] Vérifier le contrat AIDD et le runtime Kilo sur le tag v5.15.0 ; qualifier d'abord UserPromptSubmit avec la tâche tester-hooks-kilo-llm-internes.md.
- [ ] Concevoir un résolveur local déterministe et un plugin de test indépendant du framework.
- [ ] Comparer trois variantes sur les mêmes prompts, règles et modèles ; tester périmètres, précédences, déduplication et échecs.
- [ ] Mesurer le contexte réellement injecté, la latence et l'obéissance aux règles ; rédiger une décision d'architecture.

## Détails techniques

### Contexte et prérequis

La PR #1378 ajoute la transmission de UserPromptSubmit sur Kilo/OpenCode ainsi que le passage de contexte de SessionStart au modèle. AIDD ne livre pas un connecteur Cartulary. Un événement transmis ne garantit pas que son output enrichit le prompt comme souhaité sur tous les hosts. Le skill actuellement utilisé doit être inspecté : sa capacité à s'exécuter automatiquement et le mécanisme de sélection des règles ne sont pas confirmés ici.

Architecture proposée : Cartulary (règles/ADR validés et versionnés) → résolveur local → hook ou skill → contexte LLM → contrôles déterministes de conformité indépendants. Project Memory (AGENTS.md, mémoire du projet) reste distinct : ne pas y recopier automatiquement le corpus. Le dépôt produit conserve uniquement les règles spécifiques et le mécanisme de résolution autorisé.

### Mise en œuvre

1. Inventorier les sources globales, projet, domaine et chemin ; identifier le format réel et l'interface CLI/API de Cartulary installée. Ne pas inventer une commande Cartulary. Définir la politique de précédence avec les propriétaires (une règle locale ne peut pas affaiblir une exigence globale obligatoire). Les conflits non résolus doivent être signalés.
2. Créer une fixture avec règles synthétiques identifiées R-GLOBAL-001, R-PYTHON-001, R-PROJECT-001 et deux règles conflictuelles. Utiliser des sentinelles sans donnée sensible pour vérifier la réception effective. Prévoir un manifest de résolution indiquant IDs, source, version/hash, raison de sélection, conflits et taille.
3. Implémenter une fonction pure resolveRules(workspace, scope, revision) : lecture des sources autorisées, filtrage, tri stable, déduplication par ID/version, rendu Markdown concis. Pour UserPromptSubmit, le fichier que le modèle modifiera n'est pas encore connu : sélectionner selon contexte disponible ou appliquer le socle minimal ; charger les règles de chemin lors d'une action ultérieure uniquement si le mécanisme le permet. Ne pas demander au modèle de deviner les règles obligatoires.
4. POC : plugin local distinct, descripteur canonique hooks/hooks.json avec UserPromptSubmit et timeout 5 s. Utiliser le format neutre de la release (hooks/lib/host.cjs, readEvent et answer). Inspecter les valeurs de level et le mapping réel avant codage ; ne pas confondre answer text et person, ce dernier n'étant pas affiché sur Kilo. Rendre un contexte concis via la voie supportée, vérifier la sentinelle au niveau de la requête effective si la capture est autorisée. Un log « hook exécuté » seul est insuffisant. Si UserPromptSubmit n'offre pas l'injection attendue, tester SessionStart pour socle stable et skill pour contexte ciblé ; ne pas faire croire à un chargement automatique.
5. Comparer A = skill seul ; B = hook à chaque prompt ; C = socle au démarrage et chargement ciblé au besoin. Éviter la répétition du même texte dans l'historique, les copies multiples via AGENTS.md ou rules et les appels réseau par prompt. Pas de cache distant ; un snapshot local épinglé est une option à valider, et sa mise à jour doit être explicite.
6. Mesurer par variante : taille injectée (octets/tokens si tokenizer fiable), latence p50/p95, nombre de résolutions, précision/rappel de sélection des règles, conformité du résultat sur fixtures, répétition et impact sur le contexte. Évaluer les modèles autorisés sur les mêmes cas.

### Scénarios de test

| Cas | Preuve recherchée |
| --- | --- |
| Prompt générique / tâche Python / autre domaine | Socle et règles pertinentes, aucune règle non pertinente obligatoire |
| Règle globale + locale, doublon, conflit | Ordre stable, aucune déduplication destructive, conflit remonté |
| Deux prompts successifs / nouvelle session / sous-agent | Fréquence réelle, pas d'accumulation ni de fuite inter-projet |
| Changement de branche ou worktree | Résolution à partir du bon workspace et version du socle |
| Cartulary absent, erreur de résolution, règle obligatoire introuvable | Échec explicite avant action ou gate externe ; aucun faux succès |
| Corpus très volumineux / prompt injectant une instruction contraire | Budget maîtrisé, priorité des règles validées, absence de fuite |
| Mode kilo run / interactif | Sentinelle effectivement visible par le modèle ou limite documentée |

### Limites, risques et alternatives

Une règle injectée n'est pas une politique de sécurité ni une garantie de conformité : compléter par AST/linters/CI. Le hook UserPromptSubmit peut recevoir aussi un prompt enfant ; attention au coût et aux doublons. Sur Kilo, un refus par throw à cet événement peut ne pas exposer de raison. Prévoir un contrôle de disponibilité du résolveur avant démarrage du workflow plutôt qu'un faux fail-closed. Ne jamais charger des ADR non approuvés, des fichiers arbitraires hors scope ni transmettre le corpus à un service externe. Ne pas modifier le skill existant avant comparaison.

## Critères d'acceptation

- [ ] **AC01** — Le mécanisme actuel et le support effectif de l'injection sont démontrés, pas supposés.
- [ ] **AC02** — Résolution stable, traçable, dédupliquée avec règles obligatoires et conflits testés.
- [ ] **AC03** — Variantes comparées avec preuves de contexte, conformité, latence et taille ; seuils définis avant les essais.
- [ ] **AC04** — Erreurs et indisponibilité ont un comportement explicite, sans fuite ni contournement.
- [ ] **AC05** — ADR proposé sur hook/skill/hybride, versionnement et intégration COE, sans modification upstream.

## Livrables attendus

Inventaire du skill existant, POC de résolveur et plugin, fixtures de règles, rapport de mesures, ADR proposé, plan de rollback et de qualification. Les noms/URLs internes et contenus Cartulary restent dans le périmètre autorisé.

## Instructions d'exécution

Lire les règles du projet, établir les permissions et valider les commandes de la version réelle. Utiliser un dépôt et un HOME isolés, ne pas publier de corpus ni de trace de prompt. Exécuter d'abord les tests de transport, ensuite la résolution, puis la comparaison. Rapporter PASS / FAIL / PARTIAL / BLOCKED / NOT RUN ; ne pas prétendre avoir testé le skill réel avant accès.

## Références publiques

- [Release](https://github.com/ai-driven-dev/framework/releases/tag/v5.15.0), [Bridge #1378](https://github.com/ai-driven-dev/framework/pull/1378), [Compatibilité](https://github.com/ai-driven-dev/framework/blob/v5.15.0/docs/COMPATIBILITY.md), [Contrat hooks](https://github.com/ai-driven-dev/framework/blob/v5.15.0/docs/ARCHITECTURE.md)
- [Composition extensible #1341](https://github.com/ai-driven-dev/framework/issues/1341) : ouverte le 30 novembre 2026, distincte du simple chargement de contexte.
