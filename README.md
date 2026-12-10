# TP n°1 – DevOps : Culture DevOps & Conteneurisation avec Docker

**Microservice :** `ProductCatalog.Api` (ASP.NET Core 8 – Minimal API)
**Pile :** .NET 8, Entity Framework Core, Microsoft SQL Server 2022 (Linux), Docker, Docker Compose

---

## Structure du projet

```
product-catalog/
├── src/
│   └── ProductCatalog.Api/
│       ├── Data/AppDbContext.cs
│       ├── Models/Product.cs
│       ├── Program.cs
│       ├── appsettings.json
│       └── ProductCatalog.Api.csproj
├── .dockerignore
├── .env.example        # modèle versionné (valeurs fictives)
├── .env                # secrets locaux (non versionné)
├── .gitignore
├── compose.yaml
├── Dockerfile
└── README.md
```

## Lancement

```bash
cp .env.example .env          # puis personnaliser DB_SA_PASSWORD
docker compose up -d --build  # build de l'image + démarrage de la pile
docker compose ps             # catalog-db doit passer en (healthy)
curl -i http://localhost:5000/health
```

- Swagger : http://localhost:5000/swagger
- Arrêt : `docker compose down` (le volume `mssql-catalog-data` est conservé)

### Endpoints

| Méthode | Route | Rôle |
|---|---|---|
| GET | `/health` | Healthcheck applicatif |
| GET | `/api/products` | Liste des produits |
| POST | `/api/products` | Création d'un produit (201 Created) |

---

## Compte rendu

### 1. Mesure et observation (Measurement – CALMS)

#### Relevé `docker stats --no-stream`

| Conteneur | CPU % | Mémoire (usage / limite) | MEM % | NET I/O (reçu / émis) | BLOCK I/O (lu / écrit) | PIDS |
|---|---|---|---|---|---|---|
| `catalog-api` | 0,00 % | 72,68 MiB / 7,665 GiB | 0,93 % | 25,2 kB / 21,8 kB | 128 MB / 0 B | 27 |
| `catalog-db` | 2,29 % | 1,141 GiB / 7,665 GiB | 14,89 % | 1,61 MB / 367 kB | 1,47 GB / 119 MB | 212 |

#### Comparaison API / BD

- **Mémoire :** la BD consomme environ **16 fois plus** de RAM que l'API (1,14 GiB contre 73 MiB). SQL Server pré-alloue un *buffer pool* pour garder les pages de données en cache, alors que l'API est un processus Kestrel léger et sans état.
- **CPU :** au repos, l'API est à 0 %. La BD reste active (2,29 %) à cause de ses tâches de fond (checkpoints, agent, et le healthcheck `sqlcmd` exécuté toutes les 10 s).
- **Disque :** la BD lit 1,47 GB et écrit 119 MB (fichiers système, `.mdf`/`.ldf` dans le volume). L'API n'écrit rien sur disque (0 B) : elle est **stateless**, tout l'état est délégué à la BD.
- **Processus :** 212 PIDS pour SQL Server (moteur multi-thread) contre 27 pour l'API (threads du runtime .NET et de Kestrel).
- **Constat :** la limite affichée est la RAM totale de l'hôte (7,665 GiB), car `compose.yaml` ne reprend pas le `-m 2g` utilisé en partie 3. Il faudrait ajouter `mem_limit: 2g` au service `db` pour éviter qu'il n'accapare la mémoire de l'hôte.

#### Pourquoi la mesure est-elle importante en DevOps ?

