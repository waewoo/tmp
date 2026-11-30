# Mettre à jour la présentation AIDD du COE pour la v5.15.0

- Statut : à faire
- Priorité : basse
- Créée le : 2026-11-30
- Échéance : à définir

## Objectif

Mettre à jour la présentation du COE Dev/DevOps pour montrer précisément ce qu'apporte AIDD v5.15.0 (30 novembre 2026) et ce que ces évolutions rendent possible, sans présenter les POC comme livrés. Préserver le design, les schémas soignés et le message de gouvernance. La présentation de référence consultée est waewoo/ia-plan, deck Slidev Agentic Software Factory ; vérifier si une présentation AIDD pédagogique séparée doit également être mise à jour. Aucun fichier de présentation n'est modifié par cette tâche de préparation.

## Travaux à réaliser

- [ ] Identifier le deck réellement utilisé en interne et sa version. Relire le deck Slidev de référence, ses données, composants et notes.
- [ ] Mettre à jour les références de version et la distinction fonctionnalités livrées / qualification interne / trajectoire cible.
- [ ] Modifier les slides précises ci-dessous, avec priorité aux hooks, contrats, limites et installation.
- [ ] Ajouter une annexe technique « Ce qui change avec AIDD v5.15.0 » sans surcharger le fil principal.
- [ ] Mettre à jour la documentation des sources, les notes orateur, les exports ; rendre et inspecter chaque slide modifiée.
- [ ] Faire relire les affirmations techniques et intégrer uniquement les résultats réels des cinq POC associés.

## Détails techniques

### Contexte et prérequis

Version framework v5.15.0, CLI 5.9.0 ; Context 2.13.0, Dev 2.10.0, PM 2.8.0, Refine 3.4.0. Sources vérifiées le 30 novembre 2026 : release, #1378/#1402 (hooks), #1149 (contrats), #1343 (spec lock), #1371 (reprise partielle de #992), #1367/#1428/#1440 (distribution/upgrade), #1119/#1385 (modèles), #1201 (QA). Certaines capacités existaient dans les releases plugin précédentes : présenter le delta de la release globale, pas une nouveauté absolue pour chaque composant.

Dans le repo public waewoo/ia-plan, slidev/slides.md contient les DeckSlide avec IDs, slidev/data/slides.js porte les titres/items/notes (blob lu : 3f3f703f8a5f05f9e016d7e027909cf20975dab0 pour slides.md ; relever le SHA effectif des données lors de la modification), slidev/components contient le rendu, slidev/docs/sources.md les références. Les IDs ci-dessous ont été vérifiés dans la version accessible le 30 novembre. Si le deck AIDD utilisé est différent, mapper les slides par sujet, pas par numéro.

### Mise en œuvre — modifications précises

