# Agent Chef Personnel avec LangChain

Ce projet realise un agent conversationnel de cuisine en francais. Il utilise LangChain, un modele local Ollama, une memoire LangGraph et, si une cle API est fournie, la recherche web Tavily.

## Fonctionnalites

- memorisation des preferences, allergies et contraintes de l'utilisateur ;
- propositions de plats adaptees aux ingredients disponibles ;
- conversations persistantes pendant une meme session grace a `InMemorySaver` ;
- recherche web culinaire optionnelle avec Tavily ;
- modes interactif et demonstration.

## Structure du projet

- `chef_personnel_agent.py` : implementation et lancement de l'agent ;
- `requirements.txt` : dependances Python ;
- `images/` : captures du scenario de demonstration ;
- `2 TP Agents avec Langchain.docx` et `.odt` : enonce du TP.

## Prerequis

- Python 3.10 ou une version plus recente ;
- [Ollama](https://ollama.com/) installe et lance ;
- le modele `llama3.2:3b` disponible localement.

Telecharger le modele :

```powershell
ollama pull llama3.2:3b
```

## Installation

Il est recommande d'utiliser un environnement virtuel :

```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Configuration

Creer un fichier `.env` a la racine du projet :

```env
OLLAMA_MODEL=llama3.2:3b
OLLAMA_TEMPERATURE=0
APP_MODE=interactive
TAVILY_API_KEY=votre_cle_tavily
```

`TAVILY_API_KEY` est facultative. Sans cette cle, l'agent fonctionne toujours, mais la recherche web renvoie un message indiquant qu'elle est indisponible.

## Execution

Pour discuter librement avec l'agent :

```powershell
py chef_personnel_agent.py
```

Pour reproduire le scenario affiche dans les captures :

```powershell
$env:APP_MODE="demo"
py chef_personnel_agent.py
```

Le mode demo envoie successivement quatre messages afin de verifier la memorisation du nom de Badr Damou, du regime vegetarien, du refus du piment, de la limite de 20 minutes et des ingredients disponibles.

> Les reponses d'un modele generatif peuvent varier d'une execution a l'autre. Pour obtenir un resultat aussi proche que possible des captures, utilisez `llama3.2:3b` avec `OLLAMA_TEMPERATURE=0`, le meme scenario demo et la meme version du modele.

## Resultats

Les captures ci-dessous proviennent d'une execution precedente. Relancez le mode demo pour obtenir des reponses utilisant le nom de Badr Damou, puis remplacez les images si vous souhaitez actualiser les captures.

### Question 1 - Preferences alimentaires

![Question 1](images/WindowsTerminal_1.png)

### Question 2 - Memorisation de la contrainte de temps

![Question 2](images/WindowsTerminal_2.png)

### Question 3 - Proposition avec les ingredients disponibles

![Question 3](images/WindowsTerminal_3.png)

### Question 4 - Variante de recette

![Question 4](images/WindowsTerminal_4.png)
