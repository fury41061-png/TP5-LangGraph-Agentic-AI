# Rapport — TP5 « LangGraph / agentic AI »

**MADE BY ASSAAD ELKHANFARI** — Module IA Générative Multi-Modale — Encadrant : Pr. Mohamed YOUSSFI

## 1. Les fichiers source analysés
- `agentic_ai_with_langchain_V3.ipynb` : support LangChain de 111 cellules (76 code / 35 markdown, 59 sorties) — patterns ReAct, mémoire, outils, agents.
- `demo-langgraph.ipynb` : démo LangGraph de 118 cellules (90 code / 28 markdown, 78 sorties) — état, graphes conditionnels, boucles, agentic RAG, human-in-the-loop, multi-agents.
- `TP5_LangGraph_METTIRGANE_Salah_Eddine_G2.ipynb` : rendu étudiant de 119 cellules (90 code / 29 markdown, 78 sorties), utilisé comme référence.
- Autres fichiers du dossier : second rendu `TP5_METTIRGANE_…ipynb` (version LangChain), archives MCP et PDF de synthèse.

## 2. Différences entre les versions
Le rendu retenu est calqué sur `demo-langgraph.ipynb` : même enchaînement de graphes et presque le même nombre de cellules (119 contre 118), avec une **synthèse personnelle** supplémentaire en fin de notebook qui résume les 7 notions vues (StateGraph, routage, boucle, ReAct, agentic RAG, HITL, multi-agents). L'autre rendu étudiant suit le support LangChain et n'a pas été retenu car il ne correspond pas à la structure LangGraph demandée.

## 3. Ce qui a été corrigé / changé
- Titre et signature remplacés par « **MADE BY ASSAAD ELKHANFARI** ».
- Aucune correction de code ; 120 cellules, 90 cellules de code et 78 sorties conservées.
- Sorties non régénérées : les exemples agentic RAG et multi-agents appellent un LLM (OpenAI/Groq) et chargent des PDF.

## 4. Résultats visibles dans le notebook
- Graphe simple `START → node → END` et état typé `TypedDict`.
- Routage conditionnel selon l'âge et le salaire, boucle de validation de dossier.
- Agent ReAct avec `ToolNode` et arrêt quand le LLM ne demande plus d'outil.
- Agentic RAG : outil `retriever_tool` sur des PDF de thèses, avec journalisation des décisions.
- Human-in-the-loop via `interrupt()` puis `Command(resume=…)` ; multi-agents spécialisés (calcul, rédaction, diagnostic médical).
- Exemple de sortie : message utilisateur « My Name is Mohamed » → réponse inversée « DEMAHOM SI EMAN YM » (démonstration de l'outil de retournement).

## 5. Pour relancer le notebook
Dépendances : `langgraph`, `langchain`, `langchain-core`, `langchain-openai`, `langchain-community`, `python-dotenv`, `pydantic`. Une clé API (OpenAI/Groq) est lue depuis l'environnement ; aucun secret n'est écrit en dur. Les PDF utilisés par le RAG doivent être présents localement.
