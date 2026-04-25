# 02 — Cahier des Charges Fonctionnel

> **Le QUOI** : description détaillée des 10 modules fonctionnels de PRMPpro.

---

## Préambule

Ce document définit **ce que** PRMPpro doit faire, **du point de vue fonctionnel**. Il ne préjuge pas du **COMMENT** technique (voir `04-architecture-technique.md`) ni du **COMMENT côté utilisateur** (voir `03-specifications-fonctionnelles.md`).

### Conventions

- **Exigences fonctionnelles** notées `EF-XX-Y` (XX = numéro module, Y = numéro exigence)
- **Niveaux de priorité MoSCoW** :
  - **M** = Must Have (V1 obligatoire)
  - **S** = Should Have (V1 souhaité)
  - **C** = Could Have (V1.5)
  - **W** = Won't Have (V2 ou jamais)

---

## 1. Vue d'ensemble : les 10 modules fonctionnels

```
┌────────────────────────────────────────────────────────────────────┐
│                        PRMPpro V1                                   │
├────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  M01. PPM (Plan de Passation des Marchés)                          │
│  M02. Conformité PPM                                                │
│  M03. Arrimage PTAB ↔ PPM                                           │
│  M04. Avis Général                                                  │
│  M05. Mini-Office (Excel + Word)                                    │
│  M06. Workflows procéduraux                                         │
│  M07. Génération DAO/DRP/DC + Rapports d'évaluation                │
│  M08. Archivage légal                                               │
│  M09. Dashboard et pilotage                                         │
│  M10. Assistant IA conversationnel                                  │
│                                                                     │
│  + Modules transverses :                                            │
│  MT1. Gestion des utilisateurs et permissions                       │
│  MT2. Intégrations externes (SIGMaP, BCEAO, ARMP)                  │
│  MT3. Notifications et alertes                                      │
│                                                                     │
└────────────────────────────────────────────────────────────────────┘
```

---

## 2. Module M01 — PPM (Plan de Passation des Marchés)

### 2.1 Description

Permet à la PRMP de produire le **Plan de Passation des Marchés annuel** à partir d'un **Plan de Travail Annuel Budgétisé (PTAB)** importé.

Le PPM est le document fondateur qui liste **tous les marchés prévus** par l'AC pour une année budgétaire, avec leurs caractéristiques essentielles (objet, montant, mode de passation, calendrier).

### 2.2 Exigences fonctionnelles

#### EF-M01-1 (M) — Import PTAB

- L'utilisateur peut importer un PTAB au format **Excel** (.xlsx) ou **PDF**
- Le système accepte les structures variables de PTAB (mairies, ministères, hôpitaux ont des formats différents)
- L'import déclenche un **Agent Extracteur PTAB** qui :
  - Identifie les **lignes budgétaires nécessitant un prestataire externe**
  - Filtre les lignes hors-marché (salaires, frais bancaires, électricité forfaitaire, etc.)
  - Propose une liste structurée à valider

#### EF-M01-2 (M) — Génération PPM provisoire

À partir du PTAB extrait, le système génère un **PPM provisoire** respectant strictement le canevas officiel ARMP :

| Colonne PPM | Source | Calcul |
|---|---|---|
| N° d'ordre | Auto | Incrément séquentiel |
| Objet du marché | Extrait PTAB | LLM Claude |
| Code SIGMaP | À renseigner | Manuel |
| Source de financement | Extrait PTAB | LLM Claude |
| Année budgétaire | Calendrier | Année en cours |
| Montant prévisionnel HT | Extrait PTAB | LLM Claude |
| Mode de passation | **Calculé** | Selon seuils |
| Type de procédure | **Calculé** | Selon mode |
| Date prévisionnelle de lancement | Estimé | LLM + délais |
| Durée prévisionnelle | Estimé | Selon nature |

#### EF-M01-3 (M) — Calcul automatique du mode de passation

Pour chaque marché, le système **calcule automatiquement le mode de passation** :

```
Si nature = TRAVAUX :
  - Si montant > seuil_communautaire_UEMOA : AOO international
  - Si montant > seuil_passation_T : AOO national (option AOP si complexe)
  - Si seuil_DRP_T ≤ montant < seuil_passation_T : DRP T (Doc 8)
  - Si seuil_dispense ≤ montant < seuil_DRP_T : DC T (Doc 11)
  - Si montant < seuil_dispense : Dispense

Si nature = FOURNITURES ou SERVICES : règles similaires (DRP F/S = Doc 9, DC F/S = Doc 10)

Si nature = PI : règles spécifiques (SFQC/SFQ/SMC/SCBD/SQC/SCI/SED selon contexte)
```

Les **seuils sont paramétrables** par AC selon son type (loi 2020-26 + décret n°2020-600).

#### EF-M01-4 (M) — Détection automatique des fractionnements

Le système détecte les **risques de fractionnement** (interdit par la loi) :

- Plusieurs marchés similaires dans la même année avec même fournisseur potentiel
- Découpage artificiel d'un même besoin
- Cumul d'objets connexes

