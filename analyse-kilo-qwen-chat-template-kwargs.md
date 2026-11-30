# Kilo Code — transmettre `chat_template_kwargs.enable_thinking` à Qwen

**Analyse technique — 2026-11-30 | Statut : mécanisme confirmé dans le code, validation HTTP locale à réaliser.**

## 1. Réponse au doute initial

Le fait qu'une configuration soit rejetée avec `Unrecognized key: providers` ne prouve pas que Kilo ne sait pas transmettre `chat_template_kwargs`. La clé officielle est `provider` (singulier). Les versions 7.8.32 et 7.8.40 comportent toutes deux le mécanisme de fusion et de transmission d'options spécifiques au modèle. Une mise à jour n'est donc pas démontrée nécessaire pour cette fonctionnalité.

Le JSON que doit effectivement recevoir un serveur Qwen/vLLM compatible Chat Completions est :

```json
{ "chat_template_kwargs": { "enable_thinking": false } }
```

`kwargs` signifie keyword arguments. Ce champ est une extension de l'API Chat Completions, pas un paramètre standard OpenAI. Il commande le template du modèle quand le serveur et le modèle le supportent. Ne pas confondre avec `reasoning: false` (déclaration de capacité dans Kilo), le masquage de l'affichage du thinking, ou `reasoning_effort: low` (sémantique dépendante du backend, pas une limite garantie de tokens).

## 2. Éléments probants dans le code source

