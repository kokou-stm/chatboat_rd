V2.1 : 
# I. ChatBot (Chatbot_v2_cmd)
description
 - Le resumé du document est généré par un LLM Local et stocké dans  le path_resume_doc
 - le fichier config.env contient la liste de tous les variables globales à utiliser
 - les Tags sont sauvegardés dans un fichier json
 - Nettoyage de l'historique lorsqu'on quitte le chat
 - Filtre statique : La liste des Tags se limite à un seul tag. 

 
Ce projet implémente un **chatbot basé sur le RAG (Retrieval-Augmented Generation)** combinant :  
- **LangChain** pour la gestion du LLM et des chaînes conversationnelles,  
- **FAISS** pour l’indexation vectorielle des documents,  
- **CrossEncoder (BAAI/bge-reranker-v2-m3)** pour le reranking,  
- **Ollama** comme serveur d’inférence de modèles LLM,  
- Un système de **tags intelligents** pour filtrer la documentation pertinente.  

L’objectif est de répondre aux questions de l’utilisateur **en se basant uniquement sur la documentation disponible**, tout en conservant l’historique des conversations.  

---

##   Fonctionnalités

- **Réécriture des questions** (Query Rewriting) pour plus de clarté et précision.  
- **Filtrage intelligent via tags** (`brand_id`, `doc_cat`, `doc_type`, `module`).  
- **Récupération des paragraphes pertinents** via FAISS + reranking par CrossEncoder.  
- **Streaming des réponses** (affichage progressif du LLM).  
- **Sauvegarde et rechargement de l’historique** (JSON).  
- **Fusion multi-bases vectorielles** (plusieurs `.faiss` + `.pkl` en une seule).  
- **Retour des ressources utilisées** à la fin de chaque réponse.  

---

##  Paramètres

| Paramètre              | Description |
|-------------------------|-------------|
| `question_posee`        | Question posée par l’utilisateur |
| `history.json`          | Fichier JSON stockant l’historique des conversations |
| `resume_doc`            | Résumé de la documentation (utilisé pour le Query Rewriting) |
| `database_documents`    | Dossier contenant tous les couples `.faiss` et `.pkl` |
| `streaming`             | Active/désactive l’affichage progressif des réponses |
| `user`                  | Profil utilisateur (impacte le filtrage des tags) |
| `path_folder_db`        | Chemin vers la base de documents vectorisés |
| `threshold`             | Seuil pour la sélection de paragraphes pertinents |
| `model_llm`             | Nom du modèle LLM utilisé via Ollama |
| `embedding_model`       | Nom du modèle d’embedding HuggingFace |
| `ollama_server_url`     | URL du serveur Ollama |
| `tags`                  | Liste des tags disponibles (JSON) |

---

##   Structure des données

### Historique (`history.json`)  
Format :  

```json
[
  { "role": "human", "content": "Bonjour, je m'appelle Alice." },
  { "role": "ai", "content": "Bonjour Alice ! Comment puis-je vous aider aujourd'hui ?" }
]
```

## Base de documents (database_documents/db/)

Chaque document est stocké dans le DB_PATH(voir le fichier config.env) sous la forme :

doc_i.faiss → Paragraphes vectorisés

doc_i.pkl → Métadonnées (doc_cat, doc_type, module, brand_id, etc.)


## Fonctions principales

- **load_history(path_history)**  → Charge l’historique depuis un fichier JSON.

- **Query_Rewriting(question, history, resume_doc)** → Réécrit la question pour plus de clarté.

- **Conversation_chain(question, reponse, history)** → Ajoute une Q/R à l’historique.

- **tags_selection(tags, question_reformulee, user)** → Sélectionne les tags pertinents.

- **load_faiss_pair(base_path, embeddings)** → Charge un couple .faiss + .pkl.

- **load_all_vectorstores(db_dir, embeddings)** → Fusionne toutes les bases vectorielles.

- **make_retriever(db_dir, embedding_model)** → Crée un retriever global.

- **paragraphes_selection(tags, question, path_folder_db)** → Sélectionne et rerank les paragraphes pertinents.

- **prompt_templating(question, docs, user, historique)** → Crée le prompt final.

- **call_llm(full_prompt)** → Appelle le modèle LLM via Ollama.


## Exécution

  1. Configurer l’environnement :
  
  ```bash
  pip install -r requirements.txt

  ```
  
  2. Exécuter le script :
  ```bash
  python chatbot.py

  ```


## A Ameliorer

  - Améliorer la latence via la parallélisation.
  - Ajouter la détection automatique de la langue (langdetect).
 




# II. UploadFile

### Description: 
Ce script permet d'**uploader des documents avec leurs métadonnées** et de les convertir en **base de données vectorielle** (FAISS).  
Il inclut également une fonctionnalité pour **supprimer** les documents obsolètes de la base.


## Fonctionnalités

