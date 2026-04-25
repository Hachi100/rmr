# 03 — Spécifications Fonctionnelles (UX & Parcours)

> **Le COMMENT côté utilisateur** : parcours, écrans, UX, ergonomie.
> 
> ⚠️ **Décisions structurantes** :
> - **Mono-utilisateur PRMP** (D-001)
> - **Pas d'intégrations externes** (D-002)
> 
> Ces décisions simplifient considérablement l'UX : pas de gestion d'équipe, pas de bouton "synchroniser SIGMaP", pas de "qui a fait quoi", juste une PRMP qui pilote son AC.

---

## 1. Principes UX directeurs

### 1.1 La PRMP au centre — toujours

Tout l'UX part de **la PRMP au quotidien**. Pas un dashboard généraliste, pas un outil "pour DSI". Une **interface de copilote** qui suit la PRMP dans ses tâches.

### 1.2 Simplicité radicale

- **Au plus 5 clics** pour atteindre n'importe quelle action principale
- **Au plus 3 onglets** ouverts simultanément dans l'esprit de l'utilisatrice
- **Zéro jargon technique** dans l'UI (pas de "agent", "RAG", "polymorphisme")

### 1.3 Confiance et sécurité juridique d'abord

- **Toute action structurelle est confirmée** ("Voulez-vous vraiment valider ce DAO ?")
- **Toujours afficher la base légale** quand l'IA recommande quelque chose ("Selon art. 73 loi 2020-26")
- **Jamais de décision automatique non révocable**

### 1.4 Rapidité perçue

