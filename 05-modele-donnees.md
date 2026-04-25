# 05 — Modèle de Données

> **Schémas PostgreSQL + pgvector** pour PRMPpro V1.
> 
> ⚠️ Modèle **simplifié** par les décisions D-001 (mono-user) et D-002 (pas d'intégrations).

---

## 1. Vue d'ensemble — 22 tables principales

### 1.1 Carte des tables par domaine

```
┌──────────────────────────────────────────────────────────────────┐
│  IDENTITÉ ET AUTHENTIFICATION (3 tables)                         │
│  ├── users                  ← 1 PRMP par AC                      │
│  ├── autorites_contractantes                                     │
│  └── audit_logs             ← traçabilité immutable              │
├──────────────────────────────────────────────────────────────────┤
│  PLANIFICATION (4 tables)                                        │
│  ├── ptab                                                        │
│  ├── ppm                                                         │
│  ├── ppm_lignes                                                  │
│  └── arrimage_ptab_ppm                                           │
├──────────────────────────────────────────────────────────────────┤
│  MARCHÉS ET DOCUMENTS (8 tables)                                 │
│  ├── marches                                                     │
│  ├── marches_workflow_etapes                                     │
│  ├── documents             ← documents générés (DAO, PV, etc.)   │
│  ├── documents_versions                                          │
│  ├── soumissionnaires                                            │
│  ├── propositions          ← offres reçues (PDF)                 │
│  ├── evaluations                                                 │
│  └── attributions                                                │
├──────────────────────────────────────────────────────────────────┤
│  EXÉCUTION ET POST-ATTRIBUTION (4 tables)                        │
│  ├── contrats                                                    │
│  ├── avenants                                                    │
│  ├── receptions            ← provisoire + définitive             │
│  └── recours                                                     │
├──────────────────────────────────────────────────────────────────┤
│  ASSISTANT IA + RAG (3 tables)                                   │
│  ├── corpus_documents      ← embeddings du corpus métier         │
│  ├── assistant_conversations                                     │
│  └── assistant_messages                                          │
└──────────────────────────────────────────────────────────────────┘
```

**Total : 22 tables** (vs 35-40 si multi-utilisateurs + intégrations) → **simplification massive**.

### 1.2 Conventions

- **Toutes les clés primaires** : `UUID` (générés par DB, `gen_random_uuid()`)
- **Toutes les tables** ont `created_at`, `updated_at`, `deleted_at` (soft delete)
- **Snake_case** pour les noms de tables et colonnes
- **Pluriel** pour les noms de tables (`marches`, pas `marche`)
- **Foreign keys** systématiques avec `ON DELETE` explicite
- **Index** sur toutes les FK et colonnes filtrées fréquemment
- **JSONB** pour les structures variables (configs, métadonnées)
- **TIMESTAMPTZ** pour toutes les dates (UTC)

---

## 2. Identité et authentification

### 2.1 `autorites_contractantes`

L'AC est l'entité racine. Une AC = un client = un compte PRMPpro.

```sql
CREATE TABLE autorites_contractantes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    
    -- Identité
    nom             VARCHAR(255) NOT NULL,
    sigle           VARCHAR(50),
    type_ac         VARCHAR(50) NOT NULL,  -- 'ministere', 'mairie', 'ep', 'hopital', 'societe_etat', 'projet_ptf'
    tutelle_ministerielle VARCHAR(255),
    
    -- Adresse
    adresse         TEXT,
    ville           VARCHAR(100),
    departement     VARCHAR(100),
    bp              VARCHAR(50),
    pays            VARCHAR(50) DEFAULT 'Bénin',
    
    -- Contacts
    telephone       VARCHAR(50),
    fax             VARCHAR(50),
    email           VARCHAR(255),
    site_web        VARCHAR(255),
    
    -- Configuration
    autorite_approbatrice VARCHAR(50),  -- 'ministre_sectoriel' | 'ministre_finances'
    organe_controle_par_defaut VARCHAR(20),  -- 'CCMP' | 'DDCMP' | 'DNCMP'
    seuils_personnalises JSONB,  -- override des seuils par défaut
    
    -- Abonnement
    plan            VARCHAR(20) NOT NULL DEFAULT 'starter',  -- 'starter', 'standard', 'premium'
    trial_ends_at   TIMESTAMPTZ,
    subscription_active BOOLEAN DEFAULT false,
    
    -- Audit
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_ac_type ON autorites_contractantes(type_ac);
CREATE INDEX idx_ac_active ON autorites_contractantes(subscription_active) WHERE deleted_at IS NULL;
```

### 2.2 `users`

Mono-utilisateur PRMP par AC (D-001). Étend `auth.users` Supabase.

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    ac_id           UUID NOT NULL REFERENCES autorites_contractantes(id) ON DELETE RESTRICT,
    
    -- Identité PRMP
    nom             VARCHAR(100) NOT NULL,
    prenom          VARCHAR(100) NOT NULL,
    fonction        VARCHAR(100),  -- 'PRMP titulaire' | 'PRMP suppléant' | 'Cabinet PRMP externalisé'
    telephone       VARCHAR(50),
    
    -- Préférences
    langue          VARCHAR(5) DEFAULT 'fr',
    notifications_config JSONB DEFAULT '{}',  -- {email: true, in_app: true, whatsapp: false}
    
    -- Sécurité
    two_factor_enabled BOOLEAN DEFAULT false,
    last_login_at   TIMESTAMPTZ,
    
    -- Audit
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    -- Contrainte : 1 user par AC en V1
    CONSTRAINT unique_user_per_ac UNIQUE(ac_id)
);