On ne peut améliorer que ce qu'on mesure. La mesure permet de :
- **décider sur des faits** et non des impressions (dimensionnement, limites de ressources, choix d'architecture) ;
- **détecter tôt** les régressions et les anomalies (fuite mémoire, pic CPU après un déploiement) ;
- **boucler le feedback** entre Dev et Ops : chaque changement est évalué par son impact réel ;
- **piloter la fiabilité** avec des objectifs mesurables (SLO).

#### Trois métriques pour une vraie chaîne DevOps

1. **Lead time for changes** : temps entre un commit et sa mise en production (vitesse de livraison).
2. **Change failure rate** : pourcentage de déploiements qui provoquent un incident ou un rollback (qualité).
3. **MTTR (Mean Time To Recovery)** : temps moyen de rétablissement après un incident (résilience).

Ce sont trois des métriques **DORA**, avec la fréquence de déploiement. Côté exécution, on suivrait aussi la latence p95, le taux d'erreurs HTTP 5xx et la saturation CPU/mémoire.

#### Ping de port contre healthcheck applicatif

Un port ouvert prouve seulement qu'un processus **écoute**, pas que le service **fonctionne**. SQL Server ouvre son port 1433 avant d'être prêt à exécuter des requêtes ; une API peut répondre en TCP alors qu'elle a perdu sa base ou qu'elle est bloquée.

Le healthcheck applicatif teste le **comportement réel** : `SELECT 1` via `sqlcmd` pour la BD, une réponse HTTP 200 sur `/health` pour l'API. C'est critique car l'orchestrateur prend des décisions sur cette information :
- `depends_on: condition: service_healthy` ne démarre l'API que lorsque la BD **répond vraiment**, ce qui évite les erreurs de connexion au démarrage ;
- un orchestrateur (Kubernetes, load balancer) n'envoie du trafic qu'aux instances saines et redémarre celles qui ne le sont pas.

Un simple ping de port donnerait des **faux positifs** : du trafic envoyé vers un service qui échoue.

### 2. Automatisation et Lean

Le multi-stage build sépare **compilation** et **exécution** :
- L'étape `build` part de l'image `sdk:8.0`, qui contient le compilateur, MSBuild et NuGet. La compilation se fait **dans le conteneur** : la machine du développeur ou l'agent CI/CD n'a besoin que de Docker, pas du SDK .NET. Le build est **reproductible** et identique partout (plus de « ça marche sur ma machine »).
- L'étape `final` repart de l'image légère `aspnet:8.0` et ne récupère, via `COPY --from=publish`, que les binaires publiés. Le SDK, le code source et les fichiers intermédiaires (`obj/`, cache NuGet) sont **abandonnés** dans les étapes intermédiaires.

Gains en CI/CD (pilier **Lean**, élimination du gaspillage) :
- **Disque et réseau :** l'image poussée et tirée depuis le registre pèse 98,9 MB compressés au lieu de plusieurs centaines ; chaque déploiement transfère moins de données.
- **Cache des couches :** le `.csproj` est copié et restauré **avant** le reste du code. Si seules les sources changent, la couche `dotnet restore` est réutilisée et les packages ne sont pas retéléchargés.
- **Contexte de build minimal :** le `.dockerignore` exclut `bin/`, `obj/` et `.git` ; le contexte transféré ne pesait que 5,17 kB.

### 3. Sécurité : `USER app`

Par défaut, un processus dans un conteneur tourne en **root** (UID 0). La directive `USER app` exécute l'application avec un utilisateur **non privilégié**, fourni par les images .NET 8 (UID 1654).

Risque limité : si un attaquant exploite une faille de l'application (exécution de code à distance, injection, dépendance vulnérable), il obtient les droits du processus compromis. Avec `USER app`, il **ne peut pas** :
- installer des paquets ou modifier les fichiers système de l'image ;
- lire ou modifier des fichiers réservés à root ;
- exploiter facilement une faille du noyau ou du runtime pour **s'échapper du conteneur** et prendre le contrôle de l'hôte (*container escape*), car root dans le conteneur peut correspondre à root sur l'hôte.

C'est l'application du **principe du moindre privilège** : on réduit le rayon d'impact (*blast radius*) d'une compromission. L'application écoutant sur le port 8080 (> 1024), elle n'a pas besoin des droits root pour ouvrir son port.

### 4. Analyse d'images

| Image | Taille sur disque | Taille compressée |
|---|---|---|
| `mcr.microsoft.com/dotnet/sdk:8.0` | ~ 800 à 900 MB | – |
| `productcatalog-api:1.0` (image finale) | **347 MB** | **98,9 MB** |

L'image finale est **plus de 2 fois plus petite** que l'image SDK. Justification :
- elle est basée sur `aspnet:8.0`, qui ne contient que le **runtime** ASP.NET Core nécessaire à l'exécution ;
- le **SDK** (compilateur Roslyn, MSBuild, CLI NuGet, templates, outils de build), le **code source** et les **artefacts intermédiaires** restent dans les étapes `build` et `publish`, qui ne font pas partie de l'image finale ;
- seuls les fichiers produits par `dotnet publish` (la DLL de l'application et ses dépendances) sont copiés, avec `/p:UseAppHost=false` qui évite d'ajouter un exécutable natif inutile.

Conséquences : une image plus rapide à transférer et à démarrer, et une **surface d'attaque réduite**, puisqu'un attaquant ne trouve pas de compilateur ni d'outils de build dans le conteneur de production.

---

## Remarques sur l'énoncé

- Section 3.4 : la chaîne de connexion doit cibler `Server=catalog-db,1433` (nom réel du conteneur), et non `catalogdb`.
- Section 3.7 : utiliser le même nom de volume à la création et dans l'option `-v` (`mssqldata-catalog`).
- Section 4.3 : la commande correcte est `docker compose up -d --build` (deux tirets ASCII).
- Swagger : le package `Swashbuckle.AspNetCore` a été mis à jour en 9.0.6, car la version 6.6.2 ne sait pas afficher les spécifications au format OpenAPI 3.0.4.