Si détection → **alerte rouge** + suggestion de regroupement.

#### EF-M01-5 (S) — Suggestions de regroupements

Le système propose des **fusions d'activités** quand juridiquement possible :

- Plusieurs lignes PTAB de même nature dans même AC
- Suggestion d'un seul marché à lots multiples
- Justification chiffrée du gain attendu (réduction nb procédures)

#### EF-M01-6 (M) — Édition Mini-Excel

L'utilisateur peut **éditer le PPM** dans un mini-Excel intégré (Handsontable) :

- Ajouter/supprimer/modifier des lignes
- Tri, filtre, recherche
- Validation cellule à cellule (formats, montants, dates)
- Copier-coller depuis Excel externe
- Auto-recalcul du mode de passation à chaque modification

#### EF-M01-7 (M) — Sauvegarde versionnée

Chaque modification du PPM est **versionnée** :
- Historique complet des changements
- Rollback possible
- Comparaison entre 2 versions

#### EF-M01-8 (M) — Validation finale

Une fois consolidé, le PPM peut être **validé définitivement** :

- Action de validation par la PRMP
- Verrouillage : plus de modification sans procédure formelle
- Signature électronique de la version validée
- Génération automatique de l'export PDF + DOCX

#### EF-M01-9 (S) — Modifications post-validation

Procédure formelle pour modifier un PPM validé :

- Demande motivée
- Workflow d'approbation
- Avenant tracé séparément
- Republication

#### EF-M01-10 (C) — Import PPM existant

L'utilisateur peut importer un PPM Excel existant pour le poursuivre dans PRMPpro.

### 2.3 Règles métier critiques

- Format colonne PPM : **rigoureusement conforme au canevas ARMP** (voir corpus `Avis generaux/`)
- Seuils paramétrables par défaut selon type AC + ajustables par admin
- Multilingue français (priorité) + anglais (V2)

### 2.4 Indicateurs de succès du module

- Temps moyen de production d'un PPM : **< 2 heures** (vs 2-3 jours en manuel)
- Taux d'acceptation des suggestions de regroupement : > 30 %
- Taux d'erreurs détectées avant validation : > 80 %

---

## 3. Module M02 — Conformité PPM

### 3.1 Description

Analyse le PPM (généré ou importé) **au regard du cadre réglementaire** et remonte les non-conformités et conseils.

### 3.2 Exigences fonctionnelles

#### EF-M02-1 (M) — Analyse réglementaire automatique

Pour chaque ligne du PPM, le système vérifie :

| Type de contrôle | Règle |
|---|---|
| **Cohérence montant ↔ procédure** | Le mode de passation correspond-il aux seuils ? |
| **Cohérence nature ↔ procédure** | Travaux ne peuvent pas être en SFQC, etc. |
| **Cohérence calendrier** | Les délais respectent-ils les minimums légaux ? |
| **Imputation budgétaire** | Format conforme nomenclature budgétaire |
| **Allotissement** | Marchés > seuil prévoient-ils l'allotissement ? |
| **Préférences UEMOA/MPME** | Mentions obligatoires présentes ? |

#### EF-M02-2 (M) — Alertes de non-conformité graduées

Trois niveaux :

- 🔴 **Bloquant** : non-conformité légale stricte → empêche validation
- 🟠 **Warning** : risque procédural → validation possible avec justification
- 🔵 **Info/Conseil** : bonne pratique → indicatif

#### EF-M02-3 (M) — Conseils personnalisés

Le système fournit des **conseils contextualisés** :

- "Cette ligne est-elle correctement allotie ?"
- "Avez-vous prévu un délai suffisant pour les recours UEMOA (12 j) ?"
- "Recommandation : préciser le critère de préférence MPME"

#### EF-M02-4 (S) — Détection des récurrences problématiques

Si la même non-conformité revient sur plusieurs lignes : **alerte globale**.

#### EF-M02-5 (M) — Référence aux textes

Chaque alerte cite :
- L'article de loi concerné (ex: art. 68 loi 2020-26)
- La footnote/règle métier de référence
- Un lien vers le texte officiel

### 3.3 Source des règles

Les règles d'analyse proviennent du **corpus juridique transversal** (27 règles cristallisées identifiées dans les spécifications) + manuels ARMP + check-lists ARMP.

Voir `09-glossaire-corpus.md` §3 pour l'index du corpus.

---

## 4. Module M03 — Arrimage PTAB ↔ PPM

### 4.1 Description

Production automatique du **tableau d'arrimage réglementaire** qui établit la correspondance entre les lignes du PPM et les lignes budgétaires du PTAB.

### 4.2 Exigences fonctionnelles

#### EF-M03-1 (M) — Génération automatique

Pour chaque ligne du PPM, le système indique :

| Colonne | Contenu |
|---|---|
| N° ligne PPM | Référence PPM |
| Objet du marché | Repris du PPM |
| Montant | Repris du PPM |
| Code(s) budgétaire(s) PTAB mobilisé(s) | Auto-extrait du PTAB |
| Montant disponible sur ce code | Auto-calculé |
| % d'utilisation du code | Calcul |
| Cohérence | OK / Alerte (dépassement, etc.) |