CREATE INDEX idx_users_ac_id ON users(ac_id);
```

> 📝 **Note** : la contrainte `UNIQUE(ac_id)` pourra être supprimée en V1.5 pour permettre les cabinets externalisés multi-AC.

### 2.3 `audit_logs`

Table immutable (append-only) traçant toutes les actions sensibles.

```sql
CREATE TABLE audit_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID REFERENCES users(id) ON DELETE SET NULL,
    ac_id           UUID NOT NULL REFERENCES autorites_contractantes(id),
    
    -- Action
    action_type     VARCHAR(50) NOT NULL,  -- 'create_marche', 'validate_dao', 'sign_contract', etc.
    entity_type     VARCHAR(50) NOT NULL,  -- 'marche', 'document', 'evaluation', etc.
    entity_id       UUID,
    
    -- Données
    payload         JSONB,                 -- Avant/après pour les modifications
    ip_address      INET,
    user_agent      TEXT,
    
    -- Audit
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
    -- Pas d'updated_at, pas de deleted_at : append-only
);

CREATE INDEX idx_audit_logs_ac_id ON audit_logs(ac_id);
CREATE INDEX idx_audit_logs_user_id ON audit_logs(user_id);
CREATE INDEX idx_audit_logs_entity ON audit_logs(entity_type, entity_id);
CREATE INDEX idx_audit_logs_created_at ON audit_logs(created_at DESC);

-- Empêcher UPDATE et DELETE
CREATE RULE audit_logs_no_update AS ON UPDATE TO audit_logs DO INSTEAD NOTHING;
CREATE RULE audit_logs_no_delete AS ON DELETE TO audit_logs DO INSTEAD NOTHING;
```

---

## 3. Planification (PTAB → PPM → Arrimage)

### 3.1 `ptab`

Plan de Travail Annuel Budgétisé importé.

```sql
CREATE TABLE ptab (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ac_id           UUID NOT NULL REFERENCES autorites_contractantes(id) ON DELETE CASCADE,
    
    -- Métadonnées
    annee_budgetaire INTEGER NOT NULL,
    nom             VARCHAR(255),
    fichier_source_path TEXT,  -- Chemin Supabase Storage
    
    -- Contenu extrait (par l'IA)
    lignes_brutes   JSONB,    -- Ce qui est dans le fichier source
    lignes_marches  JSONB,    -- Lignes identifiées comme nécessitant prestataires externes
    lignes_hors_marche JSONB, -- Lignes filtrées
    lignes_ambigues JSONB,    -- Lignes nécessitant validation humaine
    
    -- Statut
    statut          VARCHAR(30) NOT NULL DEFAULT 'imported',  -- 'imported', 'extracted', 'validated'
    
    -- Audit
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    UNIQUE(ac_id, annee_budgetaire)
);

CREATE INDEX idx_ptab_ac_id ON ptab(ac_id);
```

### 3.2 `ppm`

Plan de Passation des Marchés.

```sql
CREATE TABLE ppm (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ac_id           UUID NOT NULL REFERENCES autorites_contractantes(id) ON DELETE CASCADE,
    ptab_id         UUID REFERENCES ptab(id) ON DELETE SET NULL,
    
    -- Métadonnées
    annee_budgetaire INTEGER NOT NULL,
    
    -- Statut
    statut          VARCHAR(30) NOT NULL DEFAULT 'brouillon',
    -- 'brouillon' | 'en_validation' | 'valide' | 'amende'
    
    -- Validation
    valide_le       TIMESTAMPTZ,
    valide_par      UUID REFERENCES users(id),
    signature_hash  VARCHAR(64),  -- SHA-256 du PPM au moment de la validation
    
    -- Statistiques
    nb_lignes       INTEGER DEFAULT 0,
    montant_total_ht NUMERIC(20, 2) DEFAULT 0,
    
    -- Audit
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ,
    
    UNIQUE(ac_id, annee_budgetaire)
);

CREATE INDEX idx_ppm_ac_id ON ppm(ac_id);
CREATE INDEX idx_ppm_statut ON ppm(statut) WHERE deleted_at IS NULL;
```

### 3.3 `ppm_lignes`

Détail des lignes du PPM.

```sql
CREATE TABLE ppm_lignes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ppm_id          UUID NOT NULL REFERENCES ppm(id) ON DELETE CASCADE,
    
    -- Identification
    numero_ordre    INTEGER NOT NULL,
    
    -- Objet
    objet_marche    TEXT NOT NULL,
    description_breve TEXT,
    code_sigmap     VARCHAR(100),
    
    -- Source financement
    source_financement VARCHAR(50),  -- 'BIE' | 'FAR' | 'PTF' | 'BUDGET_NATIONAL' | etc.
    co_financier    VARCHAR(255),
    nom_projet      VARCHAR(255),
    numero_accord_pret VARCHAR(100),
    imputation_budgetaire VARCHAR(100),
    
    -- Caractéristiques marché
    nature_marche   VARCHAR(20) NOT NULL,  -- 'TRAVAUX' | 'SERVICES' | 'FOURNITURES' | 'PI'
    montant_previsionnel_ht NUMERIC(20, 2) NOT NULL,
    montant_previsionnel_ttc NUMERIC(20, 2),
    
    -- Procédure (calculée)
    mode_passation  VARCHAR(20) NOT NULL,
    -- 'AOO_INTERNATIONAL' | 'AOO_NATIONAL' | 'AOP' | 'AOR' 
    -- | 'DRP_T' | 'DRP_FS' | 'DC_T' | 'DC_FS'
    -- | 'SFQC' | 'SFQ' | 'SMC' | 'SCBD' | 'SQC' | 'SCI' | 'SED' | 'DRP_PI' | 'DC_PI'
    methode_pi      VARCHAR(20),  -- Si nature_marche = 'PI'
    
    -- Calendrier prévisionnel
    date_lancement_previsionnel DATE,
    duree_previsionnelle_jours INTEGER,
    
    -- Allotissement
    est_alloti      BOOLEAN DEFAULT false,
    nb_lots         INTEGER,
    
    -- Lien PTAB (arrimage)
    ptab_codes_budgetaires JSONB,  -- [{code, montant_mobilise}]
    
    -- Statut
    statut          VARCHAR(30) DEFAULT 'planifie',  -- 'planifie' | 'lance' | 'en_cours' | 'termine' | 'annule'
    
    -- Audit
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    UNIQUE(ppm_id, numero_ordre)
);

