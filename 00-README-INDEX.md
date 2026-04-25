# PRMPpro — Package Cahier des Charges Complet

> **Point d'entrée du projet pour Claude Code et tout intervenant**
> Version 1.0 — Avril 2026 — Préparé pour développement Claude Code solo

---

## Pour Claude Code : ordre de lecture recommandé

Si tu es Claude Code et que tu démarres une session sur ce projet, **lis les fichiers dans l'ordre suivant** :

| # | Fichier | Pourquoi le lire | Temps |
|---|---|---|---|
| 1 | `00-README-INDEX.md` (ce fichier) | Vue d'ensemble du package | 5 min |
| 2 | `01-vision-business.md` | Comprendre le **POURQUOI** (marché, valeur, modèle) | 10 min |
| 3 | `02-cahier-des-charges-fonctionnel.md` | Comprendre le **QUOI** (10 modules) | 20 min |
| 4 | `03-specifications-fonctionnelles.md` | Comprendre le **COMMENT** côté utilisateur (parcours, UX) | 25 min |
| 5 | `04-architecture-technique.md` | Comprendre la **STACK** technique | 15 min |
| 6 | `05-modele-donnees.md` | Schémas PostgreSQL + base vectorielle | 15 min |
| 7 | `06-architecture-agents-IA.md` | Les 31 agents IA + orchestration | 20 min |
| 8 | `07-planning-detaille.md` | Le **QUAND** (12 mois en sprints) | 15 min |
| 9 | `08-organisation-projet.md` | Le **COMMENT** côté projet (méthodes, KPIs) | 10 min |
| 10 | `09-glossaire-corpus.md` | Lexique métier + index corpus existant | 5 min |

**Temps total de prise en main : ~2h10 de lecture attentive.**

---

## Contexte du projet

### Qui

**Touré** — entrepreneur béninois solo, dev Claude Code, intersection AI/SaaS/marchés publics.

### Quoi

**PRMPpro** — SaaS IA-natif pour automatiser, sécuriser et fluidifier le cycle complet de la commande publique au Bénin (loi n°2020-26 du 29 septembre 2020).

### Pour qui

Les **Personnes Responsables des Marchés Publics (PRMP)** des **274+ autorités contractantes du Bénin** :
- Ministères et services centraux
- Collectivités territoriales (mairies, conseils départementaux)
- Établissements publics et hôpitaux
- Sociétés et offices publics

### Quand

**Avril 2026 — Mars/Mai 2027** : 12 mois de développement solo Claude Code, V1 livrée.

### Comment

- **Stack** : Next.js 14 + FastAPI + Supabase + Claude Sonnet 4 + TipTap + Handsontable
- **Architecture** : 31 agents IA spécialisés + RAG (Retrieval-Augmented Generation) + base vectorielle pgvector
- **Méthode** : Sprints de 2 semaines avec Claude Code, déploiement continu
- **Périmètre V1 max** : Pack T/F/S complet (DAO/DRP/DC/Préqualif/Rapports éval) + Pack PI complet (Présélection/DP/DRP/Rapports éval)

---

## État actuel des actifs (avril 2026)

### ✅ Acquis (à valoriser dans le projet)

| Asset | Description | Volume |
|---|---|---|
| **Corpus métier** | 20 fiches procédure complètes en `.md` (corpus 20 procédures ARMP 2023) | ~13 000 lignes |
| **13 spécifications documents-types** | Spec d'automatisation par document ARMP officiel | ~9 500 lignes |
| **Corpus juridique transversal** | 27 règles métier cristallisées avec base légale | Document YAML |
| **Architecture identifiée** | 31 agents IA + 7 modules transversaux + DocumentPolymorphicEngine | Documenté |
| **Documents-types ARMP officiels** | 14 fichiers DOCX/RTF officiels ARMP | Sources brutes |
| **Manuels et textes** | Code marchés publics + manuels procédures + check-lists ARMP + référentiel d'audit | PDF |
| **Études marché** | Business plan, étude concurrence, pricing 3 tiers (mars 2026) | Document |