- Upload de documents (PDF, DOCX, CSV, TXT, XLSX) vers une base vectorielle FAISS.
- Association automatique de **métadonnées** aux documents.
- Mise à jour automatique du fichier **tags.json** si de nouveaux tags apparaissent.
- Suppression des documents (et leurs index `.faiss` et `.pkl`) de la base vectorielle.
- Vérifie lors du upload si le document existe déjà, si oui, il ne le charge pas
- Logs optionnels pour suivre le processus de vectorisation.


##  Paramètres

| Paramètre        | Description |
|------------------|-------------|
| `--src_file_id`  | Chemin du fichier à ajouter ou supprimer (**requis pour upload/suppression**). |
| `--tag_list_file`| Chemin vers le fichier `tags.json` : **Optionnel** (par défaut: variable d’environnement `TAG_PATH`). |
| `--tag_list`     | Métadonnées associées au document. (**requis**) Format JSON : `'{ "brand_id": "...", "doc_cat": "...", "doc_type": "...", "module": "..." }'`. |
| `--db_directory` | Chemin du dossier contenant la base FAISS (`.faiss` et `.pkl`). Par défaut: `db/`. |
| `--verbose`      | Active les logs détaillés (1 = activé, 0 = Muet). |
| `--action_id`    | Action à exécuter : `upload`, `delete` ou `help`. |
| `--new_tag`      | Ajout de nouveaux tags non présents dans `tags.json`. |


##  Sorties

- `*.faiss` → Index vectoriel du document.
- `*.pkl` → Métadonnées associées au document.
- `tags.json` → Mis à jour si de nouveaux tags apparaissent.


## Fonctions principales

- **`check_file(src_file_id, db_directory)`**  
  Vérifie si le document existe déjà dans la base.

- **`update_tags_file(tags, tag_list_file)`**  
  Met à jour `tags.json` avec les nouveaux tags.

- **`add_tags_to_documents(documents, tags)`**  
  Associe les métadonnées aux documents vectorisés.

- **`delete_database(name, db_directory, file_ext)`**  
  Supprime les fichiers `.faiss` et `.pkl` associés au document.

- **`excecute_commandes(src_file_id, tag_list_file, tag_list, verbose=None)`**  
  Gère les commandes : upload, suppression et affichage d’aide.



##  Exemples d’utilisation

###  Upload d’un document
```bash
 python upload_doc.py \
  --action_id upload \
  --src_file_id /home/snype/core/data/doc_snype/Snype_UnratedUsage_BusinessRules_Airtel_v20230704.xlsx \
  --tag_list '{"brand_id": "AIRTEL", "doc_type": "telecoMindDoc", "module": "UnratedUsage", "doc_cat": "business_rules"}' \
  --verbose 1 \

  ```

### Suppression d’un document

```bash
python upload_doc.py \
  --src_file_id /home/snype/core/data/doc_snype/Snype_SearchCenter_Doc_Functional_v1.docx \
  --action_id delete

  ```

## Pré-requis(bibliothèques à installer)

Demarrage du serveur ollama
```bash
ollama serve

```

```bash
pip install -r requirements.txt

```


# III.  RAG Chatbot API

Cette API fournit un chatbot basé sur le **RAG (Retrieval-Augmented Generation)**, utilisant **FastAPI**, **LangChain**, et un **LLM Ollama**.  
Elle permet à la fois des interactions classiques via **REST API** et du **streaming en temps réel via WebSocket**.

---

##  Fonctionnalités

-  Chatbot RAG avec sélection de paragraphes et génération de réponses
-  Historique de conversation avec mémoire (LangChain `ConversationBufferMemory`)
-  Support **REST API** (`/chat`)
-  Support **WebSocket** (`/ws`) avec streaming token par token
-  Gestion multi-modèles (Ollama LLM)
-  Intégration avec un moteur de recherche documentaire (retriever + reranker)
-  Templates HTML via Jinja2

---

##  Structure

.
├── api.py # Code principal FastAPI
├── Chatbot_v2.py # Fonctions locales (query_rewriting, retrieval, prompts, etc.)
├── templates/
│ └── chat.html # Interface web simple pour tester
└── README.md # Documentation

## Configurer les variables d’environnement (config.env)
  
PATH_RESUME_DOC=/home/snype/core/docs/resume.json
HISTORY_PATH=/home/snype/core/history/
TAG_PATH=/home/snype/core/tags/
PATH_FOLDER_DB=/home/snype/core/db/
DOCS_THRESHOLD=0.75
LLM_MODEL=qwen3:14b
EMBEDDING_MODEL=sentence-transformers/all-MiniLM-L6-v2
OLLAMA_SERVER_URL=http://localhost:11434/api/generate
STREAMING_MODE=False


## Lancement de l'API: 
uvicorn main:app --reload --host 0.0.0.0 --port 8000



# Visualidation
 l'interface est accessible sur http://localhost:8000

# Acces en ligne: 
- Excecuter la commande ngrok http 8000
- puis dans l'interface html, remplacer le lien `ws://127.0.0.1:8000/ws` par `wss://lien_https(sans https://)/ws`  appState.websocket = new WebSocket("ws://127.0.0.1:8000/ws"); 