CREATE INDEX idx_ppm_lignes_ppm_id ON ppm_lignes(ppm_id);
CREATE INDEX idx_ppm_lignes_nature ON ppm_lignes(nature_marche);
CREATE INDEX idx_ppm_lignes_mode ON ppm_lignes(mode_passation);
CREATE INDEX idx_ppm_lignes_statut ON ppm_lignes(statut);
```

### 3.4 `arrimage_ptab_ppm`

Tableau d'arrimage généré (peut être recalculé).

```sql
CREATE TABLE arrimage_ptab_ppm (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ppm_id          UUID NOT NULL REFERENCES ppm(id) ON DELETE CASCADE,
    
    -- Données générées
    contenu         JSONB NOT NULL,  -- Tableau d'arrimage complet
    statut          VARCHAR(30) DEFAULT 'genere',  -- 'genere' | 'edite' | 'valide'
    
    -- Audit
    generated_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## 4. Marchés et documents

### 4.1 `marches`

Entité centrale du système.

```sql
CREATE TABLE marches (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    ac_id           UUID NOT NULL REFERENCES autorites_contractantes(id) ON DELETE CASCADE,
    ppm_ligne_id    UUID REFERENCES ppm_lignes(id),  -- NULL si marché hors-PPM (urgence)
    
    -- Identification
    numero_marche   VARCHAR(100) UNIQUE,  -- Numéro interne
    numero_avis_aao VARCHAR(100),
    code_sigmap     VARCHAR(100),
    
    -- Reprise des données PPM (snapshot)
    objet_marche    TEXT NOT NULL,
    nature_marche   VARCHAR(20) NOT NULL,
    montant_previsionnel_ht NUMERIC(20, 2),
    mode_passation  VARCHAR(20) NOT NULL,
    methode_pi      VARCHAR(20),
    est_alloti      BOOLEAN DEFAULT false,
    nb_lots         INTEGER,
    
    -- Variables clés du marché (pour génération DAO)
    variables       JSONB,  -- ~50 à ~150 variables selon document-type
    
    -- État du workflow
    phase_actuelle  VARCHAR(50) NOT NULL DEFAULT 'creation',
    -- 'creation' | 'dao_redaction' | 'dao_publie' | 'reception_offres' 
    -- | 'evaluation' | 'attribution_provisoire' | 'recours' | 'contrat' 
    -- | 'execution' | 'reception_provisoire' | 'reception_definitive' | 'archive'
    
    avancement_pct  NUMERIC(5, 2) DEFAULT 0,
    
    -- Calendrier
    date_creation   TIMESTAMPTZ DEFAULT NOW(),
    date_publication_aao DATE,
    date_limite_remise_offres TIMESTAMPTZ,
    date_ouverture_plis TIMESTAMPTZ,
    date_attribution_provisoire DATE,
    date_signature_contrat DATE,
    date_fin_execution DATE,
    
    -- Champs polymorphisme (selon nature)
    -- Si TRAVAUX/FOURNITURES/SERVICES :
    -- Si PI :
    --   pondération_T_pct, pondération_F_pct, note_minimale, mode_remuneration
    
    -- Audit
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_marches_ac_id ON marches(ac_id);
CREATE INDEX idx_marches_ppm_ligne_id ON marches(ppm_ligne_id);
CREATE INDEX idx_marches_phase ON marches(phase_actuelle);
CREATE INDEX idx_marches_nature ON marches(nature_marche);
```

### 4.2 `marches_workflow_etapes`

Trace de l'avancement workflow par marché.

```sql
CREATE TABLE marches_workflow_etapes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    marche_id       UUID NOT NULL REFERENCES marches(id) ON DELETE CASCADE,
    
    -- Étape
    code_etape      VARCHAR(50) NOT NULL,  -- 'ppm_valide', 'dao_publie', 'offres_recues', etc.
    libelle_etape   VARCHAR(255),
    poids_avancement NUMERIC(5, 2),  -- % d'avancement contribué (0-100)
    
    -- Statut
    statut          VARCHAR(30) NOT NULL DEFAULT 'en_attente',
    -- 'en_attente' | 'en_cours' | 'completee' | 'sautee' | 'echec'
    
    -- Délais
    date_debut_prevue DATE,
    date_fin_prevue DATE,
    date_debut_effective DATE,
    date_fin_effective DATE,
    
    -- Données
    metadata        JSONB,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    UNIQUE(marche_id, code_etape)
);

CREATE INDEX idx_workflow_etapes_marche_id ON marches_workflow_etapes(marche_id);
CREATE INDEX idx_workflow_etapes_statut ON marches_workflow_etapes(statut);
```

### 4.3 `documents`

Tous les documents générés ou uploadés.

```sql
CREATE TABLE documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    marche_id       UUID REFERENCES marches(id) ON DELETE CASCADE,
    ac_id           UUID NOT NULL REFERENCES autorites_contractantes(id) ON DELETE CASCADE,
    
    -- Identification
    type_document   VARCHAR(50) NOT NULL,
    -- 'PPM' | 'AVIS_GENERAL' | 'TDR' | 'PTAB' 
    -- | 'DAO_TRAVAUX' | 'DAO_SERVICES' | 'DAO_FOURNITURES'
    -- | 'PREQUALIF' | 'PRESELECTION_PI' | 'DP_PI' | 'DRP_PI'
    -- | 'DRP_TRAVAUX' | 'DRP_FS' | 'DC_FS' | 'DC_TRAVAUX'
    -- | 'RAPPORT_EVAL_PI' | 'RAPPORT_EVAL_TFS' | 'PV_OUVERTURE' | 'PV_ATTRIBUTION'
    -- | 'CONTRAT' | 'AVENANT' | 'PV_RECEPTION' | 'FICHE_RETRAIT'
    
    titre           VARCHAR(500),
    
    -- Storage
    docx_path       TEXT,  -- Supabase Storage
    pdf_path        TEXT,
    pdfa_path       TEXT,  -- Pour archivage légal
    
    -- Métadonnées
    contenu_html    TEXT,  -- Pour Mini-Word
    variables_utilisees JSONB,
    metadata        JSONB,
    
    -- Statut
    statut          VARCHAR(30) NOT NULL DEFAULT 'brouillon',
    -- 'brouillon' | 'genere' | 'en_revision' | 'valide' | 'publie' | 'archive'
    
    -- Validation
    valide_le       TIMESTAMPTZ,
    valide_par      UUID REFERENCES users(id),
    signature_hash  VARCHAR(64),
    version_active_id UUID,  -- Pointe vers documents_versions
    
    -- Audit
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    deleted_at      TIMESTAMPTZ
);

CREATE INDEX idx_documents_marche_id ON documents(marche_id);
CREATE INDEX idx_documents_type ON documents(type_document);
CREATE INDEX idx_documents_statut ON documents(statut);
```

### 4.4 `documents_versions`

Historique des versions de chaque document.

```sql
CREATE TABLE documents_versions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    document_id     UUID NOT NULL REFERENCES documents(id) ON DELETE CASCADE,
    
    numero_version  INTEGER NOT NULL,
    contenu_html    TEXT,
    docx_path       TEXT,
    pdf_path        TEXT,
    
    diff_resume     JSONB,  -- Résumé des changements vs version précédente
    auteur_id       UUID REFERENCES users(id),
    commentaire     TEXT,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    UNIQUE(document_id, numero_version)
);

CREATE INDEX idx_documents_versions_document_id ON documents_versions(document_id);
```

### 4.5 `soumissionnaires`

Cabinets/entreprises ayant soumissionné.

```sql
CREATE TABLE soumissionnaires (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    marche_id       UUID NOT NULL REFERENCES marches(id) ON DELETE CASCADE,
    
    -- Identité
    nom             VARCHAR(255) NOT NULL,
    type_entite     VARCHAR(30),  -- 'SARL' | 'SA' | 'EI' | 'GROUPEMENT' | etc.
    rccm            VARCHAR(100),
    nationalite     VARCHAR(50),  -- 'BJ' | 'CI' | 'TG' | etc. (codes pays UEMOA)
    pays            VARCHAR(50),
    
    -- Contact
    representant_legal VARCHAR(255),
    fonction_representant VARCHAR(100),
    adresse         TEXT,
    telephone       VARCHAR(50),
    email           VARCHAR(255),
    
    -- Groupement
    est_groupement  BOOLEAN DEFAULT false,
    membres_groupement JSONB,  -- [{nom, role, nationalite}]
    chef_de_file    VARCHAR(255),
    
    -- Spécifique PI
    cabinet_naissant BOOLEAN DEFAULT false,  -- < 3 ans d'existence
    
    -- Audit
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_soumissionnaires_marche_id ON soumissionnaires(marche_id);
CREATE INDEX idx_soumissionnaires_nationalite ON soumissionnaires(nationalite);
```

### 4.6 `propositions`

Offres reçues (PDF + extraction structurée).

```sql
CREATE TABLE propositions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    marche_id       UUID NOT NULL REFERENCES marches(id) ON DELETE CASCADE,
    soumissionnaire_id UUID NOT NULL REFERENCES soumissionnaires(id) ON DELETE CASCADE,
    
    -- Type d'enveloppe (pour PI : technique + financière séparées)
    type_enveloppe  VARCHAR(20) NOT NULL,  -- 'OFFRE_UNIQUE' | 'TECHNIQUE' | 'FINANCIERE'
    
    -- Storage
    pdf_path        TEXT,
    
    -- Réception
    date_reception  TIMESTAMPTZ NOT NULL,
    cachet_reception VARCHAR(100),
    
    -- Extraction IA
    extraction_status VARCHAR(20) DEFAULT 'pending',  -- 'pending' | 'extracted' | 'failed'
    contenu_extrait JSONB,  -- Sections TECH-1..10 ou FIN-1..5 ou bordereau T/F/S
    
    -- Données extraites principales
    montant_offre_brut NUMERIC(20, 2),
    monnaie         VARCHAR(10) DEFAULT 'XOF',
    
    -- Recevabilité
    recevabilite    JSONB,  -- {pieces: [{nom, presence: bool}], status: 'recevable'|'non_recevable'}
    
    -- Audit
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_propositions_marche_id ON propositions(marche_id);
CREATE INDEX idx_propositions_soum_id ON propositions(soumissionnaire_id);
```

### 4.7 `evaluations`

Détails d'évaluation par soumissionnaire.

```sql
CREATE TABLE evaluations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    marche_id       UUID NOT NULL REFERENCES marches(id) ON DELETE CASCADE,
    soumissionnaire_id UUID NOT NULL REFERENCES soumissionnaires(id) ON DELETE CASCADE,
    
    -- Notation technique
    notes_par_critere JSONB,
    -- Pour PI : { critere_1: { A: 10, B: 9, C: 10, D: 10, NM: 9.75 }, ... }
    -- Pour TFS : { recevabilite: 'OK', conformite_tech: 'OK', ... }
    
    note_technique_totale NUMERIC(8, 4),
    note_minimale_atteinte BOOLEAN,
    
    -- Évaluation financière
    prix_offre_corrige NUMERIC(20, 2),
    prix_offre_apres_rabais NUMERIC(20, 2),
    prix_apres_preferences NUMERIC(20, 2),
    note_financiere NUMERIC(8, 4),  -- Sf normalisé pour SFQC
    
    -- Score combiné (SFQC)
    score_combine   NUMERIC(8, 4),
    
    -- Statut
    qualifie_techniquement BOOLEAN,
    offre_anormalement_basse BOOLEAN,
    justification_oab TEXT,
    rang            INTEGER,  -- Classement final
    
    -- Détail conversion monétaire (Doc 13)
    conversion_monetaire JSONB,  -- {monnaie_origine, montant, taux_bceao, date_taux}
    
    -- Préférences appliquées
    preferences_appliquees JSONB,
    
    -- Audit
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    UNIQUE(marche_id, soumissionnaire_id)
);

CREATE INDEX idx_evaluations_marche_id ON evaluations(marche_id);
CREATE INDEX idx_evaluations_rang ON evaluations(marche_id, rang);
```

### 4.8 `attributions`

Attribution provisoire et définitive.

```sql
CREATE TABLE attributions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    marche_id       UUID NOT NULL REFERENCES marches(id) ON DELETE CASCADE,
    soumissionnaire_id UUID NOT NULL REFERENCES soumissionnaires(id) ON DELETE RESTRICT,
    
    -- Type
    type_attribution VARCHAR(20) NOT NULL,  -- 'provisoire' | 'definitive'
    lot_concerne    INTEGER,  -- Si allotissement, NULL sinon
    
    -- Montant
    montant_attribue NUMERIC(20, 2) NOT NULL,
    monnaie         VARCHAR(10) DEFAULT 'XOF',
    
    -- Justification
    justification   TEXT,
    
    -- Workflow post-attribution (règle transversale 3j ouvrables)
    date_notification TIMESTAMPTZ NOT NULL,
    date_limite_pieces TIMESTAMPTZ,  -- = notification + 3 j ouvrables
    pieces_recues_le TIMESTAMPTZ,
    pieces_ok       BOOLEAN DEFAULT false,
    date_limite_recours TIMESTAMPTZ,
    recours_depose  BOOLEAN DEFAULT false,
    
    -- Statut
    statut          VARCHAR(30) NOT NULL DEFAULT 'notifiee',
    -- 'notifiee' | 'pieces_attendues' | 'pieces_recues' | 'recours_en_cours' 
    -- | 'confirmee' | 'annulee'
    
    -- Audit
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_attributions_marche_id ON attributions(marche_id);
CREATE INDEX idx_attributions_soum_id ON attributions(soumissionnaire_id);
```

---

## 5. Exécution et post-attribution

### 5.1 `contrats`

```sql
CREATE TABLE contrats (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    marche_id       UUID NOT NULL REFERENCES marches(id) ON DELETE CASCADE,
    attribution_id  UUID NOT NULL REFERENCES attributions(id) ON DELETE RESTRICT,
    
    -- Identification
    numero_contrat  VARCHAR(100) UNIQUE,
    
    -- Dates
    date_signature  DATE NOT NULL,
    date_notification DATE,
    date_demarrage  DATE,
    date_fin_prevue DATE,
    duree_jours     INTEGER,
    
    -- Montant
    montant_ht      NUMERIC(20, 2) NOT NULL,
    montant_ttc     NUMERIC(20, 2),
    monnaie         VARCHAR(10) DEFAULT 'XOF',
    
    -- Garanties
    garantie_bonne_execution_pct NUMERIC(5, 2),
    garantie_bonne_execution_montant NUMERIC(20, 2),
    garantie_avance_pct NUMERIC(5, 2),
    garantie_retenue_pct NUMERIC(5, 2),
    
    -- Mode rémunération (PI)
    mode_remuneration VARCHAR(20),  -- 'forfaitaire' | 'temps_passe'
    
    -- Calendrier paiements
    echeancier_paiements JSONB,
    
    -- Pénalités
    penalite_retard_pct_jour NUMERIC(5, 2),
    penalite_plafond_pct NUMERIC(5, 2),
    penalites_cumulees NUMERIC(20, 2) DEFAULT 0,
    
    -- Statut
    statut          VARCHAR(30) NOT NULL DEFAULT 'signe',
    -- 'signe' | 'en_execution' | 'reception_provisoire' | 'reception_definitive' 
    -- | 'execute' | 'resilie' | 'archive'
    
    -- Storage
    contrat_pdf_path TEXT,
    
    -- Audit
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_contrats_marche_id ON contrats(marche_id);
CREATE INDEX idx_contrats_statut ON contrats(statut);
```

### 5.2 `avenants`

```sql
CREATE TABLE avenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contrat_id      UUID NOT NULL REFERENCES contrats(id) ON DELETE CASCADE,
    
    numero_avenant  INTEGER NOT NULL,
    type_avenant    VARCHAR(50),  -- 'augmentation_montant' | 'prolongation_delai' | 'modification_clauses'
    
    -- Modifications
    montant_nouveau NUMERIC(20, 2),
    duree_nouvelle_jours INTEGER,
    description_modifications TEXT,
    justification   TEXT,
    
    -- Validation
    date_signature  DATE,
    pdf_path        TEXT,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    UNIQUE(contrat_id, numero_avenant)
);

CREATE INDEX idx_avenants_contrat_id ON avenants(contrat_id);
```

### 5.3 `receptions`

```sql
CREATE TABLE receptions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    contrat_id      UUID NOT NULL REFERENCES contrats(id) ON DELETE CASCADE,
    
    type_reception  VARCHAR(30) NOT NULL,  -- 'provisoire' | 'definitive' | 'partielle'
    date_reception  DATE NOT NULL,
    
    -- Composition commission (art. 89 CMP)
    membres_commission JSONB,  -- [{nom, fonction, role}]
    
    -- Conclusions
    conformite      VARCHAR(30),  -- 'conforme' | 'reserves' | 'non_conforme'
    reserves        JSONB,  -- [{description, delai_levee}]
    pv_path         TEXT,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_receptions_contrat_id ON receptions(contrat_id);
```

### 5.4 `recours`

```sql
CREATE TABLE recours (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    marche_id       UUID NOT NULL REFERENCES marches(id) ON DELETE CASCADE,
    soumissionnaire_id UUID REFERENCES soumissionnaires(id),
    
    -- Type
    type_recours    VARCHAR(50) NOT NULL,
    -- 'avant_depot' | 'apres_attribution' | 'recours_armp'
    profil_delais   VARCHAR(50) NOT NULL,
    -- 'TFS_PREQUALIF' | 'PI_SEUIL_PASSATION' | 'PI_SOLLICITATION_PRIX'
    
    -- Délais (3 profils différents)
    date_depot      DATE NOT NULL,
    date_limite_decision_prmp DATE NOT NULL,  -- = depot + 3 j (ou 2 j PI sollicitation)
    
    -- Décision PRMP
    decision_prmp   VARCHAR(30),  -- 'favorable' | 'defavorable' | 'sans_suite'
    date_decision_prmp DATE,
    motivation_decision TEXT,
    
    -- Recours ARMP éventuel
    recours_armp_depose BOOLEAN DEFAULT false,
    date_depot_armp DATE,
    decision_armp   VARCHAR(30),
    date_decision_armp DATE,
    
    -- Statut
    statut          VARCHAR(30) NOT NULL DEFAULT 'depose',
    -- 'depose' | 'decision_prmp' | 'decision_armp' | 'cloture'
    
    -- Effet
    procedure_suspendue BOOLEAN DEFAULT true,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_recours_marche_id ON recours(marche_id);
CREATE INDEX idx_recours_statut ON recours(statut);
```

---

## 6. Assistant IA + RAG (pgvector)

### 6.1 `corpus_documents`

Le corpus de connaissance vectorisé.

```sql
-- Activer pgvector
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE corpus_documents (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    
    -- Métadonnées
    type_corpus     VARCHAR(50) NOT NULL,
    -- 'fiche_procedure' | 'specification_doc_armp' | 'regle_juridique' 
    -- | 'manuel_armp' | 'loi_decret' | 'check_list' | 'circulaire'
    
    titre           VARCHAR(500),
    source          VARCHAR(255),  -- ex: 'fiche-1-aoo-travaux.md'
    section         VARCHAR(255),  -- ex: 'I.2 Délais légaux'
    
    -- Contenu
    contenu         TEXT NOT NULL,
    metadata        JSONB,  -- {fiche_num, doc_num, article_loi, etc.}
    
    -- Embeddings (Claude/OpenAI text-embedding ou similaire, dim 1536)
    embedding       vector(1536),
    
    -- Audit
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Index vectoriel pour recherche similarité
CREATE INDEX idx_corpus_embedding ON corpus_documents 
    USING hnsw (embedding vector_cosine_ops);

-- Index full-text pour recherche textuelle complémentaire
CREATE INDEX idx_corpus_contenu_fts ON corpus_documents 
    USING gin (to_tsvector('french', contenu));

CREATE INDEX idx_corpus_type ON corpus_documents(type_corpus);
```

### 6.2 `assistant_conversations`

Historique des conversations PRMP ↔ assistant IA.

```sql
CREATE TABLE assistant_conversations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    ac_id           UUID NOT NULL REFERENCES autorites_contractantes(id) ON DELETE CASCADE,
    
    -- Contexte
    marche_id       UUID REFERENCES marches(id),  -- Si conversation liée à un marché
    titre           VARCHAR(255),  -- Auto-généré
    
    -- Statut
    archivee        BOOLEAN DEFAULT false,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_conversations_user_id ON assistant_conversations(user_id);
CREATE INDEX idx_conversations_marche_id ON assistant_conversations(marche_id);
```

### 6.3 `assistant_messages`

Messages individuels.

```sql
CREATE TABLE assistant_messages (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID NOT NULL REFERENCES assistant_conversations(id) ON DELETE CASCADE,
    
    -- Message
    role            VARCHAR(20) NOT NULL,  -- 'user' | 'assistant' | 'system'
    contenu         TEXT NOT NULL,
    
    -- RAG
    sources_utilisees JSONB,  -- [{corpus_doc_id, score, extrait}]
    
    -- LLM metadata
    model           VARCHAR(50),  -- 'claude-sonnet-4', 'claude-haiku-4-5'
    tokens_input    INTEGER,
    tokens_output   INTEGER,
    duree_ms        INTEGER,
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_messages_conversation_id ON assistant_messages(conversation_id);
CREATE INDEX idx_messages_created_at ON assistant_messages(created_at DESC);
```

---

## 7. Tables de référence (semées au boot)

### 7.1 `seuils_marches` (référence)

Seuils définis par décret n°2020-600.

```sql
CREATE TABLE seuils_marches (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    
    type_ac         VARCHAR(50) NOT NULL,
    nature_marche   VARCHAR(20) NOT NULL,
    type_seuil      VARCHAR(50) NOT NULL,
    -- 'dispense' | 'dc' | 'drp' | 'passation_national' | 'passation_international' | 'communautaire_uemoa'
    
    montant_min     NUMERIC(20, 2),
    montant_max     NUMERIC(20, 2),
    
    valide_a_partir_du DATE,
    valide_jusqu_au DATE,
    base_legale     VARCHAR(255),  -- 'Décret n°2020-600 art. 3'
    
    UNIQUE(type_ac, nature_marche, type_seuil)
);
```

### 7.2 `taux_change_bceao`

Taux de change saisis manuellement (décision D-002).

```sql
CREATE TABLE taux_change_bceao (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    
    devise          VARCHAR(10) NOT NULL,  -- 'EUR' | 'USD' | 'XAF' | etc.
    taux_xof        NUMERIC(15, 6) NOT NULL,  -- 1 unité de devise = X FCFA
    date_taux       DATE NOT NULL,
    source          VARCHAR(50) DEFAULT 'manuel',  -- 'manuel' | 'bceao_api' (V1.5)
    
    saisi_par       UUID REFERENCES users(id),
    
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    
    UNIQUE(devise, date_taux)
);

CREATE INDEX idx_taux_change_devise_date ON taux_change_bceao(devise, date_taux DESC);
```

### 7.3 `regles_juridiques_transversales`

Les 27 règles transversales identifiées dans le corpus.

```sql
CREATE TABLE regles_juridiques_transversales (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    
    code            VARCHAR(50) UNIQUE NOT NULL,  -- 'GARANTIE_1PCT' | 'PUBLICATION_UEMOA' | etc.
    libelle         VARCHAR(255) NOT NULL,
    description     TEXT,
    
    base_legale     VARCHAR(255),  -- 'Art. 68 loi 2020-26'
    
    -- Configuration
    type_regle      VARCHAR(50),  -- 'calcul' | 'delai' | 'validation' | 'workflow'
    parametres      JSONB,
    
    -- Champ d'application
    natures_marche  VARCHAR[] DEFAULT ARRAY['TRAVAUX', 'SERVICES', 'FOURNITURES', 'PI'],
    procedures      VARCHAR[],
    
    actif           BOOLEAN DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## 8. Vues et fonctions utiles

### 8.1 Vue : marchés en alerte

```sql
CREATE VIEW v_marches_en_alerte AS
SELECT 
    m.id, m.numero_marche, m.objet_marche, m.phase_actuelle,
    CASE
        WHEN a.date_limite_pieces < NOW() AND a.pieces_ok = false 
            THEN 'PIECES_NON_RECUES'
        WHEN r.statut = 'depose' AND r.date_limite_decision_prmp < NOW() 
            THEN 'DECISION_RECOURS_EN_RETARD'
        WHEN m.date_limite_remise_offres < NOW() AND m.phase_actuelle = 'dao_publie'
            THEN 'OFFRES_EN_RETARD'
        ELSE 'AUTRE'
    END AS type_alerte
FROM marches m
LEFT JOIN attributions a ON a.marche_id = m.id AND a.type_attribution = 'provisoire'
LEFT JOIN recours r ON r.marche_id = m.id AND r.statut = 'depose'
WHERE m.deleted_at IS NULL
  AND (
    (a.date_limite_pieces < NOW() AND a.pieces_ok = false)
    OR (r.statut = 'depose' AND r.date_limite_decision_prmp < NOW())
    OR (m.date_limite_remise_offres < NOW() AND m.phase_actuelle = 'dao_publie')
  );
```

### 8.2 Fonction : calcul du taux d'avancement

```sql
CREATE OR REPLACE FUNCTION calcul_avancement_marche(p_marche_id UUID)
RETURNS NUMERIC AS $$
DECLARE
    v_avancement NUMERIC;
BEGIN
    SELECT COALESCE(SUM(poids_avancement), 0)
    INTO v_avancement
    FROM marches_workflow_etapes
    WHERE marche_id = p_marche_id 
      AND statut = 'completee';
    
    RETURN v_avancement;
END;
$$ LANGUAGE plpgsql;
```

### 8.3 Fonction : application formule OAB

```sql
CREATE OR REPLACE FUNCTION calcul_oab_seuil(
    p_offres_corrigees NUMERIC[],
    p_estimation_previsionnelle NUMERIC
)
RETURNS NUMERIC AS $$
DECLARE
    v_fm NUMERIC;
    v_n INTEGER;
    v_m NUMERIC;
BEGIN
    v_n := array_length(p_offres_corrigees, 1);
    SELECT AVG(o) INTO v_fm FROM unnest(p_offres_corrigees) o;
    v_m := 0.80 * (0.6 * v_fm + 0.4 * p_estimation_previsionnelle);
    
    RETURN ROUND(v_m, 2);
END;
$$ LANGUAGE plpgsql;
```

---

## 9. Politiques RLS (Row Level Security)

Toutes les tables sensibles ont des politiques RLS pour garantir qu'une PRMP ne voit que ses propres données.

```sql
-- Modèle générique pour toutes les tables liées à une AC
ALTER TABLE marches ENABLE ROW LEVEL SECURITY;

CREATE POLICY "PRMP voit ses propres marches"
ON marches FOR SELECT
USING (
    ac_id IN (SELECT ac_id FROM users WHERE id = auth.uid())
);

CREATE POLICY "PRMP modifie ses propres marches"
ON marches FOR ALL
USING (
    ac_id IN (SELECT ac_id FROM users WHERE id = auth.uid())
);

-- Idem pour : ppm, ppm_lignes, documents, soumissionnaires, propositions, 
--          evaluations, attributions, contrats, avenants, receptions, recours,
--          assistant_conversations, etc.
```

---

## 10. Migrations Alembic

### 10.1 Stratégie

- **Migrations versionnées** dans `alembic/versions/`
- **Pas de modification destructive** sans backup automatique
- **Tests de rollback** systématiques en staging

### 10.2 Migrations clés à prévoir

```
alembic/versions/
├── 001_initial_schema.py                # 22 tables principales
├── 002_seed_seuils_reference.py         # Données seuils
├── 003_seed_regles_juridiques.py        # 27 règles
├── 004_seed_corpus_documents.py         # Corpus métier vectorisé
├── 005_indexes_performance.py
├── 006_rls_policies.py
├── 007_views_fonctions.py
└── ...
```

---

## 11. Estimation taille données

### 11.1 Année 1 (10 AC × 30 marchés)

| Table | Lignes | Taille estimée |
|---|---|---|
| autorites_contractantes | 10 | 5 KB |
| users | 10 | 3 KB |
| ppm + ppm_lignes | 30 | 50 KB |
| marches | 300 | 500 KB |
| documents | 2 000 | 50 MB (incluant DOCX/PDF dans Storage) |
| soumissionnaires | 1 500 | 200 KB |
| propositions | 1 500 | 30 GB (PDFs) |
| evaluations | 1 500 | 500 KB |
| audit_logs | 50 000 | 100 MB |
| corpus_documents | 5 000 | 50 MB (embeddings) |
| **Total** | | **~30-50 GB** |

### 11.2 Année 5 (220 AC × 50 marchés)

Multiplier par ~70 → **~2-3 TB** total Storage. Géré par Supabase Pro.

---

## 12. Index critiques de performance

Récapitulatif des index nécessaires (déjà inclus ci-dessus) :

| Index | Table | Colonnes |
|---|---|---|
| idx_marches_ac_id | marches | ac_id |
| idx_marches_phase | marches | phase_actuelle |
| idx_documents_marche_id | documents | marche_id |
| idx_corpus_embedding | corpus_documents | embedding (HNSW) |
| idx_corpus_contenu_fts | corpus_documents | contenu (GIN tsvector) |
| idx_audit_logs_ac_id | audit_logs | ac_id |

---

## 13. Sauvegardes et restauration

### 13.1 Stratégie

- **Backups continus** Supabase (Point-In-Time Recovery, 7 jours)
- **Backups quotidiens** vers S3 (rétention 30 jours)
- **Backups mensuels** sur stockage froid (rétention 7 ans)
- **Tests de restauration** mensuel

### 13.2 RTO / RPO cibles

- **RTO** (Recovery Time Objective) : 4 heures
- **RPO** (Recovery Point Objective) : 1 heure

---

*Fin du Modèle de Données. Suite : `06-architecture-agents-IA.md` pour le détail des 31 agents IA.*
