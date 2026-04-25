# Décisions Stratégiques Fondatrices — PRMPpro

> **Décisions de cadrage produit prises avec Touré le 25 avril 2026**
> 
> Ces décisions sont **structurelles** et impactent l'ensemble du projet. Elles doivent être respectées dans tous les documents.

---

## D-001 : Mono-utilisateur PRMP

### Décision

**Un seul utilisateur par AC : la PRMP elle-même.**

### Conséquences

#### ✅ Ce qu'on garde

- Authentification simple (email + mot de passe + 2FA)
- 1 utilisateur PRMP = 1 compte = 1 AC

#### ❌ Ce qu'on supprime

- ~~Rôles multiples~~ (Admin, PRMP suppléant, Membre COE, Lecteur, Auditeur)
- ~~Permissions granulaires~~
- ~~Délégations entre utilisateurs~~
- ~~Workflow d'approbation multi-acteur~~
- ~~Mode collaboration simultanée~~
- ~~Commentaires multi-utilisateurs~~
- ~~Historique "qui a fait quoi"~~ (toujours la PRMP)

#### 🔄 Ce qu'on simplifie

- **Validation finale** : la PRMP valide tout (pas de chaîne d'approbation intermédiaire)
- **Saisie collégiale (Doc 12 — Rapport éval PI)** : la PRMP **saisit elle-même** les notes des 4 évaluateurs A/B/C/D (qu'elle a obtenues hors plateforme via la COE physique). PRMPpro est un outil de **rédaction** et **calcul**, pas de **collaboration**.
- **Schéma BDD** : pas de table `users_roles`, pas de `permissions`, juste un `user` lié à un `autorite_contractante`
- **UI** : pas de header "rôle utilisateur", pas de switcher

#### 💡 Notes

- La PRMP **reste responsable légale** de toutes les actions tracées
- Si la PRMP change (mutation), un **transfert de compte** simple suffit (admin support PRMPpro fait le swap)
- Le concept de "compte d'AC" reste valide, mais **un seul user par AC**

---

## D-002 : Pas d'intégrations externes

### Décision

**PRMPpro est une application autonome.** Pas de connexion à SIGMaP, BCEAO, ARMP, ERP, ou autre.

### Conséquences

#### ❌ Ce qu'on supprime

- ~~Intégration SIGMaP~~ (synchronisation marchés, publication avis)
- ~~API BCEAO~~ (taux de change automatique)
- ~~Intégration ARMP~~ (transmission contrôle a priori)
- ~~Connecteurs ERP~~ (SAGE, Odoo, IRIS)
- ~~SSO Google Workspace gouvernemental~~

#### 🔄 Ce qu'on remplace

##### Pour les taux de change BCEAO (utilisé par Doc 13)
- **Solution V1** : table `taux_change` mise à jour **manuellement** par la PRMP, ou table de référence pré-remplie (mise à jour mensuelle par admin support)
- **UI** : champ de saisie pour les taux dans le wizard d'évaluation Doc 13

##### Pour SIGMaP (publication des avis)
- **Solution V1** : la PRMP **télécharge le PDF** depuis PRMPpro et **publie elle-même** sur SIGMaP via copier-coller / upload manuel
- **PRMPpro génère le PDF prêt à publier**, mais **n'envoie rien automatiquement**

##### Pour ARMP (contrôle a priori)
- **Solution V1** : la PRMP **télécharge le DOCX/PDF** et **transmet elle-même** à la CCMP/DDCMP/DNCMP par les canaux usuels (mail, courrier physique)
- **PRMPpro trace** que le document a été "envoyé pour contrôle" (date, organe), mais **n'envoie rien automatiquement**

#### 💡 Notes stratégiques

- **Avantage** : zéro dépendance externe, pas de risque de panne d'intégration, démarrage rapide
- **Avantage commercial** : si SIGMaP a une panne, PRMPpro continue de fonctionner
- **V1.5 ou V2** : intégrations possibles **après validation du marché** et signature de partenariats officiels (avec ARMP notamment)
- **Argumentaire commercial** : "PRMPpro vous prépare TOUT, vous n'avez plus qu'à uploader/imprimer"

---

## D-003 : Conséquences sur l'architecture

### Schéma de données simplifié

```
Avant (multi-utilisateurs + intégrations) :
- 25-30 tables principales
- 8-10 tables de jonction users/roles
- Connecteurs API externes
- Tables de cache pour synchronisations

Après (mono-utilisateur + autonome) :
- 18-22 tables principales (allégement majeur)
- 1 table users (simple)
- Aucun connecteur externe
- Aucune table de synchronisation
```

### Modules simplifiés

| Module | Avant | Après |
|---|---|---|
| **MT1 - Gestion utilisateurs** | 7 rôles, permissions matricielles, délégations | **1 user / AC, point.** |
| **MT2 - Intégrations externes** | SIGMaP + BCEAO + ARMP + ERP | **Module supprimé** |
| **MT3 - Notifications** | Email + In-app + WhatsApp + SMS | **Email + In-app** (V1) |

### Gain de temps de développement

Estimation : **-2 mois de dev** sur les 12 mois prévus en éliminant ces complexités.

→ Réinjection possible dans :
- Plus de polish UX/UI
- Plus de tests sur les 14 documents-types
- Plus de feature engineering sur les agents IA
- Buffer pour aléas

---

## D-004 : Conséquences UX

### Interface plus simple

- **Pas de gestion d'équipe** dans les paramètres
- **Pas de partage de documents** entre utilisateurs (la PRMP télécharge et partage par email manuellement si besoin)
- **Pas de notifications "untel a validé"** (toutes les actions sont du même user)
- **Pas de "mes tâches" vs "tâches assignées"** (juste "mes marchés en cours")

### Workflows allégés

Exemple — Validation d'un PPM :

**Avant** (multi-utilisateurs) :
```
PRMP suppléant rédige → Membre COE révise → PRMP titulaire valide
```

**Après** (mono-user) :
```
PRMP rédige et valide
```

### Pas de "boîte de réception" multi-acteurs

Pas de système type "approbations en attente" pour différents profils. La PRMP voit juste "mes marchés" et leurs états.

---

## D-005 : Implications sur le modèle économique

### Pricing révisé

L'argument "multi-utilisateurs" disparaît du pricing :

| Tier | Avant (avec utilisateurs multiples) | Après (mono-PRMP) |
|---|---|---|
| Starter | 5 utilisateurs max — 35 000 FCFA | **1 PRMP — 35 000 FCFA** (volume marchés/an seul critère) |
| Standard | 15 utilisateurs max — 95 000 FCFA | **1 PRMP — 95 000 FCFA** (+ Pack PI + Outputs) |
| Premium | Illimités — 250 000 FCFA | **1 PRMP — 250 000 FCFA** (+ archivage 10 ans + support 4h + SLA) |

**Critères de différenciation des tiers** (mis à jour) :

| Critère | Starter | Standard | Premium |
|---|---|---|---|
| **Volume marchés/an** | 50 | 200 | Illimité |
| **Documents couverts** | DAO/DRP/DC + PV ouverture | + PI complet + Rapports éval | + Avenants + Réceptions |
| **Archivage** | 2 ans | 5 ans | 10 ans + export annuel |
| **Assistant IA** | Basique | Avancé (mémoire) | Avancé + suggestions proactives |
| **Support** | Email 48h | Prioritaire 24h | Dédié 4h + SLA 99,5 % |
| **Formations** | Self-service | 2/an | 4/an + sur site |

**Pas de palier "multi-utilisateurs"** car on en a plus.

---

## D-006 : Cas particulier — la COE et l'évaluation des offres PI

### Problématique métier

L'évaluation des Prestations Intellectuelles **(Doc 12)** exige réglementairement **4 évaluateurs collégiaux (A/B/C/D)** qui notent indépendamment.

### Solution mono-utilisateur

La PRMP **collecte les notes manuellement** auprès des 4 évaluateurs (réunion COE physique, mails, fichiers Excel) et **les saisit elle-même** dans PRMPpro.

PRMPpro :
- Fournit un **template Excel à distribuer** aux 4 évaluateurs (pré-rempli avec barème)
- Permet à la PRMP de **saisir les 4 notes** dans un même formulaire
- **Calcule automatiquement** la note moyenne, détecte les écarts substantiels, génère le rapport

PRMPpro **n'a pas besoin** de gérer 4 utilisateurs distincts pour faire fonctionner le module. La collégialité reste **humaine et hors plateforme**.

### Avantage

- Workflow simple
- Pas de gestion de comptes pour les évaluateurs (qui sont souvent externes ou ad-hoc)
- La PRMP reste l'**autorité unique** de la saisie

---

## D-007 : Validation finale de ces décisions

| Décision | Validée par Touré | Date | Impact projet |
|---|---|---|---|
| D-001 Mono-utilisateur PRMP | ✅ | 25 avril 2026 | -1,5 mois dev |
| D-002 Pas d'intégrations externes | ✅ | 25 avril 2026 | -0,5 mois dev |
| **Total gain estimé** | | | **-2 mois dev** |

Ces 2 mois libérés seront réalloués à :
- Buffer aléas (1 mois)
- Polish UX et tests (1 mois)

---

## Application immédiate

Tous les documents du package sont mis à jour pour intégrer ces décisions :

- ✅ `00-README-INDEX.md` — déjà OK (mentionne 1 PRMP)
- ✅ `01-vision-business.md` — pricing à ajuster (D-005)
- 🔄 `02-cahier-des-charges-fonctionnel.md` — **à mettre à jour** (sections MT1, MT2, MT3, M07 EF-M07-7)
- 📝 `03-specifications-fonctionnelles.md` — à rédiger en respectant ces décisions
- 📝 `04-architecture-technique.md` — à rédiger sans connecteurs externes
- 📝 `05-modele-donnees.md` — schéma simplifié sans rôles
- 📝 `06-architecture-agents-IA.md` — à rédiger
- 📝 `07-planning-detaille.md` — gain de 2 mois à intégrer
- 📝 `08-organisation-projet.md` — KPIs adaptés au solo
- 📝 `09-glossaire-corpus.md` — à rédiger

---

*Fin du document de décisions stratégiques fondatrices. Document évolutif : ajouter ici toute nouvelle décision structurelle prise pendant le projet.*