- **Squelettes de chargement** (skeleton UI) plutôt que spinners
- **Optimistic updates** (l'UI répond immédiatement, le backend rattrape)
- **Pré-chargement** des prochaines étapes probables

### 1.5 Contexte béninois

- **Bande passante variable** : optimiser pour 3G
- **Smartphones fréquents** : interface mobile-first
- **WhatsApp comme canal préféré** : intégrer notifications WhatsApp (V1.5)
- **Français comme langue** (V1) — anglais V2

---

## 2. Personas — la PRMP type

### 2.1 Persona 1 : Marie K., PRMP Mairie de Parakou (cible primaire)

| Attribut | Valeur |
|---|---|
| **Âge** | 38 ans |
| **Formation** | Maîtrise en Gestion + formation ARMP (3 jours) |
| **Expérience PRMP** | 3 ans (avant : DAF adjoint) |
| **AC** | Mairie de Parakou (~25 marchés/an) |
| **Outils actuels** | Word + Excel + Drive personnel + WhatsApp pour communication |
| **Compétences IT** | Moyennes (Office, smartphone, mais pas développeur) |
| **Frustrations** | Documents à refaire, peur des recours, surcharge fin d'année |
| **Motivations** | Faire du bon travail, passer ses certifications, évoluer |

**Citation** : *"Je passe trop de temps à faire des copier-coller entre vieux DAO et nouveaux. Et chaque erreur peut me coûter cher."*

### 2.2 Persona 2 : Pierre A., PRMP Ministère de la Santé (cible Premium)

| Attribut | Valeur |
|---|---|
| **Âge** | 52 ans |
| **Formation** | Doctorat en Économie + plusieurs formations CFP-AOC |
| **Expérience PRMP** | 12 ans (avant : Direction Marchés ministère) |
| **AC** | Ministère de la Santé (~150 marchés/an) |
| **Outils actuels** | Suite professionnelle, multi-écrans, équipe support |
| **Compétences IT** | Bonnes (formations IT, comprend les enjeux) |
| **Frustrations** | Volume écrasant, équipe qui change, audits ARMP fréquents |
| **Motivations** | Excellence administrative, transparence, pérennité |

**Citation** : *"Mon équipe et moi gérons 150 marchés par an. Une plateforme qui me sécurise et accélère les choses, je suis prêt à payer ce qu'il faut."*

### 2.3 Persona 3 : Aïcha B., PRMP cabinet externalisé BBET (cible Standard multi-AC)

| Attribut | Valeur |
|---|---|
| **Âge** | 33 ans |
| **Formation** | Master Marchés Publics + certificat ARMP |
| **Expérience** | 5 ans cabinet |
| **AC gérées** | 4-6 petites/moyennes communes ou EP |
| **Outils** | Templates personnels, un peu de Notion |
| **Frustrations** | Jongler entre AC, déplacements, redondances |
| **Motivations** | Productivité, retenir ses clients, monter en compétence |

**Citation** : *"Je gère 5 AC en parallèle. Je rêve d'un outil qui mémorise tout et me fait gagner 10h par semaine."*

---

## 3. Parcours utilisateur principal — "De zéro au DAO publié"

### 3.1 Vue d'ensemble du parcours

```
┌───────────────────────────────────────────────────────────────┐
│                                                                │
│   1. Onboarding (Mois 1)                                      │
│   ↓                                                            │
│   2. Configuration AC (1-2 jours)                             │
│   ↓                                                            │
│   3. Import PTAB → PPM provisoire (1 journée)                 │
│   ↓                                                            │
│   4. Édition + validation PPM (1-3 jours)                     │
│   ↓                                                            │
│   5. Génération Avis Général (15 min)                         │
│   ↓                                                            │
│   6. Pour chaque marché à lancer :                            │
│      a. Création fiche marché (5 min)                         │
│      b. Upload TDR (2 min)                                    │
│      c. Wizard génération DAO (15-30 min)                     │
│      d. Validation + export DOCX (5 min)                      │
│      e. Suivi workflow (en continu)                           │
│   ↓                                                            │
│   7. Réception offres → Évaluation → Attribution              │
│   ↓                                                            │
│   8. Suivi exécution + archivage automatique                  │
│                                                                │
└───────────────────────────────────────────────────────────────┘
```

### 3.2 Détail — Étape 1 : Onboarding (1ère utilisation)

#### Écran 1A — Page d'accueil et inscription

```
┌─────────────────────────────────────────────────────────┐
│  PRMPpro                                  [Connexion] │
├─────────────────────────────────────────────────────────┤
│                                                         │
│      Le copilote IA de la PRMP béninoise              │
│                                                         │
│   ┌──────────────────────────────────────────────┐    │
│   │  Démarrer mon essai gratuit (30 jours)        │    │
│   └──────────────────────────────────────────────┘    │
│                                                         │
│   ✓ Génération automatique des 14 documents-types     │
│   ✓ Conformité loi n°2020-26 garantie                 │
│   ✓ Assistant IA disponible 24/7                      │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Écran 1B — Inscription (3 étapes)

**Étape 1/3 : Identité PRMP**
- Nom, Prénom
- Fonction (PRMP titulaire / suppléant / cabinet externalisé)
- Email professionnel + vérification OTP

**Étape 2/3 : Identité de l'AC**
- Recherche AC dans annuaire pré-rempli (~277 AC du Bénin)
- Si AC absente : formulaire de création (validé manuellement par support)
- Type d'AC (ministère / mairie / EP / etc.)
- Adresse, BP, téléphone, email officiel

**Étape 3/3 : Configuration initiale**
- Choix du plan (Starter / Standard / Premium)
- Modalité de paiement (mensuel / annuel)
- Acceptation CGU + Politique de confidentialité

#### Écran 1C — Tour guidé (5 minutes)

Une visite guidée optionnelle présente les 4 fonctionnalités-clés :
1. "Voici votre dashboard" (aperçu)
2. "Importez votre PTAB ici" (M01)
3. "Générez vos DAO ici" (M07)
4. "Posez vos questions à l'assistant IA ici" (M10)

L'utilisatrice peut **passer** à tout moment.

### 3.3 Détail — Étape 2 : Configuration AC (1-2 jours en pratique)

L'utilisatrice complète le profil de son AC pour pré-remplir tous les futurs documents.

#### Écran 2A — Profil AC (formulaire structuré)

Sections :
- **Identité** : nom, sigle, type, tutelle ministérielle
- **Adresse** : siège, BP, ville, département
- **Contacts** : téléphone, fax, email, site web
- **PRMP** : nom, prénoms, fonction, email, téléphone
- **SPMP (Secrétariat PRMP)** : 4 adresses distinctes (consultation, retrait, dépôt, ouverture)
- **Comptable** : nom, prénoms, fonction (pour signatures)
- **Autorité approbatrice** : Ministre sectoriel ou Ministre des finances
- **Organe de contrôle** : CCMP / DDCMP / DNCMP selon seuils
- **Préférences** : seuils paramétrés selon type AC (chargés par défaut, modifiables)

**~ 30 champs** — formulaire en 4 sections avec sauvegarde automatique.

#### Écran 2B — Aperçu et validation

Une fois rempli, l'écran affiche un **récapitulatif** + bouton "Valider mon profil AC". À partir de ce moment, **tous les documents générés** se pré-rempliront automatiquement avec ces données.

### 3.4 Détail — Étape 3 : Import PTAB → PPM provisoire

#### Écran 3A — Page "Mes PPM"

```
┌─────────────────────────────────────────────────────────┐
│  Plans de Passation des Marchés                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  [+ Importer un PTAB]    [+ Créer un PPM manuel]      │
│                                                         │
│  PPM 2026                       Brouillon              │
│  ▸ 32 marchés - 2,8 milliards FCFA                    │
│  ▸ Dernière modification : 22/04/2026                 │
│  [Ouvrir]                                              │
│                                                         │
│  PPM 2025                       Validé ✓               │
│  ▸ 28 marchés - 2,1 milliards FCFA                    │
│  [Consulter]                                           │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Écran 3B — Import PTAB

```
┌─────────────────────────────────────────────────────────┐
│  Importer mon PTAB 2027                                │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  📂 Glissez-déposez votre fichier ici                  │
│     ou [Parcourir]                                     │
│                                                         │
│  Formats acceptés : .xlsx, .xls, .pdf                 │
│  Taille max : 50 MB                                    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

Après upload, **barre de progression** :
- ✓ Fichier reçu
- ⏳ Analyse en cours par l'IA (extraction des lignes budgétaires)...
- ⏳ Identification des marchés...
- ⏳ Calcul des modes de passation...
- ✓ Terminé !

**Temps estimé : 30-60 secondes** pour un PTAB standard.

#### Écran 3C — Vérification de l'extraction (avant génération PPM)

L'IA présente sa lecture du PTAB pour validation :

```
┌─────────────────────────────────────────────────────────┐
│  L'IA a identifié dans votre PTAB :                    │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ✓ 156 lignes budgétaires totales                      │
│  ✓ 89 nécessitent un prestataire externe → marchés    │
│  ✓ 67 hors-marché (salaires, charges, etc.)           │
│                                                         │
│  ⚠ 5 lignes ambiguës nécessitent votre validation :   │
│    [Voir les 5 lignes ambiguës et trancher]           │
│                                                         │
│  [< Retour]              [Continuer vers le PPM >]    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Écran 3D — Lignes ambiguës

Tableau interactif où la PRMP marque chaque ligne ambigüe comme "marché" ou "hors-marché" en 1 clic.

### 3.5 Détail — Étape 4 : Édition + validation PPM

#### Écran 4A — Mini-Excel PPM

C'est **l'écran central** du module M01. Il occupe quasiment tout l'écran :

```
┌────────────────────────────────────────────────────────────────────────────────┐
│ PPM 2027 - Brouillon          [Sauvegardé]  [Analyser conformité]  [Valider]  │
├────────────────────────────────────────────────────────────────────────────────┤
│                                                                                │
│ N° │ Objet du marché              │Code SIGMaP│Source │Année│ Montant HT  │... │
│ 1  │ Acquisition véhicules pickup │  ...      │RPIB   │2027 │ 250 000 000│... │
│ 2  │ Construction école Cocotomey │  ...      │BIE    │2027 │ 800 000 000│... │
│ 3  │ Étude faisabilité port secs  │  ...      │PTF    │2027 │ 120 000 000│... │
│ ...│                              │           │       │     │             │    │
│                                                                                │
│ ⚠ 3 alertes de conformité [Voir détails]                                      │
│                                                                                │
└────────────────────────────────────────────────────────────────────────────────┘
```

**Caractéristiques** :
- **Mini-Excel** : édition cellule par cellule, copier-coller, formules basiques
- **Recalcul automatique** du mode de passation à chaque changement de montant ou nature
- **Alertes en temps réel** sous le tableau (compteur cliquable)
- **Sauvegarde automatique** toutes les 30 secondes (notification "Sauvegardé")

#### Écran 4B — Panneau "Conformité"

Cliquer sur "Analyser conformité" ouvre un panneau latéral droit :

```
┌──────────────────────────────────────┐
│ Analyse de conformité               │
├──────────────────────────────────────┤
│                                      │
│ 🔴 1 BLOQUANT                       │
│ Ligne 12 : marché de 250M FCFA      │
│ classé en DRP, mais le seuil DRP    │
│ Travaux est de 100M.                │
│ → Doit être en AOO national         │
│ Article 37 loi n°2020-26            │
│ [Corriger automatiquement]          │
│                                      │
│ 🟠 2 WARNINGS                        │
│ Ligne 4 : durée prévisionnelle      │
│ courte (10 jours) pour AOO          │
│ international (min 21 j)            │
│ Article 5 directive UEMOA n°4       │
│                                      │
│ 🔵 5 CONSEILS                       │
│ Plusieurs lignes pourraient être    │
│ regroupées en marchés à lots :      │
│ - Lignes 7, 9, 18 (papeterie)      │
│ - Lignes 12, 23 (informatique)     │
│ [Voir les regroupements]            │
│                                      │
└──────────────────────────────────────┘
```

#### Écran 4C — Validation finale du PPM

Bouton "Valider" → modale de confirmation :

```
┌─────────────────────────────────────────────────────────┐
│  Valider le PPM 2027 ?                                 │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Une fois validé :                                     │
│  ✓ Le PPM sera signé électroniquement                  │
│  ✓ Une version PDF + DOCX sera archivée                │
│  ✓ Le tableau d'arrimage sera généré                   │
│  ✓ L'Avis Général pourra être produit                  │
│                                                         │
│  ⚠ Les modifications ultérieures nécessiteront        │
│    une procédure formelle d'amendement                 │
│                                                         │
│  [Annuler]               [Confirmer la validation]    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 3.6 Détail — Étape 5 : Génération Avis Général

Action en 1 clic :
1. Page "Mes PPM" → bouton "Générer Avis Général"
2. L'IA génère le document
3. Ouvre dans le **mini-Word** pour révision
4. Bouton "Valider et exporter" → PDF + DOCX
5. Confirmation : "Téléchargez et publiez sur SIGMaP"

### 3.7 Détail — Étape 6 : Génération d'un DAO

C'est **le parcours le plus utilisé** au quotidien.

#### Écran 6A — Page "Mes marchés"

```
┌─────────────────────────────────────────────────────────┐
│  Mes marchés en cours                                  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  [+ Lancer un nouveau marché]                          │
│                                                         │
│  📁 Marché #027 - Réfection route X12                  │
│     ▸ AOO Travaux | 450M FCFA | Phase: DAO en cours   │
│     [Continuer la rédaction]                           │
│                                                         │
│  📁 Marché #026 - Acquisition matériel médical         │
│     ▸ DAO F | 80M FCFA | Phase: Évaluation des offres │
│     [Évaluer les offres]                               │
│                                                         │
│  📁 Marché #025 - Étude environnementale               │
│     ▸ SFQC PI | 150M FCFA | Phase: ⚠ Recours en cours │
│     [Gérer le recours]                                 │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Écran 6B — Lancement d'un marché — Sélection ligne PPM

```
┌─────────────────────────────────────────────────────────┐
│  Lancer un nouveau marché                              │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Quelle ligne du PPM voulez-vous lancer ?             │
│                                                         │
│  🔍 Rechercher une ligne...                            │
│                                                         │
│  Ligne 7 - Acquisition véhicules pickup                │
│           ▸ AOO Fournitures | 250M FCFA               │
│           [Sélectionner]                               │
│                                                         │
│  Ligne 12 - Construction école Cocotomey               │
│           ▸ AOO Travaux | 800M FCFA                   │
│           [Sélectionner]                               │
│                                                         │
│  ...                                                    │
│                                                         │
│  Ou : [+ Créer un marché hors-PPM (urgent)]            │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Écran 6C — Wizard génération DAO (étape 1/5 : Upload TDR)

```
┌─────────────────────────────────────────────────────────┐
│  Étape 1/5 : Termes de référence                       │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  📂 Uploadez votre TDR / spécifications techniques     │
│                                                         │
│     [Glissez-déposez ici]                              │
│     Formats : .docx, .pdf, .xlsx                      │
│                                                         │
│  L'IA va analyser votre TDR pour pré-remplir          │
│  automatiquement les sections du DAO.                 │
│                                                         │
│                                                         │
│  💡 Pas de TDR ? Pas de panique.                      │
│    [Saisir manuellement les caractéristiques]         │
│                                                         │
│  [< Annuler]                       [Continuer >]       │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Écran 6D — Wizard étape 2/5 : Vérification extraction TDR

L'IA présente ce qu'elle a extrait, l'utilisatrice valide/corrige :

```
┌─────────────────────────────────────────────────────────┐
│  Étape 2/5 : Vérification de l'extraction              │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  📋 J'ai compris de votre TDR :                        │
│                                                         │
│  • Objet : Acquisition de 5 véhicules pickup 4x4      │
│  • Quantité : 5 unités                                │
│  • Lieu de livraison : Cotonou + Parakou + Natitingou │
│  • Délai : 90 jours après OS                          │
│  • Normes : conformes ISO 9001                        │
│  • Marché : NON alloti                                │
│                                                         │
│  ✏ Corriger une information ?                          │
│  [✓ Valider et continuer]                              │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Écran 6E — Wizard étape 3/5 : Décisions PRMP

Questions complémentaires que l'IA ne peut pas déduire :

```
┌─────────────────────────────────────────────────────────┐
│  Étape 3/5 : Vos décisions                             │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Garantie de soumission : 1 % du montant prévisionnel │
│  → 250 000 000 × 1 % = 2 500 000 FCFA                 │
│  ☑ Appliquer (recommandé - art. 68 loi 2020-26)       │
│                                                         │
│  Préférences :                                         │
│  ☑ UEMOA 15 % (recommandé)                            │
│  ☐ Collectivités locales 10 %                         │
│  ☐ MPME 5 % (loi 2020-03)                             │
│                                                         │
│  Variantes techniques autorisées ?                    │
│  ◉ Non (recommandé pour simplicité)                   │
│  ○ Oui                                                 │
│                                                         │
│  Évaluation par lot ou par article ?                  │
│  ◉ Par lot (recommandé - footnote 36 Doc 3)           │
│  ○ Par article (justification requise)                │
│                                                         │
│  [< Retour]                       [Continuer >]        │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Écran 6F — Wizard étape 4/5 : Critères de qualification

Tableau interactif pré-rempli avec valeurs suggérées (modifiables) :

```
┌─────────────────────────────────────────────────────────┐
│  Étape 4/5 : Critères de qualification                 │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Capacité technique (art. 59 loi 2020-26)             │
│  - Expérience générale : [5] ans (de 5 à 10 ans)      │
│  - Acquisitions similaires : [3] marchés (recommandé) │
│  - Valeur min unitaire : [125 000 000] FCFA           │
│    (= 0,5 fois le montant marché, art. footnote 44)   │
│                                                         │
│  Capacité financière (art. 60)                        │
│  - CA min annuel : [375 000 000] FCFA (1,5x montant)  │
│  - Disponibilités min : [50 000 000] FCFA             │
│                                                         │
│  Personnel-clé : [Configurer le tableau]              │
│  Matériel : [Configurer le tableau]                   │
│                                                         │
│  [< Retour]                       [Continuer >]        │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Écran 6G — Wizard étape 5/5 : Calendrier et publication

```
┌─────────────────────────────────────────────────────────┐
│  Étape 5/5 : Calendrier prévisionnel                   │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Date de lancement (publication AAO) :                │
│  [ 15 mai 2026 ▼ ]                                     │
│                                                         │
│  Date limite remise des offres :                      │
│  [ 5 juin 2026 ▼ ]                                     │
│  ⚠ Vous avez prévu 21 jours calendaires (minimum 21)  │
│                                                         │
│  Date prévisionnelle d'ouverture des plis :           │
│  [ 5 juin 2026 14h00 ▼ ]                               │
│                                                         │
│  Lieu de dépôt des offres :                           │
│  [ Secrétariat PRMP, Mairie Cotonou, RDC ▼ ]          │
│                                                         │
│  [< Retour]            [Générer le DAO maintenant >]   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Écran 6H — Génération en cours

```
┌─────────────────────────────────────────────────────────┐
│  Votre DAO est en cours de génération...               │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ⏳ Étape 1/8 : Chargement du modèle ARMP officiel ✓   │
│  ⏳ Étape 2/8 : Application de vos données            │
│  ⏳ Étape 3/8 : Vérification réglementaire            │
│  ⏳ Étape 4/8 : Adaptation polymorphique              │
│  ⏳ Étape 5/8 : Génération des sections variables     │
│  ⏳ Étape 6/8 : Pré-remplissage des formulaires       │
│  ⏳ Étape 7/8 : Génération du PDF + DOCX              │
│  ⏳ Étape 8/8 : Archivage automatique                 │
│                                                         │
│  Temps estimé : 25 secondes                           │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Écran 6I — DAO généré, ouvert dans Mini-Word

Le DAO complet (160-260 pages selon document-type) est ouvert dans le mini-Word à droite, avec à gauche un panneau de navigation par section. L'utilisatrice peut :
- **Lire et corriger** les sections
- **Cliquer sur les zones jaunes** (variables) pour les modifier
- **Demander à l'assistant** "Reformule cette clause"
- **Valider** quand c'est OK
- **Exporter** en DOCX, PDF, ou les deux

### 3.8 Détail — Étape 7 : Évaluation des offres

#### Écran 7A — Page Marché → "Phase Évaluation"

L'écran change selon la phase du marché. Quand on est en phase Évaluation :

```
┌─────────────────────────────────────────────────────────┐
│  Marché #026 - Acquisition matériel médical           │
│  Phase : Évaluation des offres                         │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  📋 Étapes d'évaluation                                │
│                                                         │
│  1. ✓ Ouverture des plis (PV généré le 12/04/2026)   │
│  2. ⏳ Examen recevabilité (en cours)                  │
│  3. ⏳ Conformité technique                            │
│  4. ⏳ Évaluation financière                           │
│  5. ⏳ Détection OAB                                   │
│  6. ⏳ Classement                                      │
│  7. ⏳ Vérification qualification moins-disant         │
│  8. ⏳ Recommandation et PV attribution                │
│                                                         │
│  [Continuer l'évaluation à l'étape 2]                  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### Écran 7B — Saisie des notes (cas PI Doc 12)

Pour les rapports PI, la PRMP saisit elle-même les notes des 4 évaluateurs (collectées en COE physique) :

```
┌─────────────────────────────────────────────────────────────────┐
│  Saisie des notes - Cabinet Alpha Consulting                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Critère 1 - Nature des activités (10 pts)                      │
│    Évaluateur A : [10] | B : [10] | C : [10] | D : [10]         │
│    → Moyenne NM : 10                                            │
│                                                                  │
│  Critère 2 - Expériences générales (25 pts)                     │
│    Évaluateur A : [22] | B : [20] | C : [23] | D : [21]         │
│    → Moyenne NM : 21,5                                          │
│                                                                  │
│  Critère 3 - Expériences spécifiques (50 pts)                   │
│    Évaluateur A : [45] | B : [38] | C : [44] | D : [40]         │
│    → Moyenne NM : 41,75                                         │
│    ⚠ Écart substantiel détecté entre A (45) et B (38)           │
│       → Justification requise dans le rapport                   │
│                                                                  │
│  Critère 4 - Organisation technique (5 pts)                     │
│    A : [4] | B : [4] | C : [5] | D : [4] → NM : 4,25            │
│                                                                  │
│  Critère 5 - Personnel clé (10 pts)                             │
│    A : [9] | B : [8] | C : [9] | D : [9] → NM : 8,75            │
│                                                                  │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━                 │
│  📊 Note technique totale : 86,25 / 100                          │
│  ✓ Cabinet qualifié (note ≥ 70)                                 │
│                                                                  │
│  [Cabinet précédent]   [Cabinet suivant]                       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

#### Écran 7C — Détection OAB (cas T/F/S Doc 13)

Pour les rapports T/F/S, l'OAB est calculée automatiquement :

```
┌─────────────────────────────────────────────────────────────────┐
│  Détection des offres anormalement basses                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  📐 Formule appliquée (Doc 13 ARMP) :                           │
│  M = 0,80 × (0,6 × Fm + 0,4 × Fc)                              │
│                                                                  │
│  Données :                                                       │
│  • Fm (moyenne offres corrigées) : 245 600 000 FCFA             │
│  • Fc (estimation prévisionnelle) : 250 000 000 FCFA            │
│  • N (nombre offres) : 5                                        │
│                                                                  │
│  → M = 0,80 × (0,6 × 245,6M + 0,4 × 250M)                       │
│  → M = 197 888 000 FCFA                                         │
│                                                                  │
│  ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━                 │
│                                                                  │
│  📋 Vérification des offres :                                   │
│                                                                  │
│  ✓ Beta SARL : 248M FCFA (≥ M)                                  │
│  ✓ Gamma SA : 252M FCFA (≥ M)                                   │
│  🔴 Delta Industries : 180M FCFA (< M = 197,9M)                 │
│     → OFFRE PRÉSUMÉE ANORMALEMENT BASSE                         │
│     [Demander justification au soumissionnaire]                 │
│  ✓ Epsilon Co : 254M FCFA (≥ M)                                 │
│  ✓ Zeta Inc : 245M FCFA (≥ M)                                   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 3.9 Détail — Étape 8 : Suivi exécution

#### Écran 8A — Vue contrat actif

Pour chaque contrat signé, vue dédiée avec :
- Calendrier d'exécution
- Jalons de paiement
- Avenants
- PV de réception (provisoire / définitive)
- Garanties en vigueur
- Pénalités de retard cumulées (si applicable)

---

## 4. L'assistant IA — interface

### 4.1 Volet latéral droit (toujours visible)

L'assistant IA est **toujours présent** dans un volet latéral droit (largeur ~ 30 % de l'écran), réductible.

