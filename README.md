# Veille Technologique Automatisée — N8N + Discord

Système de veille technologique automatisé qui récupère des articles tech depuis des flux RSS et des rapports générés par IA, puis les publie automatiquement dans un salon Discord.

## Architecture

Le projet se compose de deux workflows N8N complémentaires :

### Phase 1 — Veille RSS → Discord

Collecte automatique d'articles depuis 8 flux RSS francophones et anglophones, filtrage des articles récents (< 24h), formatage et envoi dans Discord sous forme d'Embeds structurés.

```
Schedule Trigger (8h00)
    ↓
Lecture RSS (x8 sources en parallèle)
    ↓
Fusion (Merge Append)
    ↓
Filtre temporel (< 24h)
    ↓
Formatage (Code JavaScript)
    ↓
Construction Embeds par lots de 10
    ↓
Boucle : HTTP POST Discord → Wait 2s
```

**Sources RSS :**
- silicon.fr — Data & IA
- lemondeinformatique.fr — Intelligence Artificielle
- stat4decision.com — Data Science & ML
- blog.octo.com — Tech & Data
- lebigdata.fr — Big Data & IA
- korben.info — Tech & Cybersécurité
- medium.com/tag/data-engineering
- towardsdatascience.com
- practicaldataengineering.substack.com

### Phase 2 — Tavily + Groq → Discord

Recherche web en temps réel via Tavily, analyse et sélection des 5 articles les plus importants par un LLM (Groq), puis envoi dans Discord sous forme d'Embeds classés par niveau d'importance stratégique.

```
Schedule Trigger (9h00)
    ↓
HTTP Request → Tavily (recherche web IA/Data/MLOps)
    ↓
Code (formatage résultats Tavily)
    ↓
HTTP Request → Groq (LLM llama-3.3-70b-versatile)
    ↓
Code (parsing réponse structurée)
    ↓
HTTP POST Discord (Embeds colorés par importance)
```

**Niveaux d'importance :**
- 🔴 CRITIQUE — Actualité majeure nécessitant une attention immédiate
- 🟡 HAUTE — Développement significatif dans le domaine
- 🔵 MOYENNE — Information utile pour la veille

## Prérequis

- Docker et Docker Compose installés
- Un serveur Discord avec un Webhook configuré
- (Phase 2) Clé API Tavily — https://app.tavily.com
- (Phase 2) Clé API Groq — https://console.groq.com

## Installation

### 1. Cloner le repo

```bash
git clone https://github.com/VOTRE_USERNAME/veille-tech-n8n.git
cd veille-tech-n8n
```

### 2. Lancer N8N

```bash
docker compose up -d
```

N8N sera accessible sur http://localhost:5678

### 3. Créer un compte admin

Au premier lancement, N8N demande de créer un compte administrateur.

### 4. Importer les workflows

Pour chaque workflow :
1. Dans N8N, cliquer sur **"Add workflow"**
2. Cliquer sur les **3 points (...)** en haut à droite
3. Sélectionner **"Import from file"**
4. Charger le fichier JSON correspondant depuis le dossier `workflows/`

### 5. Configurer les credentials

**Phase 1 :**
- Remplacer l'URL du Webhook Discord dans le nœud HTTP Request

**Phase 2 :**
- Ajouter la clé API Tavily dans le nœud HTTP Request Tavily
- Ajouter la clé API Groq dans le header Authorization du nœud HTTP Request Groq
- Remplacer l'URL du Webhook Discord

## Structure du projet

```
veille-tech-n8n/
├── docker-compose.yml              # Configuration Docker pour N8N
├── README.md                       # Documentation du projet
├── workflows/
│   ├── workflow-rss-discord.json   # Workflow Phase 1 (RSS → Discord)
│   └── workflow-llm-discord.json   # Workflow Phase 2 (Tavily + Groq → Discord)
└── screenshots/
    ├── discord-rss.png             # Capture Discord Phase 1
    └── discord-llm.png            # Capture Discord Phase 2
```

## Détails techniques

### Filtre temporel (Phase 1)

Le filtre utilise Luxon (intégré dans N8N) pour comparer la date de publication de chaque article avec `now - 24h` :

```
{{ DateTime.fromISO($json.isoDate) > DateTime.now().minus({hours: 24}) }}
```

### Gestion du rate-limiting Discord

Discord limite les requêtes webhook à environ 30 par minute. Le workflow Phase 1 utilise un nœud Wait de 2 secondes entre chaque envoi par lot de 10 embeds pour respecter cette limite.

### Prompt structuré (Phase 2)

Le LLM reçoit un prompt qui force une réponse dans un format parsable avec des délimiteurs `---ARTICLE---` / `---FIN---`. Ce format est ensuite parsé en JavaScript pour construire les Embeds Discord.

### Optimisation des tokens (Phase 2)

- Maximum 15 articles envoyés au LLM pour respecter les quotas gratuits
- Résumés tronqués à 80 caractères en entrée
- Le LLM sélectionne les 5 articles les plus pertinents

## Technologies utilisées

| Outil | Rôle |
|-------|------|
| N8N | Orchestration des workflows |
| Docker Compose | Déploiement et persistance |
| Discord Webhooks | Canal de diffusion |
| Tavily API | Recherche web en temps réel |
| Groq API | Analyse IA (LLaMA 3.3 70B) |
| OpenRouter | Alternative LLM (Phase 2 variante) |

## Questions fréquentes (soutenance)

**Pourquoi avoir choisi ce modèle sur Groq ?**
LLaMA 3.3 70B est le modèle gratuit le plus puissant disponible sur Groq. Il offre un excellent rapport qualité/coût pour de l'analyse de texte structurée.

**Comment fonctionne le filtre temporel ?**
Il compare la date ISO de chaque article avec l'heure actuelle moins 24 heures via la librairie Luxon intégrée dans N8N.

**Que se passe-t-il si un flux RSS est indisponible ?**
Les autres flux continuent de fonctionner normalement. N8N exécute les nœuds RSS en parallèle et le Merge Append récupère ce qui est disponible.

**Comment est géré le rate-limiting Discord ?**
Via un nœud Wait de 2 secondes entre chaque envoi et un regroupement des articles par lots de 10 embeds maximum.

**Quelle différence entre les deux workflows en termes de fiabilité des sources ?**
La Phase 1 s'appuie sur des sources directes (flux RSS = contenu vérifié des blogs). La Phase 2 utilise Tavily pour la recherche web (sources vérifiables) puis Groq pour l'analyse, ce qui peut introduire des biais dans la sélection et le résumé.

## Auteur

Projet réalisé dans le cadre d'une formation Data Analyst / Data Engineer.