| Slide réelle | Modification à apporter | Message à conserver |
| --- | --- | --- |
| S04 — AIDD et Cartulary structurent le pilote | Ajouter un petit bloc « AIDD v5.15.0 : hooks + contrats déterministes » ; flèches du contexte Cartulary vers assistant en pointillé « chargement automatique à qualifier ». Note : #1371 reprend détection/rules/agents/commandes Kilo ; #914 ouverte. | Le pilote reste déclenché par le développeur ; Cartulary n'est pas intégré nativement. |
| S05 — CI transverse | Faire apparaître contrôles de code (AST/Ruff/Ansible Lint) comme complément des contrats AIDD, distinguer existant et expérimentation. | GitLab CI indépendante du choix d'orchestrateur. |
| S08 — Workflow Jira → MR | Près de Contrat : « spec validée/locked — refus d'édition native » ; près de Plan et Review : « vérification de structure par contrat ». Gate humain inchangé. | Le modèle ne valide pas ses propres décisions ; protection shell non exhaustive. |
| S09 — Moteur / IA / Humain | Sous IA/contrats, ajouter une couche « règles vérifiables exécutées par script » ; moteur reste propriétaire de l'ordre inter-étapes. | Déterminisme des vérifications ≠ déterminisme du LLM ≠ orchestration native complète. |
| S11 — L'agent propose, la CI vérifie | Représenter la boucle courte : écriture → PostToolUse (collecte) → Stop (contrôle artefact/constat) → correction bornée. Distinguer checks AIDD livrés et linters proposés. Ajouter petite note « Stop peut attendre jusqu'à 5 s/idle ». | CI finale sur le commit, revue et sécurité non remplacées. |
| S13 — Dagu | Mentionner #1402, poursuite Stop dans kilo run testée par l'auteur en 7.8.32 ; scénario d'intégration headless à qualifier, pas un connecteur Dagu. | Orchestrateur en étude et supervision externe. |
| S14 — POC comparatif | Ajouter critères observables : hooks et reprise headless, contrats, Qwen, clone/worktree, budget latence. | Comparer Duo/Dagu à conditions identiques ; aucun vainqueur présumé. |
| S16/S17 — Analyse causale et exemple Airflow | Insérer distinction règle absente / règle non chargée / règle ignorée / contrôle déterministe manquant. Sur S17, montrer AST ciblé + test de parsing + CI, en tant que proposition de POC. | Ne pas transformer un symptôme en ajout automatique de règle. |
| S20/S21 — Golden Path et formation | Ajouter version épinglée via socle, check installation clone/worktree et exercice artefact invalide → diagnostic → correction. | COE maintient le socle ; squads propriétaires du code. |
| S22/S24 — Vagues et roadmap | Avant extension : qualification hooks/Cartulary/Makefile/Qwen/linters. Ajouter critères Go/No-Go, pas de dates inventées. | Pilote et adoption progressive conditionnelle. |
| S23 — Mesures | Ajouter taux de conformité premier passage, tours de correction, latence hooks et succès setup ; mesurer par équipe, sans valeurs fictives. | Baseline avant revendication de gain. |
| A01 — Workflow détaillé | Ajouter points de contrôle avant écriture, fin de tour et fin de phase ; distinguer refus et constat, conserver gates humains. | Orchestration de référence, pas API livrée. |
| A02 — Contrat portable | Clarifier deux contrats : format d'artefact AIDD déjà livré vs contrat d'exécution/composition proposé (#1341 toujours ouverte). | Aucune API run-skill native revendiquée. |
| A05 — CI agent-ready | Ajouter AST/Ruff/Ansible Lint avec mêmes configs local/CI, contrôle léger en hook et lourd en phase/CI. | Verdict manquant distinct de succès ; CI référence. |
| A03/A10 — Protocole et gouvernance | Ajouter scénarios de refus spec, prompt Cartulary, Qwen, upgrade et rollback, avec preuves. | Critères sécurité/qualité avant généralisation. |

S01–S03, S06–S07, S10, S12, S15, S18–S19, S25 et annexes restantes ne nécessitent pas de refonte systématique ; vérifier seulement la cohérence des références, notes et messages. Conserver les statuts du pilote tant que les tests internes ne sont pas réalisés.

### Nouvelle annexe technique proposée

Créer une slide courte « AIDD 5.15 : du conseil au contrôle » avec trois colonnes :
1. **Avant** : modèle lit les consignes, conformité variable.
2. **Livré** : moteur de contrats vérifie la structure ; hooks Kilo SessionStart/UserPromptSubmit/PreToolUse/PostToolUse/Stop ; spec locked refusée avant écriture native.
3. **À qualifier** : résolution Cartulary, Qwen interne, règles AST et linters, installation dans worktrees, orchestration headless.

Une seconde annexe facultative « Cycle des hooks » : SessionStart → UserPromptSubmit → boucle PreToolUse/outil/PostToolUse → Stop → éventuelle correction bornée. Indiquer que SessionStart n'est pas répété à chaque prompt, que Stop n'est pas la fin du SDLC, que le canal person Kilo est limité et que la CI reste indépendante. Pour une présentation pédagogique AIDD séparée, mettre aussi à jour la matrice des plugins, les targets Kilo, le workflow manuel/automatique (sans inventer un orchestrateur), les nouveaux contrats et la distinction aidd-ui (design d'interface, pas supervision SDLC).

### Limites, risques et alternatives

Ne pas présenter #992 comme fusionnée : #1371 reprend une partie et crédite son auteur, #914 reste ouverte. Les champs Kilo spécifiques et tests non repris ne sont pas tous qualifiés. Le modèle principal Kilo reste choisi par l'IDE ; le catalogue des providers ne couvre pas librement les modèles internes. #1201 prévoit des preuves QA en MR GitLab mais les uploads réels n'ont pas été exercés dans la PR. aidd-ui 1.0.0-beta.0 concerne le design d'interface, non l'orchestration visuelle du SDLC. La composition des skills (#1341) est encore ouverte. Aucun POC interne ni gain mesuré n'est affirmé.

### Scénarios de test et validation visuelle

- Comparer les sources du deck avant/après ; vérifier tous les IDs, textes, notes, liens et statuts.
- Lire slidev/package.json et slidev/README.md pour les commandes exactes de build/export ; ne pas inventer un script. Utiliser l'environnement autorisé et les dépendances épinglées.
- Générer un export PDF et/ou HTML conforme aux habitudes du deck ; inspecter chaque slide modifiée à 1280×720, vérifier contraste, débordements, alignement, lisibilité et cohérence du design. Contrôler aussi les slides adjacentes et l'ordre des annexes.
- Vérifier les assertions via la release et les PR ; faire relire le contenu par le propriétaire du pilote. Marquer toute capacité interne non testée « à qualifier ».

## Critères d'acceptation

- [ ] **AC01** — Version et sources mises à jour ; chaque affirmation livrée/à qualifier/cible vérifiable.
- [ ] **AC02** — S04, S08, S09, S11, S13, S14, S16/S17, S20/S21, S22/S24, S23 et annexes concernées adaptées selon la matrice.
- [ ] **AC03** — Schéma des hooks et distinction contrat d'artefact/contrat d'exécution/CI clairs ; aucune fausse promesse.
- [ ] **AC04** — Design préservé, exports rendus et contrôlés visuellement ; notes orateur synchronisées.
- [ ] **AC05** — Résultats internes ajoutés seulement après preuves ; changelog et liste des slides modifiées disponibles.

## Livrables attendus

Deck source mis à jour dans l'espace autorisé, export PDF/HTML, matrice des slides modifiées, changelog, sources, captures/contact sheet de contrôle visuel et note d'arbitrage. Les cinq fiches POC du dossier todo servent de backlog de qualification, pas de preuve de réalisation.

## Instructions d'exécution

Lire les règles du dépôt de présentation et identifier la version canonique. Ne publier aucun résultat interne dans waewoo/tmp ou un autre dépôt public. Proposer le contenu et faire valider les changements avant diffusion aux squads. Conserver le design existant ; ne pas remplacer l'ensemble du deck pour quelques changements ciblés. Les tests et modifications du deck restent NOT RUN.

## Références publiques

- [Deck Slidev de référence](https://github.com/waewoo/ia-plan/blob/HEAD/slidev/slides.md), [Données slides](https://github.com/waewoo/ia-plan/blob/HEAD/slidev/data/slides.js)
- [Release v5.15.0](https://github.com/ai-driven-dev/framework/releases/tag/v5.15.0), [Architecture](https://github.com/ai-driven-dev/framework/blob/v5.15.0/docs/ARCHITECTURE.md), [Compatibilité](https://github.com/ai-driven-dev/framework/blob/v5.15.0/docs/COMPATIBILITY.md)
- [Hooks #1378](https://github.com/ai-driven-dev/framework/pull/1378), [Headless #1402](https://github.com/ai-driven-dev/framework/pull/1402), [Contrats #1149](https://github.com/ai-driven-dev/framework/issues/1149), [Spec lock #1343](https://github.com/ai-driven-dev/framework/pull/1343), [Générateurs #1371](https://github.com/ai-driven-dev/framework/pull/1371), [#914](https://github.com/ai-driven-dev/framework/issues/914), [#1341](https://github.com/ai-driven-dev/framework/issues/1341)
- [Upgrade #1428](https://github.com/ai-driven-dev/framework/pull/1428), [Rules flat #1367](https://github.com/ai-driven-dev/framework/pull/1367), [Modèles #1119](https://github.com/ai-driven-dev/framework/pull/1119), [QA #1201](https://github.com/ai-driven-dev/framework/pull/1201)