### ❌ À construire (cœur du projet)

| Manque | Description |
|---|---|
| **Code source applicatif** | Backend FastAPI + Frontend Next.js |
| **Base de données** | Schémas PostgreSQL + extensions pgvector |
| **Agents IA** | Implémentation des 31 agents avec prompts + orchestration |
| **Configurations YAML** | Footnotes/placeholders/blocs conditionnels par document |
| **Pipeline de génération DOCX** | Skill docx + DocumentPolymorphicEngine + 7 modules |
| **UI/UX** | Mini-Excel (Handsontable), Mini-Word (TipTap), 60+ écrans |
| **Workflows procéduraux** | Modélisation complète des 20 procédures + transitions |
| **Tests et déploiement** | Tests unitaires + E2E + CI/CD + observabilité |

---

## Périmètre V1 (Pack maximal)

### Modules fonctionnels (les 10 piliers)

1. **Module PPM** — Génération assistée du PPM à partir d'un PTAB
2. **Module Conformité PPM** — Analyse et conseils
3. **Module Arrimage PTAB↔PPM** — Tableau réglementaire
4. **Module Avis Général** — Génération automatique
5. **Module Mini-Office** — Mini-Excel + Mini-Word intégrés
6. **Module Workflows** — Suivi procédural pour 20 procédures
7. **Module Génération DAO/Rapports** — 14 documents-types ARMP
8. **Module Archivage** — Légal + horodaté + traçable
9. **Module Dashboard** — Indicateurs + pilotage
10. **Module Assistant IA** — Copilote conversationnel omniprésent

### Documents pris en charge (14 documents-types ARMP)

- ✅ Inputs T/F/S : DAO Travaux, DAO Services, DAO Fournitures, Préqualification, DRP Travaux, DRP F/S, DC F/S, DC Travaux
- ✅ Inputs PI : Présélection PI, DP PI, DRP-PI
- ✅ Outputs : Rapport éval PI, Rapport éval T/F/S
- ✅ Utilitaire : Fiche de retrait

### Procédures supportées (20 procédures du corpus métier)

T/F/S : AOO, AOP, AOR, DRP-T/F/S, DC-T/F/S
PI : SFQC, SFQ, SMC, SCBD, SQC, SCI, SED, DRP-PI, DC-PI, CPF-PI

---

## Modèle économique cible (V1)

| Tier | Cible | Prix mensuel HT | Documents |
|---|---|---|---|
| **Starter** | Petites AC (< 10 marchés/an) | 35 000 FCFA | DAO/DRP/DC + PV |
| **Standard** | AC moyennes (10-50 marchés/an) | 95 000 FCFA | + PI complet + Rapports éval |
| **Premium** | Grandes AC, ministères, projets PTF | 250 000 FCFA | + Multi-utilisateurs + API + support prioritaire |

Référence : business plan complet de mars 2026 (voir `09-glossaire-corpus.md`).

---

## Comment utiliser ce package avec Claude Code

### Démarrage d'une session Claude Code

```
1. Naviguer dans le dossier prmppro-cahier-des-charges/
2. Lire 00-README-INDEX.md (5 min)
3. Lire 01-vision-business.md (vision)
4. Lire le fichier correspondant à la tâche en cours
5. Référencer le corpus existant si besoin (~/prmp-corpus/)
```

### Convention CLAUDE.md à créer dans la racine du repo

Le fichier `CLAUDE.md` à la racine du dépôt PRMPpro doit pointer vers ce package en disant :

