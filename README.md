# Persona

**Projet Epitech - Note obtenue : A**

Persona est un agent conversationnel de newsletter personnalisée, construit sous forme de workflow **n8n**. Un utilisateur discute en langage naturel avec un chatbot pour créer son profil (centres d'intérêt, fréquence d'envoi) ; le système génère ensuite automatiquement, à l'heure choisie par l'utilisateur, une newsletter HTML basée sur une recherche d'actualité en temps réel, puis l'envoie par email.

Le projet met l'accent sur l'orchestration d'agents LLM (extraction d'information, génération de contenu, ancrage sur des sources réelles) et sur la conception d'un pipeline d'automatisation complet, de la conversation à l'envoi programmé.

## Sommaire

- [Fonctionnement général](#fonctionnement-général)
- [Agent conversationnel et extraction d'intention](#agent-conversationnel-et-extraction-dintention)
- [Gestion du compte utilisateur](#gestion-du-compte-utilisateur)
- [Pipeline d'envoi programmé de la newsletter](#pipeline-denvoi-programmé-de-la-newsletter)
- [Modèle de données](#modèle-de-données)
- [Stack technique](#stack-technique)
- [Équipe](#équipe)

## Fonctionnement général

Le workflow s'articule autour de deux boucles indépendantes qui partagent la même table de données :

1. **Boucle conversationnelle** : un utilisateur écrit à un chatbot pour s'inscrire, modifier ses préférences, se désabonner ou supprimer ses données. Chaque message est interprété par un LLM qui en extrait une intention structurée, routée ensuite vers l'action correspondante.
2. **Boucle d'envoi programmé** : toutes les 15 minutes, un déclencheur planifié vérifie quels utilisateurs doivent recevoir leur newsletter à ce créneau, recherche l'actualité correspondant à leurs centres d'intérêt, la fait rédiger par un agent LLM, puis l'envoie par email.

## Agent conversationnel et extraction d'intention

Le point d'entrée du chat (`When chat message received`) transmet chaque message à un nœud **Information Extractor** (LangChain, modèle `openai/gpt-oss-120b` servi via Groq) qui structure la conversation libre en attributs exploitables : email, centres d'intérêt, fréquence souhaitée, intention de désabonnement, demande de suppression des données, ou commande explicite `/login`.

Un premier routage sépare les **commandes de compte** (désabonnement, suppression, connexion) du **flux d'inscription/mise à jour** :

- si l'utilisateur n'est pas encore vérifié, le bot déclenche un sous-workflow de connexion par code envoyé par email avant d'autoriser toute autre action ;
- si l'utilisateur est déjà enregistré, ses préférences (centres d'intérêt, créneau) sont mises à jour dans la table de données ;
- si l'utilisateur est nouveau, un agent LLM dédié convertit sa description en langage naturel du créneau souhaité (ex. *"tous les lundis à 11h30"*) en un couple structuré `(jour de la semaine, minutes depuis minuit)`, via un `Structured Output Parser`, avant la création de sa ligne dans la table.

Le bot répond à chaque étape par un message de confirmation adapté (compte créé, désabonné, données supprimées, accès payant requis, etc.), et boucle vers l'extracteur pour permettre une conversation continue.

## Gestion du compte utilisateur

Le workflow implémente un mini système de gestion de compte au sein même du chat :

- **Vérification** d'identité avant toute action sensible, via un sous-workflow de connexion (formulaire ou email).
- **Abonnement / désabonnement** à la newsletter sans supprimer le profil.
- **Suppression des données** sur demande explicite de l'utilisateur (droit à l'effacement).
- **Contrôle d'accès payant** : une fonctionnalité de mise à jour des préférences est conditionnée à un statut "payant", avec un message d'invitation au paiement si l'accès n'est pas autorisé.

## Pipeline d'envoi programmé de la newsletter

- Un `Schedule Trigger` (toutes les 15 minutes) calcule le jour et l'heure UTC courants, puis interroge la table de données pour trouver les utilisateurs dont le créneau (`day`, `minutes`) est atteint et qui n'ont pas encore reçu leur newsletter du jour (`emailsent = false`).
- Pour chaque utilisateur concerné, une recherche d'actualité (**Tavily API**) est effectuée sur ses centres d'intérêt.
- Un agent LLM (**Article writer agent**) rédige la newsletter en HTML strictement à partir des résultats de recherche retournés, avec des contraintes explicites de prompt pour éviter les hallucinations : maximum 3 articles, interdiction d'inventer des URLs ou des sources.
- Le HTML généré est nettoyé (suppression des balises markdown résiduelles) puis envoyé par **SMTP**.
- Un second déclencheur planifié réinitialise quotidiennement le drapeau `emailsent` de tous les utilisateurs, pour permettre l'envoi du lendemain.

## Modèle de données

Les profils utilisateurs sont persistés dans une **n8n Data Table** avec le schéma suivant :

| Colonne | Type | Rôle |
|---|---|---|
| `email` | string | identifiant utilisateur |
| `interests` | string | centres d'intérêt pour la recherche d'actualité |
| `timeframe` | string | créneau d'envoi exprimé en langage naturel |
| `day` / `minutes` | number | créneau d'envoi normalisé par l'agent LLM |
| `subscribed` | boolean | statut d'abonnement à la newsletter |
| `login` | boolean | statut de vérification du compte |
| `emailsent` | boolean | newsletter du jour déjà envoyée ou non |

## Stack technique

| Composant | Outil |
|---|---|
| Orchestration | n8n (workflow low-code) |
| Agents / extraction | LangChain for n8n, LLM `openai/gpt-oss-120b` via Groq |
| Recherche d'actualité | API Tavily |
| Persistance | n8n Data Table |
| Envoi d'email | SMTP |
| Déclencheurs | Chat trigger, Form trigger, Schedule trigger |

> Le sous-workflow de connexion (*"Login system by form"*) est référencé par ce workflow mais géré comme un workflow n8n séparé, non inclus dans ce fichier.

## Équipe

Projet réalisé en binôme à Epitech :

- Alexandre Rousselle
- Maksymilian Kusy