#### EF-M03-2 (M) — Édition manuelle possible

L'utilisateur peut **affiner manuellement** l'arrimage avant validation finale.

#### EF-M03-3 (M) — Détection des dépassements

Alerte si un code budgétaire est **sur-mobilisé** (somme des marchés > montant disponible).

#### EF-M03-4 (S) — Optimisation suggérée

Le système suggère des **rééquilibrages** entre codes budgétaires si pertinent.

---

## 5. Module M04 — Avis Général

### 5.1 Description

Génération automatique de **l'Avis Général de Passation des Marchés** à partir du PPM validé.

L'Avis Général est le document légal que toute AC doit publier en début d'année pour annoncer ses marchés prévus.

### 5.2 Exigences fonctionnelles

#### EF-M04-1 (M) — Génération automatique

À partir du PPM validé, génération directe de l'Avis Général :

- Format conforme canevas ARMP (voir corpus `Avis generaux/`)
- Toutes les lignes éligibles du PPM listées
- Mentions légales obligatoires
- Coordonnées AC + PRMP pré-remplies

#### EF-M04-2 (M) — Édition mini-Word

L'utilisateur peut **réviser et personnaliser** l'avis dans le mini-Word avant publication.

#### EF-M04-3 (M) — Workflow de publication

- Validation par PRMP titulaire
- Signature électronique
- Export DOCX + PDF
- Aide à la publication SIGMaP (V1.5 : intégration directe)

#### EF-M04-4 (S) — Mises à jour annuelles

L'avis général peut être amendé en cours d'année si le PPM est modifié.

---

## 6. Module M05 — Mini-Office (Excel + Word)

### 6.1 Description

Environnement bureautique **intégré dans PRMPpro** qui évite à l'utilisateur de devoir basculer entre Excel/Word et la plateforme.

### 6.2 Mini-Excel (Handsontable)

#### EF-M05-1 (M) — Capacités du mini-Excel

- **Édition cellule par cellule** comme Excel
- Formules basiques (SUM, IF, ROUND, etc.)
- Tri / filtre / recherche
- **Copier-coller** depuis et vers Excel externe
- Validation des données (formats, montants, dates, listes déroulantes)
- Gel des en-têtes
- Exports : XLSX, PDF, CSV

#### EF-M05-2 (M) — Tableaux pré-formatés

Templates intégrés pour :

- PPM
- Tableau d'arrimage
- Bordereau quantitatif (Travaux/Fournitures)
- Programme d'activités (Services/PI)
- Barèmes de qualification
- Tableau d'évaluation des offres
- Tableau OAB (formule M)

#### EF-M05-3 (M) — Pré-remplissage par agents IA

Les **agents IA** peuvent pré-remplir les tableaux à partir des données contextuelles.

#### EF-M05-4 (S) — Calculs métier

Le mini-Excel intègre les **calculs métier** spécifiques :

- Garantie de soumission (1 % du montant prévisionnel)
- Conversion lettres ↔ chiffres
- Préférences UEMOA (15 %)
- Formule OAB : `M = 0,80 × (0,6 × Fm + 0,4 × Fc)`
- Taux journalier PI (formule Doc 6)
- Note moyenne 4 évaluateurs (Doc 12)
- Note combinée SFQC : `S = St × T% + Sf × P%`

### 6.3 Mini-Word (TipTap)

#### EF-M05-5 (M) — Capacités du mini-Word

- Édition WYSIWYG
- Mise en forme : gras, italique, souligné, listes, titres
- Tableaux
- Insertion d'images
- Numérotation et table des matières automatiques
- Sauts de page, en-têtes/pieds
- Suivi des modifications
- **Commentaires**
- Export : DOCX, PDF

#### EF-M05-6 (M) — Templates documentaires

Tous les **14 documents-types ARMP** disponibles comme templates pré-remplis.

#### EF-M05-7 (M) — Pré-remplissage par agents IA

Les agents Rédacteurs **génèrent** le document complet, l'utilisateur le **révise** dans le mini-Word.

#### EF-M05-8 (S) — Suggestions IA en temps réel

Pendant l'édition, l'IA peut **suggérer** :
- Des reformulations
- Des clauses manquantes
- Des corrections juridiques

#### EF-M05-9 (S) — Comparaison de versions

Visualisation des différences entre versions d'un document.

### 6.4 Règles transversales Mini-Office

- **Aucun export non sécurisé** : tout document quitté de PRMPpro est tracé
- **Verrouillage post-validation** : un document validé n'est plus modifiable sans procédure
- **Mode collaboration** (V1.5) : édition simultanée par plusieurs utilisateurs

---

## 7. Module M06 — Workflows procéduraux

### 7.1 Description

Modélisation **des 20 procédures** de la commande publique (du corpus métier) avec un **workflow visuel** qui guide la PRMP étape par étape.

### 7.2 Exigences fonctionnelles