```
┌──────────────────────────────────────┐
│ 💬 Assistant PRMPpro                │
├──────────────────────────────────────┤
│                                      │
│ Bonjour Marie ! Je peux vous aider  │
│ aujourd'hui ?                       │
│                                      │
│ Quelques suggestions :              │
│ • Quel seuil pour un AOO Travaux ? │
│ • Comment publier sur SIGMaP ?     │
│ • Calculer une garantie 1 %        │
│                                      │
│ ─────────────────────────────────── │
│                                      │
│ [Tapez votre question ici...]      │
│                                      │
└──────────────────────────────────────┘
```

### 4.2 Pop-up rapide (Ctrl+K)

Raccourci clavier ouvre une **palette de commandes** :

```
┌──────────────────────────────────────┐
│ 🔍 Que voulez-vous faire ?          │
├──────────────────────────────────────┤
│ ▸ Démarrer un nouveau marché        │
│ ▸ Importer un PTAB                  │
│ ▸ Voir mon dashboard                │
│ ▸ Question à l'assistant            │
│ ▸ Ouvrir mon dernier DAO            │
│ ▸ ...                                │
└──────────────────────────────────────┘
```

### 4.3 Suggestions contextuelles

Selon l'écran où on se trouve, l'assistant affiche **des suggestions adaptées** :