```markdown
# CLAUDE.md — Source de vérité du projet PRMPpro

Avant toute action, lis :
- ./prmppro-cahier-des-charges/00-README-INDEX.md
- ./prmppro-cahier-des-charges/04-architecture-technique.md
- ./prmppro-cahier-des-charges/06-architecture-agents-IA.md

Pour ta tâche actuelle, charge en plus :
- Le sprint en cours dans ./prmppro-cahier-des-charges/07-planning-detaille.md
- Les spécifications documents-types correspondantes dans ../prmp-corpus/specifications/
- Les fiches métier dans ../prmp-corpus/procedures/
```

### Tâches scopées

Ne demande **JAMAIS à Claude Code** « fais le module PPM ». Découpe en tâches de 30-90 minutes :

✅ Bonnes tâches scopées :
- « Implémente le schéma PostgreSQL pour la table `marche` selon `05-modele-donnees.md` lignes 120-180 »
- « Crée l'agent `agent-extracteur-tdr-travaux` selon `06-architecture-agents-IA.md` agent #4 »
- « Implémente le calculateur OAB selon spec `prmp-corpus/specifications/13-rapport-eval-TFS-specification-agent.md` »

❌ Mauvaises tâches non scopées :
- « Fais le backend »
- « Code la partie IA »
- « Crée le frontend »

---

## Convention de nommage des fichiers

| Préfixe | Type de fichier |
|---|---|
| `00-` | Index et méta |
| `01-` | Vision, marché, business |
| `02-` | Cahier des charges (QUOI) |
| `03-` | Spécifications fonctionnelles (COMMENT user) |
| `04-` | Architecture technique (STACK) |
| `05-` | Modèle de données |
| `06-` | Architecture IA |
| `07-` | Planning |
| `08-` | Organisation |
| `09-` | Glossaire / Corpus |

---

## Index rapide (table des matières unifiée)

### Aller à...

- **Marché et concurrence** → `01-vision-business.md` §3
- **Liste des 10 modules fonctionnels** → `02-cahier-des-charges-fonctionnel.md` §1
- **Parcours utilisateur PRMP** → `03-specifications-fonctionnelles.md` §2
- **Stack technique** → `04-architecture-technique.md` §1
- **Schéma PostgreSQL** → `05-modele-donnees.md` §3
- **Liste des 31 agents** → `06-architecture-agents-IA.md` §2
- **Sprint en cours** → `07-planning-detaille.md` (chercher la date du jour)
- **KPIs projet** → `08-organisation-projet.md` §5
- **Acronymes ARMP** → `09-glossaire-corpus.md` §1
- **Corpus existant à réutiliser** → `09-glossaire-corpus.md` §3

---

## Avertissement sur le périmètre V1 maximal en solo

**Honnêteté réaliste** : un dev solo, même augmenté de Claude Code, sur 12 mois, sur un produit aussi ambitieux que PRMPpro, c'est **tendu**. Le planning prévoit explicitement :

- Des **paliers de livraison incrémentaux** (Mois 4 = MVP démontrable, Mois 8 = V1 béta, Mois 12 = V1 finale)
- Des **points de décision** (bascule, recalibrage, recrutement)
- Un **mode dégradé** si Pack PI doit être reporté en V1.5 (Mois 13-15)

**Le planning détaillé en `07-planning-detaille.md` documente ces options.**

---

## Liens externes utiles (Claude Code peut les ouvrir)

- **Loi n°2020-26 du 29/09/2020** : Code des marchés publics du Bénin
- **Décret n°2020-602 du 23/12/2020** : Documents-types
- **Décret n°2020-605 du 23/12/2020** : Modalités sollicitation de prix
- **Décret n°2020-600 du 23/12/2020** : Seuils
- **Loi n°2020-03 du 20/03/2020** : MPME
- **Directives UEMOA** n°4 et n°5 (procédures + organes de régulation)
- **Site ARMP** : www.armp.bj
- **SIGMaP** : système intégré de gestion des marchés publics du Bénin

---

*Fin du README. Pour démarrer, ouvrir `01-vision-business.md`.*