#### EF-M06-1 (M) — Modélisation des 20 procédures

Chaque procédure est modélisée comme un **graphe d'états** :

- États (boîtes) : étapes de la procédure
- Transitions (flèches) : conditions de passage
- Délais : durées légales rappelées
- Documents : à produire à chaque étape
- Acteurs : qui fait quoi (PRMP, COE, organe contrôle, etc.)

#### EF-M06-2 (M) — Procédures couvertes V1

| Code | Procédure | Source corpus | Priorité |
|---|---|---|---|
| AOO-T | AOO Travaux | Fiche 1 | M (V1) |
| AOO-S | AOO Services | Fiche 2 | M |
| AOO-F | AOO Fournitures | Fiche 3 | M |
| AOP | Appel d'offres avec préqualif | Fiche 4 | M |
| AOR | Appel d'offres restreint | Fiche 5 | M |
| DRP-T | DRP Travaux | Fiche 6 | M |
| DRP-FS | DRP F/S | Fiche 7 | M |
| DC-T | DC Travaux | Fiche 8 | M |
| DC-FS | DC F/S | Fiche 9 | M |
| DG-T | Dispense T | Fiche 10 | S |
| **PI** | | | |
| SFQC | Sél. Qualité-Coût | Fiche 11 | M |
| SFQ | Sél. Qualité | Fiche 12 | M |
| SMC | Moindre Coût | Fiche 13 | M |
| SCBD | Budget Déterminé | Fiche 14 | M |
| SQC | Qualifications Consultant | Fiche 15 | M |
| SCI | Consultants Individuels | Fiche 16 | S |
| SED | Entente Directe | Fiche 17 | S |
| DRP-PI | DRP Prestations Intellectuelles | Fiche 18 | M |
| DC-PI | DC Prestations Intellectuelles | Fiche 19 | S |
| CPF-PI | Convention pluriannuelle | Fiche 20 | C |

#### EF-M06-3 (M) — État courant + checklist

Pour chaque marché actif, le système affiche :
- L'état courant dans la procédure
- La **checklist des actions à faire** (héritée des check-lists ARMP)
- Les délais restants avant chaque échéance
- Les documents à produire

#### EF-M06-4 (M) — Actions automatiques

À chaque transition, le système peut **automatiser** :

- Génération d'un document (DAO, PV, avis)
- Notification d'un acteur (organe de contrôle)
- Mise à jour des timers (J+3 pièces, J+5 recours, etc.)
- Archivage automatique

#### EF-M06-5 (M) — Alertes proactives

Le système alerte la PRMP **avant** que des échéances ne soient dépassées :

- J-7 : "Attribuer dans 7 jours sinon recours possible"
- J-3 : "Délai pièces administratives expire dans 3 jours"
- J-1 : "Décision PRMP recours requise demain"

#### EF-M06-6 (M) — Gestion des recours

Workflow spécifique pour les **recours précontentieux** :
- Délais 5/3/2 j ouvrables (T/F/S) ou 5/3/2 j (PI seuil passation) ou 2/2/2 j (DRP-PI/DC-PI)
- Suspension automatique de la procédure
- Notification ARMP en copie
- Décision PRMP tracée et signée

#### EF-M06-7 (S) — Visualisation graphique

Affichage du workflow en **diagramme** (BPMN ou similaire), avec position courante surlignée.

#### EF-M06-8 (M) — Multi-marchés en parallèle

L'utilisateur gère **plusieurs marchés simultanément**, chacun à son état propre.

### 7.3 Règles métier transversales

Voir `09-glossaire-corpus.md` §3 pour les **27 règles transversales** à intégrer dans tous les workflows :
- Garantie 1 % (art. 68)
- Publication UEMOA (12 j ouvrables, 5 urgence — art. 5)
- 3 j ouvrables pièces attribution (art. 73)
- Composition commission réception (art. 89)
- Délais de recours (3 profils selon procédure)
- Etc.

---

## 8. Module M07 — Génération DAO/DRP/DC + Rapports d'évaluation

### 8.1 Description

**LE module IA central** : génération automatique des **14 documents-types ARMP** à partir des données du marché.

### 8.2 Exigences fonctionnelles

#### EF-M07-1 (M) — Génération des 14 documents-types

Documents pris en charge en V1 (selon les 13 spécifications déjà rédigées) :

**Inputs** :
- Doc 1 — DAO Travaux
- Doc 2 — DAO Services
- Doc 3 — DAO Fournitures
- Doc 4 — Préqualification (AOP)
- Doc 5 — Présélection PI
- Doc 6 — DP PI
- Doc 7 — DRP-PI
- Doc 8 — DRP Travaux
- Doc 9 — DRP F/S
- Doc 10 — DC F/S
- Doc 11 — DC Travaux

**Outputs** :
- Doc 12 — Rapport d'évaluation PI
- Doc 13 — Rapport d'évaluation T/F/S

**Utilitaire** :
- Doc 14 — Fiche de retrait

#### EF-M07-2 (M) — Architecture polymorphique