- Sur l'écran PPM : "Voulez-vous vérifier la conformité ?"
- Sur l'écran DAO : "Reformuler cette clause ?"
- Sur l'écran Évaluation : "Justifier cet écart de note ?"

### 4.4 Citations des sources

Quand l'assistant donne une réponse métier, il **cite ses sources** systématiquement :

```
PRMP : "Quel est le seuil pour un AOO national pour les travaux ?"

Assistant : "Le seuil de passation pour les marchés de travaux est de
[montant] FCFA selon le décret n°2020-600 fixant les seuils.
Au-dessous, la procédure est une DRP Travaux (Doc 8 ARMP) ou DC
Travaux (Doc 11 ARMP) selon le seuil de dispense.

📚 Sources :
• Décret n°2020-600 du 23 décembre 2020
• Fiche métier 1 - AOO Travaux
• Spécification Doc 8 - DRP Travaux"
```

---

## 5. Dashboard principal

### 5.1 Layout

```
┌────────────────────────────────────────────────────────────────────┐
│ PRMPpro          Mairie de Parakou - Marie K.    [🔔 3]  [⚙]  [💬] │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  📊 Tableau de bord 2026                                          │
│                                                                    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌──────────┐ │
│  │ Marchés     │  │ En cours    │  │ Achevés     │  │ Alertes  │ │
│  │   28        │  │    11       │  │    14       │  │    3 🔴  │ │
│  └─────────────┘  └─────────────┘  └─────────────┘  └──────────┘ │
│                                                                    │
│  📈 Avancement global du PPM                                      │
│  [██████████████░░░░░░░░░░░░░░] 47 %                              │
│                                                                    │
│  ⚠ Marchés en alerte                                              │
│  • Marché #023 : recours en cours (J-3)                           │
│  • Marché #019 : pièces non reçues à J+3                          │
│  • Marché #017 : délai de réponse demain                          │
│                                                                    │
│  📅 Prochaines échéances                                          │
│  • Mardi 28/04 : ouverture des plis Marché #026                   │
│  • Jeudi 30/04 : décision sur recours #023                        │
│  • Lundi 04/05 : signature contrat Marché #021                    │
│                                                                    │
│  [+ Lancer un nouveau marché]   [Voir tous les marchés]           │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

### 5.2 Vues alternatives

L'utilisatrice peut basculer entre :
- **Vue cartes** (par défaut)
- **Vue liste** (tableau dense)
- **Vue calendrier** (échéances dans le mois)
- **Vue Gantt** (planning de tous les marchés)

---

## 6. Mobile (V1.5)

L'interface est **responsive** dès la V1, mais les **fonctionnalités complexes (mini-Excel, mini-Word)** sont **dégradées sur mobile** :

- ✅ Mobile V1 : consultation, dashboard, notifications, assistant IA
- 🚧 Mobile V1.5 : édition simple (modifications cellules PPM)
- 🚧 Mobile V2 : app native iOS/Android

---

## 7. Accessibilité

### 7.1 V1

- Contraste WCAG AA respecté
- Navigation au clavier (Tab, Enter, Esc)
- Focus visible
- Alt text sur les icônes

### 7.2 V1.5

- Lecteurs d'écran (ARIA)
- Mode sombre
- Tailles de police ajustables

---

## 8. Internationalisation

### 8.1 V1

- **Français** (par défaut)
- Format dates : JJ/MM/AAAA
- Format montants : 250 000 000 FCFA (espaces)
- Décimal : virgule

### 8.2 V2+

- Anglais
- Wolof / Yoruba / Bariba (en réflexion, dépendant du marché)

---

## 9. Erreurs et états dégradés

### 9.1 Erreur réseau

Toast en haut : "Connexion perdue. Tentative de reconnexion..."
- Sauvegarde locale des modifications
- Synchronisation automatique au retour

### 9.2 Erreur IA

Si l'agent IA ne répond pas :
- Message clair : "Désolé, je n'ai pas pu traiter votre demande. Réessayez dans 1 minute."
- Pas de blocage : l'utilisatrice peut continuer en mode manuel

### 9.3 Erreur de validation

Si une donnée est incohérente :
- Champ surligné en rouge
- Message d'erreur en dessous
- Suggestion de correction

---

## 10. Synthèse — les 60+ écrans à concevoir

### Écrans authentification (5)
- Login, inscription 3 étapes, mot de passe oublié

### Écrans onboarding (4)
- Tour guidé, configuration AC, paramètres seuils

### Écrans PPM (8)
- Liste, import PTAB, vérification extraction, mini-Excel édition, panneau conformité, validation, arrimage, avis général

### Écrans Marchés (15)
- Liste, fiche marché, wizard génération DAO (5 étapes), DAO en mini-Word, suivi workflow, recours

### Écrans Évaluation (10)
- Ouverture plis, recevabilité, conformité technique, saisie notes (PI), évaluation financière, OAB, classement, qualification, recommandation, PV attribution

### Écrans Suivi exécution (5)
- Liste contrats, fiche contrat, jalons, avenants, réceptions

### Écrans Archivage (3)
- Recherche, consultation document, exports

### Écrans Dashboard (4)
- Vue cartes, vue liste, vue calendrier, vue Gantt

### Écrans Paramètres (6)
- Profil PRMP, profil AC, seuils, notifications, abonnement, logs

### Écrans Assistant IA (intégrés partout)
- Volet latéral, pop-up Ctrl+K, fil de conversation

**Total : ~60 écrans uniques à concevoir et développer.**

---

*Fin du document Spécifications Fonctionnelles. Suite : `04-architecture-technique.md` pour la stack technique.*
