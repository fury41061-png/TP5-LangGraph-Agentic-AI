# TP5 — LangGraph : les concepts expliqués simplement

**MADE BY ASSAAD ELKHANFARI**

Ce document complète `Rapport_TP5.md` : définitions simples et ce que tu dois retenir.

---

## 1. Les concepts, en langage simple

### Agent
Un **agent** est un LLM auquel on donne des **outils** et une certaine autonomie. Au lieu de répondre directement, il raisonne : « est-ce que j'ai besoin d'un outil ? lequel ? quels arguments ? » puis il relit le résultat et décide de continuer ou de répondre.

### LangChain
Une bibliothèque qui fournit des briques pour fabriquer des agents : modèles, prompts, outils, mémoire, chargeurs de documents. C'est très pratique pour des chaînes simples : question → LLM → réponse, ou question → outil → LLM → réponse.

### LangGraph
Une bibliothèque pour les agents **plus complexes**. Elle modélise le système comme un **graphe**, comme un organigramme ou un flux de décision. Trois éléments :
- **State** : l'état, un dictionnaire qui contient tout ce que le système sait (messages, résultats, variables) ;
- **Node** : une étape de calcul qui lit et modifie l'état ;
- **Edge** : la flèche qui indique quelle étape vient ensuite.

`START` = début, `END` = fin.

### Pourquoi un graphe plutôt qu'une chaîne ?
Parce qu'un agent réel a besoin de :
- **boucles** : revenir sur une étape (ex. demander plus d'infos à l'utilisateur) ;
- **branches conditionnelles** : choisir un chemin selon une condition ;
- **état persistant** : se souvenir entre les étapes et reprendre après une erreur ;
- **interventions humaines** : s'arrêter pour demander validation.

Une chaîne linéaire ne sait pas faire ça ; un graphe, si.

### Routage conditionnel
Une fonction `router` regarde l'état (`add_conditional_edges`) et choisit le prochain nœud. Exemple : si le dossier est incomplet, on va vers « relancer l'employé » ; sinon vers « valider ».

### Boucle
Le graphe revient sur un nœud précédent jusqu'à ce qu'une condition soit remplie (`status == "complete"`), puis il sort. C'est ce qui permet la correction itérative.

### Outils (tools) et ToolNode
Un outil est une fonction Python que le LLM peut appeler (calcul, recherche, base de données). `ToolNode` exécute les appels demandés par le modèle et remet le résultat dans l'état sous forme de message.

### ReAct — Reason + Act
Un pattern où le LLM alterne :
1. **raisonne** (« je dois chercher dans le PDF ») ;
2. **agit** (appelle l'outil) ;
3. **observe** (lit le résultat) ;
4. recommence jusqu'à pouvoir répondre.

Le graphe s'arrête quand le LLM ne demande plus d'outil (`should_continue`).

### Agentic RAG
Le RAG vu au TP3 devient un **outil** (`retriever_tool`). L'agent décide lui-même quand consulter les documents, et peut faire plusieurs recherches en chaîne. On garde une trace des appels : « outil appelé : consulter_pdf, arguments : … ».

### Human-in-the-loop (HITL)
Le graphe utilise `interrupt()` pour **s'arrêter** et poser une question à un humain (ex. « confirmer l'envoi de l'email ? »). L'utilisateur répond avec `Command(resume=...)` et le graphe reprend exactement là où il s'était arrêté. Le **checkpointing** permet de sauvegarder cet état et de reprendre après un crash.

### Multi-agents
Plusieurs agents spécialisés (calcul, rédaction, diagnostic…) partagent un état et se succèdent dans un graphe. Chacun apporte sa compétence ; un coordinateur décide de l'ordre.

### Memory / checkpointer
Un `MemorySaver` conserve l'état entre les exécutions : le système se souvient des échanges précédents (utile pour les conversations et les reprises après interruption).

---

## 2. Ce que fait ce TP

Le TP part d'un graphe très simple et augmente progressivement la complexité :
1. état + un nœud (`START → node → END`) ;
2. routage conditionnel (traitement RH standard ou forcé) ;
3. boucle de vérification d'un dossier ;
4. agent ReAct avec outils et mémoire ;
5. agentic RAG sur des PDF avec journalisation ;
6. human-in-the-loop avec `interrupt()` et `resume` ;
7. systèmes multi-agents, y compris un cas médical avec validation humaine.

Une synthèse personnelle résume les sept notions à la fin.

---

## 3. Ce que tu dois apprendre de ce TP

- [ ] expliquer la différence entre LangChain (chaînes simples) et LangGraph (graphes avec état) ;
- [ ] définir state, nœud et arête, et dessiner un petit graphe sur papier ;
- [ ] expliquer quand utiliser un routage conditionnel et quand utiliser une boucle ;
- [ ] décrire le cycle ReAct : raisonner → agir → observer → recommencer ;
- [ ] expliquer comment un RAG devient un outil pour un agent ;
- [ ] expliquer ce que fait `interrupt()` et comment on reprend avec `Command(resume=...)` ;
- [ ] dire pourquoi le checkpointing est important ;
- [ ] décrire un système multi-agents et l'intérêt d'un état partagé.

**À retenir :** LangGraph rend l'agent **prévisible et contrôlable**. Tu vois les états, les transitions, les boucles et les points où un humain doit intervenir — c'est la différence entre une démo qui « répond à peu près » et un système fiable utilisable en production.