1. Documentation Kilo : `provider.<provider_id>.models.<model_id>.options` accepte des options arbitraires spécifiques au provider ; `variants` permet de sélectionner des surcharges fusionnées à la requête. [Custom Models](https://kilo.ai/docs/code-with-ai/agents/custom-models) ; [OpenAI Compatible](https://kilo.ai/docs/ai-providers/openai-compatible).
2. Dans les deux tags, `session/llm/request.ts`, lignes 99–112 : la variante sélectionnée est récupérée puis fusionnée après les options par défaut, du modèle et de l'agent : `mergeOptions(mergeOptions(mergeOptions(base, input.model.options), agentOptions), variant)`. [7.8.32](https://github.com/Kilo-Org/kilocode/blob/v7.8.32/packages/opencode/src/session/llm/request.ts#L99-L112) ; [7.8.40](https://github.com/Kilo-Org/kilocode/blob/v7.8.40/packages/opencode/src/session/llm/request.ts#L99-L112). Attention : les petites requêtes internes (`input.small`) ne prennent pas nécessairement la variante.
3. `session/llm.ts` transmet `prepared.params.options` via `ProviderTransform.providerOptions(...)` au SDK : [7.8.32 L436](https://github.com/Kilo-Org/kilocode/blob/v7.8.32/packages/opencode/src/session/llm.ts#L436) ; [7.8.40 L445](https://github.com/Kilo-Org/kilocode/blob/v7.8.40/packages/opencode/src/session/llm.ts#L445).
4. Dans [provider/transform.ts, 7.8.40 L1776–1794](https://github.com/Kilo-Org/kilocode/blob/v7.8.40/packages/opencode/src/provider/transform.ts#L1776-L1794), le namespace de `providerOptions` est adapté au SDK, notamment pour `@ai-sdk/openai-compatible`. Le code public du SDK OpenAI Compatible [chat language model, L335–345](https://github.com/vercel/ai/blob/main/packages/openai-compatible/src/chat/openai-compatible-chat-language-model.ts#L335-L345) ajoute au corps HTTP les options provider supplémentaires hors champs déjà gérés par son schéma. Ce dernier lien pointe sur main, pas sur la dépendance exacte embarquée : vérifier le lockfile de chaque version ou, mieux, capturer la requête.
5. Côté serveur, [documentation Qwen/vLLM](https://qwen.readthedocs.io/en/stable/deployment/vllm.html) et [vLLM Reasoning Outputs](https://docs.vllm.ai/en/stable/features/reasoning_outputs/) documentent le champ `chat_template_kwargs.enable_thinking`. Certaines versions de vLLM traduisent aussi `reasoning_effort: none` en désactivation du thinking ; ne pas supposer ce comportement sur un serveur d'entreprise non vérifié.

**Conclusion :** le chemin statique Kilo → options modèle/variante → providerOptions → adaptateur OpenAI Compatible rend plausible le passage du champ sans patch de Kilo. Cela ne constitue pas un test end-to-end. Les adaptateurs natifs, proxies, versions du SDK et configurations effectives peuvent changer le résultat.

## 3. Configuration minimale à essayer

Fusionner ce fragment dans le `kilo.jsonc` effectivement chargé (global ou projet selon l'installation), en remplaçant `custom-provider` et `qwen-model` par les identifiants existants. Conserver les autres propriétés du provider, notamment l'URL et l'authentification existantes. Vérifier que le SDK utilisé est bien OpenAI Compatible et l'endpoint de type `/v1/chat/completions`.

```jsonc
{
  "provider": {
    "custom-provider": {
      "npm": "@ai-sdk/openai-compatible",
      "models": {
        "qwen-model": {
          "reasoning": true,
          "options": {
            "chat_template_kwargs": { "enable_thinking": false }
          }
        }
      }
    }
  }
}
```

Ne pas modifier `reasoning` pour simuler un arrêt du thinking : c'est une capacité du modèle. Ne pas mettre `extra_body` dans la configuration : c'est un mécanisme de certains clients Python, pas l'objet JSON attendu au niveau HTTP. Pour le premier test, enlever toute variante active ou option agent contradictoire et ne pas ajouter de `reasoningEffort` explicite. Contrôler aussi les valeurs par défaut effectivement injectées.

## 4. Variante ON/OFF à tester ensuite

Dans `provider.custom-provider.models.qwen-model`, ajouter par exemple :

```jsonc
{
  "reasoning": true,
  "variants": {
    "fast": { "chat_template_kwargs": { "enable_thinking": false } },
    "thinking": { "chat_template_kwargs": { "enable_thinking": true } }
  }
}
```

Les variantes sont des objets d'options directement, pas des objets enveloppés dans `options`. Sélectionner la variante dans Kilo et comparer les requêtes. `reasoningEffort: "low"` ou `"xhigh"` peut faire l'objet d'un test séparé, uniquement si le backend accepte ces valeurs. Ne pas supposer qu'elles fixent un budget mesurable ou qu'elles sont indépendantes de `enable_thinking`.

## 5. Protocole de validation demandé à l'IA locale

- Confirmer la version du client, le provider effectif, le modèle, le chemin du fichier chargé et l'adaptateur SDK. Vérifier les éventuelles surcharges globales/projet/agent.
- Tester d'abord l'API directement avec un prompt synthétique, à paramètres identiques : sans champ, puis `enable_thinking: false`, puis `true`. Utiliser le serveur autorisé et ne pas afficher les secrets.
- Tester Kilo 7.8.32 puis 7.8.40 avec exactement la même configuration et un prompt synthétique. Un mock HTTP local peut capturer le corps d'un POST `/v1/chat/completions` avec une clé fictive ; il n'a pas besoin de contacter le serveur réel. Vérifier que `chat_template_kwargs` est bien une propriété racine du JSON et que `enable_thinking` est un booléen, non une chaîne.
- Si la clé est absente, inspecter les options fusionnées, le namespace `providerOptions`, le SDK installé (lockfile) et les transformations avant envoi. Si présente dans le mock mais absente côté serveur, inspecter le proxy/gateway autorisé. Si présente côté serveur mais sans effet, vérifier le modèle, le template, la version de vLLM et les conflits avec `reasoning_effort`.
- Tester ensuite les variantes `fast` et `thinking`, y compris un échange agentique avec tool calling. Comparer les tokens de raisonnement si la télémétrie les expose, le temps avant réponse, la latence totale et la qualité sur une même tâche. Une zone thinking masquée ou vide ne prouve pas à elle seule une économie de calcul.
- Ne jamais envoyer de code privé, de secrets, de journaux réels ou de requêtes d'entreprise à un service de capture externe. Utiliser uniquement des données fictives ou des journaux internes autorisés.

### Critère d'acceptation

Le champ booléen est présent avec la valeur attendue dans le corps HTTP effectivement envoyé par Kilo, et le comportement est confirmé par le backend sur les tests ON/OFF. Rapporter séparément : version, configuration, présence du champ, réponse du serveur, mesures et limitations. Si la 7.8.32 passe déjà le test, ne pas présenter la mise à jour 7.8.40 comme prérequis. Si les deux échouent, produire un cas minimal reproductible sans données privées avant de conclure à un bug.

**Limite de cette note :** les sources publiques et les tags ont été inspectés ; aucun test sur le client installé ni sur le backend privé n'a été exécuté ici. Les exemples sont des fragments à valider localement, pas une preuve d'exécution.
