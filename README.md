# 🏝️ Archipel

> *Une intelligence collective locale construite à partir de machines modestes.*

---

## Pourquoi Archipel existe

La plupart des projets d'intelligence artificielle cherchent à construire un modèle plus gros.

Archipel explore une autre question :

> Que se passe-t-il quand plusieurs intelligences imparfaites collaborent pendant des mois sur les mêmes informations ?

Archipel n'est pas un agent.

Archipel n'est pas un framework multi-agents.

Archipel est un réseau vivant de machines spécialisées.

Chaque machine possède :

* son propre modèle
* sa propre mémoire
* sa propre temporalité
* son propre rôle

Aucune ne comprend le monde à elle seule.

Ensemble, elles construisent une compréhension collective.

---

# 🌐 Les Trois Nœuds

Archipel repose sur trois rôles fondamentaux.

## 🟡 Le Veilleur

Le Veilleur observe.

Il surveille :

* flux RSS
* chaînes YouTube
* sites web
* événements détectés

Il ne cherche pas à comprendre profondément.

Il cherche à remarquer.

Sa mission :

> Ne rien laisser passer.

---

## 🔵 Le Penseur

Le Penseur interprète.

Lorsqu'un sujet semble important :

* il enquête
* il croise les sources
* il produit des synthèses
* il construit des hypothèses

Sa mission :

> Comprendre ce qui mérite réellement l'attention.

---

## 🟢 Le Mémorialiste

Le Mémorialiste se souvient.

Il archive :

* articles
* analyses
* débats
* briefings
* vidéos

Mais surtout :

il observe leur évolution dans le temps.

Sa mission :

> Comprendre comment le monde change.

---

# 🧠 Une architecture inspirée du cerveau

Le Veilleur ressemble aux sens.

Le Penseur ressemble au cortex.

Le Mémorialiste ressemble à l'hippocampe.

Archipel ne cherche pas à reproduire l'intelligence humaine.

Mais il s'inspire d'une idée simple :

l'intelligence n'est pas seulement le raisonnement.

L'intelligence est aussi :

* l'attention
* la mémoire
* la comparaison
* l'oubli

---

# ⚡ MVP

Le MVP d'Archipel est volontairement minimal.

```
Veilleur
    │
    ▼
Collecte RSS
    │
    ▼
Penseur
    │
    ▼
Synthèse quotidienne
    │
    ▼
Mémorialiste
    │
    ▼
Archive + contexte historique
    │
    ▼
Nova-Atlas
```

Objectif :

produire chaque matin un briefing enrichi automatiquement.

Pas de débats.

Pas de personnalités.

Pas de graphes.

Pas de mémoire distribuée.

Juste :

trois machines qui collaborent.

---

# 🖥️ Infrastructure actuelle

## Penseur

Ryzen 1600AF + GTX 1650 Super

Modèle principal :

Qwen3.6 35B A3B

Responsabilités :

* raisonnement
* synthèse
* analyse approfondie

---

## Veilleur

Nitro AN515 + GTX 1050

Responsabilités :

* surveillance continue
* ingestion RSS
* ingestion YouTube
* détection de tendances

---

## Mémorialiste

Vivobook Ryzen 5500U

Responsabilités :

* archivage
* indexation
* recherche
* mémoire longue

---

# 🔄 Premier workflow

06:00

Le Veilleur collecte les informations de la nuit.

↓

Le Mémorialiste retrouve les événements similaires du passé.

↓

Le Penseur rédige une synthèse.

↓

Nova-Atlas transforme la synthèse en émission radio.

↓

Le briefing est archivé.

Tous les jours.

Sans intervention humaine.

---

# 🎯 Ce qui rend Archipel différent

Archipel ne cherche pas à répondre à des questions.

Archipel cherche à développer une mémoire.

Un LLM sait beaucoup de choses.

Mais il ne sait pas ce qu'il pensait il y a trois semaines.

Le Mémorialiste, lui, le sait.

Avec le temps, Archipel devient moins un assistant et davantage un observateur de long terme.

---

# 🔮 Vision

Aujourd'hui :

trois machines.

Demain :

un réseau.

Chaque nœud pourrait appartenir à une personne différente.

Chaque participant apporterait :

* sa mémoire
* ses sources
* ses centres d'intérêt
* ses modèles

Archipel deviendrait alors une intelligence fédérée.

Pas un modèle géant.

Un collectif.

---

# 🗺️ ROADMAP

## Phase 0 — Faire parler les machines

Objectif :

Créer un réseau fonctionnel.

### À faire

* API FastAPI minimale
* Health checks
* Task routing
* Client HTTP async
* Configuration Tailscale

### Succès

Les trois nœuds répondent aux requêtes.

---

## Phase 1 — Le Premier Briefing

Objectif :

Créer un briefing quotidien automatique.

### À faire

* RSS
* Déduplication
* Résumés
* Archivage
* Diffusion Nova-Atlas

### Succès

Un briefing est produit chaque matin sans intervention humaine.

---

## Phase 2 — La Mémoire

Objectif :

Donner au système une notion du passé.

### À faire

* SQLite
* FTS5
* Indexation
* Recherche sémantique
* Historique par sujet

### Succès

Le système peut répondre :

> Que savons-nous sur ce sujet depuis deux semaines ?

---

## Phase 3 — Les Tendances

Objectif :

Détecter les changements.

### À faire

* Comptage thématique
* Évolution temporelle
* Alertes automatiques
* Corrélations

### Succès

Le système détecte seul les sujets émergents.

---

## Phase 4 — Les Débats

Objectif :

Introduire plusieurs points de vue.

### À faire

* Intégration Arena
* Génération d'arguments
* Arbitrage
* Archivage des débats

### Succès

Chaque semaine, un débat autonome est produit.

---

## Phase 5 — La Mémoire Compressée

Objectif :

Explorer les idées de Mnemo.

### À faire

* Résumés hiérarchiques
* Compression de connaissances
* Reconstruction à la demande
* Expériences de compression sémantique

### Succès

Le réseau conserve plusieurs années de mémoire sans croissance linéaire du stockage.

---

## Phase 6 — Le Graphe Vivant

Objectif :

Construire une représentation relationnelle du savoir.

### À faire

* Graphe de concepts
* Relations dynamiques
* Évolution des liens
* Navigation interactive

### Succès

Le système peut expliquer pourquoi deux sujets sont liés.

---

## Phase 7 — Fédération

Objectif :

Ajouter d'autres participants.

### À faire

* Nœuds distants
* Mémoires privées
* Partage de synthèses
* Authentification

### Succès

Plusieurs personnes contribuent à une intelligence collective commune.

---

## Phase 8 — Autonomie

Objectif :

Fonctionnement continu.

### À faire

* Auto-réparation
* Rééquilibrage de charge
* Reprise après panne
* Monitoring complet

### Succès

Archipel fonctionne plusieurs semaines sans intervention humaine.

---

## Phase 9 — Archéologie des idées

Objectif :

Mesurer les prédictions du réseau.

### À faire

* Extraction automatique des prédictions
* Vérification périodique
* Historique de fiabilité
* Mémoire des erreurs

### Succès

Le réseau peut dire :

> Voici ce que nous pensions il y a six mois, et voici ce qui s'est réellement produit.

---

## Phase 10 — L'Archipel

Objectif final.

Passer d'un système qui répond à des questions à un système qui développe une culture.

Le réseau :

* observe
* se souvient
* compare
* débat
* raconte

et construit progressivement sa propre mémoire du monde.

---

*"L'intelligence n'est pas seulement la capacité de répondre. C'est la capacité de se souvenir."*