Le système utilise un **DocumentPolymorphicEngine** (architecture identifiée dans corpus) :

- **Pivot F/S** pour Doc 9, 10
- **Pivot T/F/S** pour Doc 13 (3 valeurs)
- **Pivot méthode PI** pour Doc 6, 7, 12 (jusqu'à 7 valeurs)
- **Pivot mode rémunération** (forfaitaire/temps passé) pour Doc 6, 7

#### EF-M07-3 (M) — Pipeline de génération DOCX

```
1. Charger le document-type ARMP officiel (DOCX source)
2. Unpack via skill docx
3. Collecter les variables nécessaires (~50 à ~150 selon document)
4. Extraction TDR via LLM (si applicable)
5. Wizards de saisie complémentaire
6. Validation Agent Juriste-Conformité
7. Édition XML : remplacement placeholders + branches conditionnelles
8. Pack → fichier DOCX final
9. Validation technique
10. Disponibilité dans Mini-Word pour révision
```

#### EF-M07-4 (M) — Configurations par document

Pour chaque document, **3 fichiers YAML de configuration** :
- `placeholder_mapping_<doc>.yaml` : patterns texte → variables
- `footnotes_rules_<doc>.yaml` : règles métier des footnotes classifiées
- `conditional_blocks_<doc>.yaml` : branches conditionnelles

#### EF-M07-5 (M) — Réutilisation maximale (héritage)

Pattern d'héritage validé entre documents :
- DAO Travaux → DRP Travaux (3 j) → DC Travaux (1 j)
- DP PI → DRP-PI (3 j) → DC-PI (1 j)
- Rapport éval PI → Rapport éval T/F/S (mutualisation 80 %)

#### EF-M07-6 (M) — Pré-remplissage maximal

Les variables sont pré-remplies depuis :
- Profil de l'AC (20 variables identité)
- Ligne PPM concernée (10 variables)
- TDR uploadé (extraction LLM)
- Décisions précédentes du marché (méthode, allotissement, etc.)

L'utilisateur ne saisit **que les variables non déductibles** (~10-30 par document).

#### EF-M07-7 (M) — Génération des rapports d'évaluation (Docs 12, 13)

Pipeline spécifique outputs :

```
1. Importer les propositions PDF (1 par cabinet, 2 enveloppes pour PI)
2. Extraction IA des sections TECH/FIN
3. Pré-notation IA par critère + justification
4. Saisie par la PRMP des notes des 4 évaluateurs A/B/C/D
   ⚠️ Décision D-001 : la PRMP saisit elle-même les notes collectées
   physiquement auprès de la COE (réunion d'évaluation hors plateforme).
   PRMPpro fournit un template Excel à distribuer aux 4 évaluateurs,
   et la PRMP centralise les notes dans la plateforme.
5. Calculs automatiques :
   - Note moyenne par critère
   - Note globale technique
   - Conversion BCEAO si devises étrangères (taux saisi manuellement)
   - Note financière (selon méthode)
   - Note combinée (SFQC)
   - OAB : M = 0,80 × (0,6 × Fm + 0,4 × Fc)
6. Détection offres anormalement basses
7. Classement final
8. Validation cohérence T vs F
9. Génération recommandation d'attribution motivée (LLM)
10. Production du rapport DOCX
```

#### EF-M07-8 (S) — Détection des cas limites

Le système alerte sur :
- Offres très proches → vérification approfondie
- Cabinet avec antécédents
- Offres OAB nécessitant justification

#### EF-M07-9 (M) — Workflow post-attribution intégré

Après génération du PV d'attribution provisoire :
- Notification automatique à l'attributaire
- Timer J+3 j ouvrables (pièces administratives — art. 73)
- Timer J+5 j ouvrables (délai de recours)
- Bascule auto vers signature contrat si tout OK

### 8.3 Règles métier critiques

Voir `06-architecture-agents-IA.md` §3 et `09-glossaire-corpus.md` §3 pour le détail des 27 règles transversales et 580+ règles métier capturées.

---

## 9. Module M08 — Archivage légal

### 9.1 Description

Archivage **légal, traçable, horodaté et inviolable** de tous les documents et actions de PRMPpro.

### 9.2 Exigences fonctionnelles

#### EF-M08-1 (M) — Archivage automatique

Tout document **validé** est archivé automatiquement :
- DAO/DRP/DC publiés
- PV d'ouverture, d'attribution
- Rapports d'évaluation
- Contrats signés
- Avenants
- PV de réception

#### EF-M08-2 (M) — Métadonnées riches

Chaque archive comporte :
- Identifiant unique
- Type de document
- Marché de rattachement
- Date de validation
- Utilisateur ayant validé
- Hash SHA-256 du contenu
- Signature électronique
- Versions antérieures (si applicable)

#### EF-M08-3 (M) — Recherche puissante

L'utilisateur peut chercher :
- Par mot-clé (texte intégral)
- Par marché
- Par type de document
- Par date
- Par soumissionnaire
- Combinaisons

#### EF-M08-4 (M) — Traçabilité complète

Chaque action sur un document est tracée :
- Qui l'a vu (read access logs)
- Qui l'a modifié (rare car les validés sont verrouillés)
- Qui l'a téléchargé/exporté
- Tentatives de modification (rejetées)

#### EF-M08-5 (M) — Conformité légale

L'archivage répond aux exigences légales :
- Durée minimale : **10 ans** après fin d'exécution du contrat
- Format pérenne : PDF/A
- Sauvegardes redondantes (2 régions Supabase)

#### EF-M08-6 (S) — Export annuel

Génération automatique d'un **export annuel complet** pour audit/contrôle.

#### EF-M08-7 (S) — Mode "audit ARMP"

Vue dédiée préparant les documents pour un contrôle ARMP (référentiel d'audit intégré, voir corpus `referentiel-daudit-armp-2026`).

---

## 10. Module M09 — Dashboard et pilotage

### 10.1 Description

Vue **synthétique et opérationnelle** pour piloter la commande publique de l'AC.

### 10.2 Exigences fonctionnelles

#### EF-M09-1 (M) — Dashboard principal

Vue d'ensemble :
- Nombre de marchés en cours / finalisés / annulés
- Taux de passation (%)
- Marchés en alerte (délais dépassés, recours, etc.)
- Top 10 fournisseurs
- Répartition par mode de passation
- Évolution mensuelle
- Comparaison avec prévisions PPM

#### EF-M09-2 (M) — Taux de passation

Calcul du **taux d'avancement** de chaque marché :

Chaque étape de procédure a un **poids** dans le taux global :

```
AOO Travaux :
  Étape 1 — PPM validé : 5 %
  Étape 2 — DAO publié : 15 %
  Étape 3 — Offres reçues : 30 %
  Étape 4 — Évaluation : 50 %
  Étape 5 — Attribution provisoire : 75 %
  Étape 6 — Délai recours expiré : 85 %
  Étape 7 — Contrat signé : 95 %
  Étape 8 — OS de commencer : 100 %
```

Les poids sont **paramétrables** par AC.

#### EF-M09-3 (M) — Alertes opérationnelles

Tableau de bord des alertes actives :
- Marchés en retard
- Recours en cours
- Pièces non reçues à J+3
- Validations en attente
- Marchés bloqués

#### EF-M09-4 (M) — Vue PRMP

L'unique utilisateur (la PRMP) voit **tous les marchés de son AC** dans son dashboard. Filtres possibles : par état, par type de procédure, par période.

#### EF-M09-5 (S) — Rapports de gestion

Génération de rapports périodiques :
- Mensuel : activité PRMP
- Trimestriel : tableau de bord direction
- Annuel : bilan complet pour ARMP

#### EF-M09-6 (S) — Indicateurs de performance

KPIs avancés :
- Délai moyen de procédure (par type)
- Taux de réussite (sans recours, sans annulation)
- Coûts moyens (réels vs prévisionnels)
- Ratio AC vs cabinets externes (si applicable)

#### EF-M09-7 (C) — Benchmarks anonymes

Comparaison de performance avec **moyennes nationales** (V1.5+).

### 10.3 Suivi de l'exécution des contrats

#### EF-M09-8 (M) — Suivi post-attribution

Pour chaque contrat signé :
- Calendrier d'exécution
- Jalons de paiement
- Avenants éventuels
- PV de réception (provisoire, définitive)

#### EF-M09-9 (M) — Alertes contractuelles

- Échéance de réception approchant
- Garantie de bonne exécution arrivant à échéance
- Pénalités de retard à appliquer
- Avenants à approuver

#### EF-M09-10 (S) — Cadre des fournisseurs

Vue par fournisseur :
- Marchés attribués
- Performance d'exécution
- Réceptions / pénalités
- Cadre d'éligibilité futur

---

## 11. Module M10 — Assistant IA conversationnel

### 11.1 Description

**Copilote conversationnel** disponible en permanence dans l'interface, possédant l'intégralité des connaissances métier et techniques.

### 11.2 Exigences fonctionnelles

#### EF-M10-1 (M) — Présence omnipresent

L'assistant est accessible :
- **Volet latéral** persistant (à droite)
- **Pop-up rapide** (raccourci `Ctrl+K`)
- **Commande vocale** (V1.5)

Il garde le contexte de la **session en cours** (marché actif, document ouvert).

#### EF-M10-2 (M) — Capacités principales

- **Répondre à des questions métier**
  - "Quel seuil pour un AOO Travaux dans une mairie ?"
  - "C'est quoi la différence entre SFQC et SFQ ?"
  - "Combien de temps pour publier un avis UEMOA ?"

- **Expliquer une procédure ou un document**
  - "Comment fonctionne la préqualification ?"
  - "Que doit contenir une fiche TDR pour un DAO Fournitures ?"

- **Aider à compléter un champ**
  - L'utilisateur clique sur un champ → assistant suggère une valeur appropriée

- **Suggérer une clause**
  - L'utilisateur édite un document → assistant propose des clauses standards

- **Vérifier une décision en cours**
  - "Est-ce que ce barème respecte les règles ARMP ?"
  - "Mon mode de passation est-il correct vu le montant ?"

- **Jouer le rôle de compagnon métier**
  - Conversations longues et contextualisées
  - Mémoire de la session

#### EF-M10-3 (M) — Sources fiables (RAG)

L'assistant s'appuie sur un **système RAG** (Retrieval-Augmented Generation) qui interroge :

- **Corpus métier** : 20 fiches procédure (priorité 1)
- **13 spécifications documents-types** (priorité 2)
- **Corpus juridique transversal** : 27 règles + 580+ footnotes (priorité 3)
- **Textes officiels** : loi 2020-26, décrets, manuels ARMP (priorité 4)

Quand il répond, il **cite ses sources** :
> "Selon l'article 73 de la loi n°2020-26, l'attributaire dispose de 3 jours ouvrables pour produire les pièces administratives. *(Source : Doc 3 fn 47, Doc 6 fn 10)*"

#### EF-M10-4 (M) — Anti-hallucination

Si l'assistant n'a pas de source fiable, il **dit "je ne sais pas"** et propose :
- De chercher dans les textes officiels
- De contacter un référent ARMP
- De réessayer avec une question plus précise

#### EF-M10-5 (M) — Personnalisation par AC

L'assistant adapte ses réponses selon :
- Type de l'AC (ministère, mairie, hôpital, etc.)
- Niveau de connaissance de l'utilisateur (PRMP confirmée vs nouvelle)
- Préférences linguistiques (français de France vs français du Bénin)

#### EF-M10-6 (S) — Historique des conversations

Sauvegarde des échanges pour :
- Reprise d'une conversation
- Audit (en cas de litige sur conseils donnés)
- Amélioration continue (feedback boucle fermée)

#### EF-M10-7 (S) — Suggestions proactives

L'assistant peut proposer **spontanément** :
- "Je remarque que ce marché approche du seuil de l'AOO international, pensez-vous à activer ?"
- "Le délai de réponse aux candidats arrive demain, voulez-vous que je prépare la lettre ?"

#### EF-M10-8 (C) — Mode formation

Mode "tutoriel" pour les nouvelles PRMP :
- Visite guidée de l'interface
- Cas pratiques
- Quiz métier

### 11.3 Limites éthiques

L'assistant **ne doit pas** :
- Décider à la place de la PRMP (qui reste responsable légale)
- Encourager des contournements de la loi
- Recommander un fournisseur particulier (impartialité)
- Stocker des données personnelles sensibles hors stricte nécessité

---

## 12. Modules transverses

> ⚠️ **Décisions stratégiques fondatrices (voir `00bis-decisions-strategiques.md`)** :
> - **D-001** : PRMPpro est **mono-utilisateur** (1 PRMP par AC). Pas de rôles multiples, pas de COE multi-utilisateurs.
> - **D-002** : Pas d'intégrations externes. PRMPpro est **autonome** : la PRMP télécharge les documents et les transmet/publie elle-même par les canaux usuels.

### 12.1 MT1 — Gestion de l'utilisateur PRMP

#### EF-MT1-1 (M) — Compte PRMP unique par AC

- **1 PRMP = 1 compte = 1 AC** (pas de rôles multiples)
- La PRMP est **responsable légale** de toutes les actions
- Si la PRMP change (mutation), un transfert de compte est effectué par le support PRMPpro

#### EF-MT1-2 (M) — Authentification

- Email + mot de passe
- 2FA obligatoire (TOTP)
- Récupération de mot de passe par email vérifié

#### EF-MT1-3 (M) — Profil PRMP

Le compte PRMP comporte :
- Identité (nom, prénom, fonction)
- Coordonnées (email, téléphone)
- AC de rattachement
- Préférences (notifications, langue)

#### EF-MT1-4 (S) — Multi-AC pour cabinets externalisés

Pour les cabinets PRMP externalisés (BBET, GBC...) qui gèrent plusieurs AC : possibilité d'**un même utilisateur lié à plusieurs AC** avec switcher d'AC dans l'UI (V1.5).

### 12.2 MT2 — Pas d'intégrations externes (V1)

PRMPpro est **autonome** en V1. Les échanges avec les systèmes externes (SIGMaP, ARMP, BCEAO) se font via la PRMP qui :

- **Télécharge les documents** depuis PRMPpro (PDF/DOCX prêts)
- **Les transmet ou publie** elle-même par les canaux usuels (mail, courrier, upload SIGMaP, etc.)
- **Trace dans PRMPpro** la date d'envoi/publication (sans automatisation)

#### EF-MT2-1 (M) — Taux de change BCEAO (Doc 13)

- Table `taux_change` **mise à jour manuellement** par la PRMP au moment de l'évaluation des offres
- OU table de référence pré-remplie mensuellement par admin support PRMPpro
- L'utilisateur **saisit le taux** applicable dans le wizard d'évaluation

#### EF-MT2-2 (M) — Génération PDF prêt à publier

Tout document est exportable en **PDF haute qualité** prêt à être :
- Imprimé pour transmission physique (CCMP, DDCMP, DNCMP)
- Uploadé manuellement sur SIGMaP par la PRMP
- Envoyé par mail aux soumissionnaires

#### EF-MT2-3 (V1.5+) — Intégrations futures

Reportées en V1.5 ou V2 après stabilisation produit et signature de partenariats officiels :
- ~~Synchronisation SIGMaP~~ → V2
- ~~API BCEAO automatique~~ → V1.5
- ~~Soumission ARMP automatique~~ → V2
- ~~Connecteurs ERP~~ → V2+

### 12.3 MT3 — Notifications et alertes

#### EF-MT3-1 (M) — Canaux de notification

- **Email** (par défaut)
- **In-app** (notifications push dans l'interface)
- **WhatsApp** (V1.5 — très utilisé au Bénin, à confirmer techniquement)
- ~~SMS~~ (reporté V2)

#### EF-MT3-2 (M) — Types d'alertes

- Échéances procédurales
- Recours déposés
- Validations requises
- Documents disponibles
- Erreurs critiques (système down, etc.)

#### EF-MT3-3 (S) — Personnalisation

Chaque utilisateur configure ses préférences (canaux, fréquence, seuils).

---

## 13. Exigences non fonctionnelles

### 13.1 Performance

- **Temps de réponse interface** : < 2 s (P95)
- **Génération document complet** : < 30 s (P95)
- **Requête RAG assistant** : < 5 s (P95)
- **Disponibilité** : 99,5 % SLA Premium

### 13.2 Sécurité

- **Chiffrement** : TLS 1.3 en transit, AES-256 au repos
- **Audit trail** complet et inviolable (append-only logs)
- **Backups** : 3 copies, 2 régions, vérifications quotidiennes
- **RGPD** + loi béninoise sur les données personnelles
- **Tests de pénétration** annuels

### 13.3 Scalabilité

- **Horizontale** : architecture stateless permettant scaling
- **Vertical** : Supabase + Vercel auto-scale
- **Cible** : 1 000 AC simultanées sans dégradation perceptible

### 13.4 Fiabilité

- **Tests automatisés** : couverture > 70 % code applicatif, > 90 % code métier critique
- **Tests E2E** : sur 14 documents-types ARMP (golden files)
- **Monitoring** : Sentry, Logflare, Vercel Analytics
- **Tests de charge** : 100 utilisateurs simultanés (V1), 1 000 (V2)

### 13.5 Accessibilité

- **WCAG 2.1 AA** (V1.5)
- **Multilingue** : français (V1), anglais (V2), local (V3)
- **Mobile-friendly** : interface responsive, app mobile native (V1.5)

### 13.6 Maintenabilité

- **Code qualité** : ESLint + Prettier + Ruff + Black appliqués
- **Documentation technique** : à jour à chaque sprint
- **Onboarding nouveau dev** : < 5 jours

---

## 14. Hors-périmètre V1

### W (Won't have V1)

- Marketplace soumissionnaires (V3)
- Indices de prix anonymisés (V3)
- App mobile native iOS/Android (V1.5+)
- Mode hors-ligne (V2)
- Multi-AC dashboard groupe (Premium V2)
- White-labeling (Premium V2)
- API publique pour développeurs tiers (V2)
- Module formation interactive (V2)
- Module conformité environnementale étendue (V2)
- Intégration blockchain pour signature (V3)

---

## 15. Synthèse priorisation V1

| Module | M (V1 max) | S (V1 si temps) | C (V1.5) | W (V2+) |
|---|---|---|---|---|
| M01 PPM | 8 EF | 1 EF | 1 EF | 0 |
| M02 Conformité | 4 EF | 1 EF | 0 | 0 |
| M03 Arrimage | 3 EF | 1 EF | 0 | 0 |
| M04 Avis Général | 3 EF | 1 EF | 0 | 0 |
| M05 Mini-Office | 8 EF | 2 EF | 0 | 0 |
| M06 Workflows | 7 EF | 1 EF | 0 | 0 |
| M07 Génération | 8 EF | 1 EF | 0 | 0 |
| M08 Archivage | 5 EF | 2 EF | 0 | 0 |
| M09 Dashboard | 6 EF | 3 EF | 1 EF | 0 |
| M10 Assistant IA | 5 EF | 2 EF | 1 EF | 0 |
| MT1-3 Transverses | 7 EF | 3 EF | 2 EF | 0 |

**Total V1 maximal** : ~75 exigences fonctionnelles "M" + ~17 "S" = **~92 fonctionnalités** à délivrer en 12 mois.

**Honnêteté** : c'est **très ambitieux pour un solo**. Le planning détaillé (`07-planning-detaille.md`) prévoit des paliers et options de décrochage pour rester réaliste.

---

*Fin du Cahier des Charges Fonctionnel. Suite : `03-specifications-fonctionnelles.md` pour le COMMENT côté utilisateur.*
