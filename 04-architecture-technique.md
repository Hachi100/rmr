# 04 — Architecture Technique

> **La STACK** : technologies, architecture logicielle, déploiement.
> 
> ⚠️ **Décisions structurantes** : mono-utilisateur (D-001) + pas d'intégrations externes (D-002) → architecture **simplifiée et autonome**.

---

## 1. Stack technique consolidée

### 1.1 Vue d'ensemble

```
┌─────────────────────────────────────────────────────────────────┐
│                       FRONTEND                                  │
│  Next.js 14 (App Router)  +  React 18  +  TypeScript           │
│  Tailwind CSS  +  shadcn/ui                                     │
│  TipTap (Mini-Word)  +  Handsontable (Mini-Excel)              │
│  TanStack Query (état serveur)                                  │
│  Zustand (état UI léger)                                        │
└─────────────────────────────────────────────────────────────────┘
                              ↕ HTTP/REST + Server Actions
┌─────────────────────────────────────────────────────────────────┐
│                       BACKEND                                   │
│  FastAPI (Python 3.12)                                          │
│  Pydantic v2 (validation)                                       │
│  SQLAlchemy 2.0 + Alembic (ORM + migrations)                    │
│  Anthropic Claude SDK (Claude Sonnet 4)                         │
│  python-docx + lxml (manipulation DOCX)                        │
│  Celery + Redis (jobs asynchrones)                              │
└─────────────────────────────────────────────────────────────────┘
                              ↕
┌─────────────────────────────────────────────────────────────────┐
│                      DONNÉES                                    │
│  Supabase (PostgreSQL 16 + Auth + Storage)                      │
│  pgvector (extension PostgreSQL pour embeddings)                │
│  Supabase Storage (fichiers DOCX, PDF, archives)                │
│  Redis (cache + queue Celery)                                   │
└─────────────────────────────────────────────────────────────────┘
                              ↕
┌─────────────────────────────────────────────────────────────────┐
│                      EXTERNES                                   │
│  Anthropic API (Claude Sonnet 4 + Claude Haiku 4.5)            │
│  Resend (emails transactionnels)                                │
│  Sentry (monitoring erreurs)                                    │
│  Vercel Analytics + Logflare (logs et métriques)                │
└─────────────────────────────────────────────────────────────────┘
```

**Pas de connecteurs externes** (décision D-002) : pas de SIGMaP API, pas de BCEAO API, pas d'ERP. PRMPpro est autonome.

### 1.2 Justifications de chaque choix

| Choix | Pourquoi |
|---|---|
| **Next.js 14 App Router** | Framework React moderne, SSR/SSG, excellente UX out-of-the-box, vibrant écosystème |
| **TypeScript strict** | Robustesse, autocomplétion IA augmentée par Claude Code |
| **shadcn/ui + Tailwind** | Composants modernes copiés dans le projet (pas de dépendance npm), customisables, design tokens |
| **TipTap** | Éditeur WYSIWYG moderne, extensible, basé Prosemirror, gère bien les tableaux et collaboration future |
| **Handsontable** | Le seul mini-Excel mature en JavaScript pour entreprise |
| **FastAPI** | Python rapide, async natif, génération auto OpenAPI, idéal pour APIs IA |
| **Pydantic v2** | Validation runtime + types Python, parfait pour LLMs structurés |
| **Supabase** | PostgreSQL managé + auth + storage + RLS — gain de temps massif solo dev |
| **pgvector** | Vector DB dans PostgreSQL = pas de service séparé (pas de Pinecone, pas de Weaviate) |
| **Claude Sonnet 4** | Le LLM le plus performant 2026 sur tâches juridiques + Claude Code natif |
| **Claude Haiku 4.5** | LLM rapide et économique pour tâches simples (extraction, classification) |
| **Celery + Redis** | Jobs asynchrones pour génération DOCX longue (~30s) sans bloquer l'UX |

### 1.3 Versions cibles (avril 2026)

| Composant | Version | Note |
|---|---|---|
| Node.js | 20 LTS | Stable |
| Next.js | 14.2.x | App Router stable |
| Python | 3.12 | Type hints modernes |
| FastAPI | 0.110.x | |
| PostgreSQL (Supabase) | 16 | |
| pgvector | 0.7.x | |
| Anthropic SDK | latest | |

---

## 2. Architecture en couches

### 2.1 Couches logiques

```
┌──────────────────────────────────────────────────────────┐
│  COUCHE PRÉSENTATION (Next.js)                           │
│  - Pages (App Router)                                    │
│  - Composants React (shadcn/ui)                          │
│  - Server Actions (mutations)                            │
│  - API Routes (proxy vers backend FastAPI)              │
└──────────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────────┐
│  COUCHE APPLICATION (FastAPI)                            │
│  - Routers (endpoints par domaine)                       │
│  - Schémas Pydantic (validation)                         │
│  - Use cases (logique métier)                            │
└──────────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────────┐
│  COUCHE DOMAINE (Python pur)                             │
│  - Entités métier (Marche, PPM, Document, Soumissionnaire)│
│  - Règles métier (CalculateurOAB, ValidateurSeuils, etc.)│
│  - Agents IA (orchestration)                             │
│  - DocumentPolymorphicEngine                             │
└──────────────────────────────────────────────────────────┘
                          ↓
┌──────────────────────────────────────────────────────────┐
│  COUCHE INFRASTRUCTURE                                   │
│  - Repositories (SQLAlchemy)                             │
│  - LLM clients (Anthropic)                               │
│  - DOCX engine (python-docx + skill ARMP)                │
│  - Storage (Supabase)                                    │
│  - Email (Resend)                                        │
└──────────────────────────────────────────────────────────┘
```

### 2.2 Principes d'architecture

- **Domain-Driven Design (DDD)** light : entités riches, services métier
- **Clean Architecture** : dépendances vers le domaine, pas l'inverse
- **CQRS** allégé : commandes (mutations) vs queries (lectures)
- **Event-driven** pour les workflows longs : événements PostgreSQL + Celery
- **Idempotence** : toutes les actions critiques sont idempotentes (clé unique, retry safe)

---

## 3. Modules backend (FastAPI)

### 3.1 Organisation des routers

```
backend/
├── app/
│   ├── main.py
│   ├── config.py
│   ├── routers/
│   │   ├── auth.py              # Login, signup, password reset
│   │   ├── ac.py                # CRUD AC
│   │   ├── ppm.py               # PPM + arrimage
│   │   ├── avis_general.py      # Génération avis général
│   │   ├── marches.py           # CRUD marchés
│   │   ├── documents.py         # Génération des 14 documents-types
│   │   ├── evaluation.py        # Rapports d'évaluation (Doc 12, 13)
│   │   ├── archivage.py         # Recherche, consultation, exports
│   │   ├── dashboard.py         # Métriques, alertes, KPIs
│   │   ├── assistant.py         # Assistant IA conversationnel
│   │   ├── notifications.py     # Email + in-app
│   │   └── webhooks.py          # Stripe (paiements)
│   ├── schemas/                 # Pydantic
│   ├── domain/                  # Entités + services métier
│   ├── infrastructure/          # Repos, clients externes, DOCX engine
│   └── workers/                 # Tâches Celery
├── tests/
└── alembic/                     # Migrations
```

### 3.2 Routers principaux

#### `routers/marches.py`

```python
@router.post("/marches")
async def creer_marche(
    payload: CreerMarcheRequest,
    user: PRMPUser = Depends(get_current_user),
) -> MarcheResponse:
    """Crée un nouveau marché à partir d'une ligne PPM."""
    ...

@router.post("/marches/{marche_id}/generer-dao")
async def generer_dao(
    marche_id: UUID,
    payload: GenererDAORequest,
    user: PRMPUser = Depends(get_current_user),
) -> JobResponse:
    """Lance la génération asynchrone d'un DAO."""
    job = await job_service.creer_job_generation_dao(marche_id, payload, user)
    return JobResponse(job_id=job.id, status="queued")

@router.get("/marches/{marche_id}/jobs/{job_id}")
async def get_job_status(...) -> JobStatusResponse:
    """Polling du statut d'un job."""
    ...
```

#### `routers/assistant.py`

```python
@router.post("/assistant/chat")
async def chat(
    payload: ChatRequest,
    user: PRMPUser = Depends(get_current_user),
) -> StreamingResponse:
    """Endpoint streaming pour conversation avec l'assistant IA."""
    return StreamingResponse(
        assistant_service.stream_response(payload, user),
        media_type="text/event-stream"
    )
```

### 3.3 Services métier (domaine)

```
domain/
├── entities/
│   ├── ac.py
│   ├── ppm.py
│   ├── marche.py
│   ├── document.py
│   ├── soumissionnaire.py
│   └── evaluation.py
├── services/
│   ├── document_polymorphic_engine.py    # ⭐ Moteur générique
│   ├── calculateur_oab.py                # M = 0,80 × (0,6×Fm + 0,4×Fc)
│   ├── calculateur_garantie.py
│   ├── calculateur_taux_journalier_pi.py # PI temps passé
│   ├── calculateur_note_combinee_sfqc.py # S = St×T% + Sf×P%
│   ├── calculateur_note_moyenne_4eval.py # Notation collégiale PI
│   ├── calculateur_preferences_uemoa.py
│   ├── moteur_evaluation_pi.py           # Doc 12
│   ├── moteur_evaluation_tfs.py          # Doc 13
│   ├── validateur_seuils.py
│   ├── validateur_juridique.py           # Vérification 27 règles
│   ├── validateur_coherence_fin.py       # FIN-2 = ΣFIN-3 etc.
│   ├── workflow_post_attribution.py      # J+3 pièces, J+5 recours
│   ├── liste_candidats_potentiels_dc.py  # AMI annuel DC
│   └── publication_ami_pi_manager.py
└── agents/
    ├── orchestrateur.py                   # Pilotage des agents
    ├── extracteur_ptab.py
    ├── extracteur_tdr_travaux.py
    ├── extracteur_tdr_services.py
    ├── extracteur_tdr_fournitures.py
    ├── extracteur_tdr_pi.py
    ├── extracteur_proposition_pdf.py
    ├── redacteur_dao_travaux.py
    ├── redacteur_dao_services.py
    ├── redacteur_dao_fournitures.py
    ├── redacteur_dp_pi.py
    ├── redacteur_drp_travaux.py            # extends redacteur_dao_travaux
    ├── redacteur_drp_services.py           # extends redacteur_dao_services
    ├── redacteur_drp_fournitures.py        # extends redacteur_dao_fournitures
    ├── redacteur_drp_fs.py                 # combiné F/S
    ├── redacteur_drp_pi.py                 # extends redacteur_dp_pi
    ├── redacteur_dc_travaux.py             # extends redacteur_drp_travaux
    ├── redacteur_dc_fs.py                  # extends redacteur_drp_fs
    ├── redacteur_dc_pi.py                  # extends redacteur_drp_pi
    ├── redacteur_prequalification.py
    ├── redacteur_preselection_pi.py
    ├── redacteur_avis_general.py
    ├── evaluateur_pi.py                    # Doc 12
    ├── evaluateur_tfs.py                   # Doc 13
    ├── analyste_offres_oab.py              # Calcul OAB + workflow justif
    ├── juriste_conformite.py               # Validation 27 règles
    ├── suivi_procedure.py                  # Workflows + alertes
    ├── suivi_execution.py                  # Suivi contrats
    ├── archiviste.py                       # Archivage légal
    ├── recherche_corpus.py                 # RAG queries
    ├── assistant_conversationnel.py        # Module M10
    └── pre_notation_evaluation.py          # Suggestions IA notation
```

**Total : ~31 agents + ~14 services métier transversaux** (alignés avec l'analyse documentaire faite).

---

## 4. Module DOCX (cœur de la valeur)

### 4.1 Architecture du module DOCX

C'est **la couche la plus complexe** du backend. Elle gère la génération des 14 documents-types ARMP.

```
infrastructure/docx/
├── armp_skill_loader.py              # Charge les sources ARMP
├── docx_unpacker.py                  # unpack DOCX → XML
├── docx_packer.py                    # pack XML → DOCX
├── placeholder_engine.py             # Remplace les [insérer xxx]
├── conditional_blocks_engine.py      # Active/désactive blocs
├── document_polymorphic_engine.py    # ⭐ Polymorphisme F/S, T/F/S, méthode PI
├── footnotes_processor.py            # Traite les 580+ règles métier
├── tables_filler.py                  # Remplit les 27 tables des outputs
├── numbering_renumber.py             # Recalcule la numérotation
├── toc_regenerator.py                # Régénère la table des matières
├── pdf_converter.py                  # DOCX → PDF (LibreOffice headless)
└── archive_generator.py              # PDF/A pour archivage légal
```

### 4.2 Pipeline de génération d'un document

```python
async def generer_document(
    document_type: DocumentType,
    marche: Marche,
    variables: dict,
    pivot_value: Optional[str] = None,  # F/S, T/F/S, méthode PI
) -> Document:
    """Pipeline complet de génération d'un document-type ARMP."""
    
    # 1. Charger le DOCX source ARMP officiel
    source_path = ArmpSkillLoader.get_source(document_type)
    working_copy = await copy_to_working_dir(source_path)
    
    # 2. Unpack
    unpacked = DocxUnpacker.unpack(working_copy)
    
    # 3. Charger les configurations YAML
    placeholders_config = load_yaml(f"config/{document_type}/placeholder_mapping.yaml")
    footnotes_config = load_yaml(f"config/{document_type}/footnotes_rules.yaml")
    blocks_config = load_yaml(f"config/{document_type}/conditional_blocks.yaml")
    
    # 4. Appliquer les transformations
    
    # a. Polymorphisme (si applicable)
    if pivot_value:
        unpacked = DocumentPolymorphicEngine.apply(unpacked, pivot_value)
    
    # b. Remplacer les placeholders
    unpacked = PlaceholderEngine.replace(unpacked, placeholders_config, variables)
    
    # c. Activer/désactiver les blocs conditionnels
    unpacked = ConditionalBlocksEngine.apply(unpacked, blocks_config, variables)
    
    # d. Traiter les footnotes (suppression, alias)
    unpacked = FootnotesProcessor.process(unpacked, footnotes_config, variables)
    
    # e. Pour les rapports d'évaluation : remplir les tables
    if document_type in [DocumentType.RAPPORT_EVAL_PI, DocumentType.RAPPORT_EVAL_TFS]:
        unpacked = TablesFiller.fill(unpacked, variables)
    
    # f. Régénération numérotation + TOC
    unpacked = NumberingRenumber.recompute(unpacked)
    unpacked = TocRegenerator.regenerate(unpacked)
    
    # 5. Pack
    output_path = DocxPacker.pack(unpacked)
    
    # 6. Conversion PDF
    pdf_path = await PdfConverter.convert(output_path)
    
    # 7. Validation technique
    DocxValidator.validate(output_path)
    
    # 8. Archivage
    document = await ArchiveGenerator.archive(
        marche=marche,
        docx_path=output_path,
        pdf_path=pdf_path,
        type=document_type,
        metadata={"generated_at": datetime.utcnow(), ...}
    )
    
    return document
```

### 4.3 Configurations YAML par document

```
config/
├── common/
│   ├── placeholder_mapping_shared.yaml
│   ├── footnotes_rules_shared.yaml      # 27 règles transversales
│   └── conditional_blocks_shared.yaml
├── dao_travaux/
│   ├── placeholder_mapping.yaml
│   ├── footnotes_rules.yaml             # 65 règles
│   └── conditional_blocks.yaml
├── dao_services/
│   ├── placeholder_mapping.yaml
│   ├── footnotes_rules.yaml             # 81 règles
│   └── conditional_blocks.yaml
├── dao_fournitures/
│   ├── placeholder_mapping.yaml
│   ├── footnotes_rules.yaml             # 68 règles
│   └── conditional_blocks.yaml
├── prequalification/
├── preselection_pi/
├── dp_pi/
├── drp_pi/
├── drp_travaux/
├── drp_fs/
├── dc_fs/
├── dc_travaux/
├── rapport_eval_pi/
├── rapport_eval_tfs/
└── fiche_retrait/
```

**Total : ~14 dossiers × 3 fichiers YAML = ~42 fichiers de configuration** + 1 dossier `common/`.

Ces YAML sont **dérivés directement** des 13 spécifications déjà rédigées (corpus existant).

---

## 5. Architecture frontend (Next.js)

### 5.1 Organisation des dossiers

```
frontend/
├── app/
│   ├── (auth)/
│   │   ├── login/page.tsx
│   │   ├── signup/page.tsx
│   │   └── reset-password/page.tsx
│   ├── (app)/                          # Layout authentifié
│   │   ├── layout.tsx                   # Sidebar + assistant volet droit
│   │   ├── dashboard/page.tsx
│   │   ├── ppm/
│   │   │   ├── page.tsx                 # Liste PPM
│   │   │   └── [id]/
│   │   │       ├── page.tsx             # Mini-Excel PPM
│   │   │       └── arrimage/page.tsx
│   │   ├── marches/
│   │   │   ├── page.tsx                 # Liste marchés
│   │   │   └── [id]/
│   │   │       ├── page.tsx             # Vue marché
│   │   │       ├── generer-dao/page.tsx # Wizard 5 étapes
│   │   │       ├── evaluation/page.tsx
│   │   │       └── recours/page.tsx
│   │   ├── archives/page.tsx
│   │   ├── parametres/
│   │   │   ├── profil/page.tsx
│   │   │   ├── ac/page.tsx
│   │   │   └── abonnement/page.tsx
│   │   └── layout.tsx
│   ├── api/                             # API Routes (proxy backend)
│   │   ├── auth/[...]/route.ts
│   │   └── chat/route.ts                # Streaming SSE assistant
│   └── layout.tsx                       # Root layout
├── components/
│   ├── ui/                              # shadcn/ui
│   ├── layout/                          # Sidebar, Topbar, AssistantPanel
│   ├── ppm/                             # Composants PPM (Handsontable)
│   ├── editor/                          # Mini-Word (TipTap)
│   ├── marches/                         # Cards, wizards
│   ├── evaluation/                      # Tableaux notation
│   ├── dashboard/                       # Charts, KPIs
│   └── assistant/                       # Chat UI
├── lib/
│   ├── api-client.ts                    # Axios/fetch
│   ├── auth.ts                          # Supabase client
│   ├── docx-renderer.ts                 # Aperçu DOCX
│   ├── utils.ts
│   └── constants.ts
├── hooks/
│   ├── useMarches.ts                    # TanStack Query
│   ├── usePPM.ts
│   └── useAssistant.ts
├── stores/                              # Zustand
│   ├── ui-store.ts
│   └── editor-store.ts
└── types/
    └── api.ts                           # Types générés depuis OpenAPI
```

### 5.2 Composants critiques

#### Mini-Excel (Handsontable)

```typescript
// components/ppm/PPMTable.tsx
import { HotTable } from '@handsontable/react'

export function PPMTable({ ppmId }: Props) {
  const { data, mutate } = usePPM(ppmId)
  
  return (
    <HotTable
      data={data?.lignes}
      colHeaders={PPM_COLUMNS}
      columns={PPM_COLUMN_CONFIG}
      autoColumnSize
      rowHeaders
      contextMenu
      filters
      dropdownMenu
      afterChange={(changes) => {
        if (changes) {
          // Recalculer le mode de passation auto
          // Sauvegarder via Server Action
          mutate(changes)
        }
      }}
      cells={(row, col) => {
        // Validation cellule par cellule
        return getCellValidation(row, col, data)
      }}
    />
  )
}
```

#### Mini-Word (TipTap)

```typescript
// components/editor/MiniWord.tsx
import { useEditor, EditorContent } from '@tiptap/react'
import StarterKit from '@tiptap/starter-kit'
import Table from '@tiptap/extension-table'
// ...

export function MiniWord({ documentId }: Props) {
  const { document, save } = useDocument(documentId)
  
  const editor = useEditor({
    extensions: [StarterKit, Table, ...],
    content: document?.html,
    onUpdate: ({ editor }) => {
      save(editor.getHTML())
    }
  })
  
  return (
    <div className="grid grid-cols-[200px_1fr] gap-4">
      <DocumentNavigation document={document} editor={editor} />
      <EditorContent editor={editor} />
    </div>
  )
}
```

#### Assistant chat (streaming SSE)

```typescript
// components/assistant/AssistantPanel.tsx
export function AssistantPanel() {
  const { messages, sendMessage } = useAssistantChat()
  
  return (
    <aside className="w-[400px] border-l bg-background">
      <div className="flex flex-col h-full">
        <header>...</header>
        
        <ScrollArea className="flex-1">
          {messages.map((msg) => (
            <MessageBubble key={msg.id} message={msg} />
          ))}
        </ScrollArea>
        
        <ChatInput onSend={sendMessage} />
      </div>
    </aside>
  )
}
```

---

## 6. Authentification et autorisation

### 6.1 Authentification (Supabase Auth)

**Mono-utilisateur PRMP** (D-001) → simplification :

- 1 PRMP = 1 user Supabase
- 1 user lié à 1 AC
- Pas de gestion de rôles complexe
- 2FA (TOTP) obligatoire

```python
# domain/entities/user.py
class PRMPUser(BaseModel):
    id: UUID
    email: str
    nom: str
    prenom: str
    fonction: str
    ac_id: UUID                      # 1 user → 1 AC
    ac: Optional[AutoriteContractante]
    created_at: datetime
    last_login_at: Optional[datetime]
    two_factor_enabled: bool = True   # Obligatoire
```

### 6.2 Row Level Security (RLS)

Toutes les tables ont des politiques RLS Supabase :

```sql
-- Exemple sur table marches
ALTER TABLE marches ENABLE ROW LEVEL SECURITY;

CREATE POLICY "PRMP voit ses propres marchés"
ON marches FOR SELECT
USING (ac_id IN (SELECT ac_id FROM users WHERE id = auth.uid()));

CREATE POLICY "PRMP peut modifier ses propres marchés"
ON marches FOR UPDATE
USING (ac_id IN (SELECT ac_id FROM users WHERE id = auth.uid()));
```

---

## 7. Stockage des fichiers

### 7.1 Supabase Storage — buckets

```
supabase-storage/
├── armp-sources/          # Sources ARMP officielles (read-only)
│   ├── doc01-dao-travaux.docx
│   ├── doc02-dao-services.docx
│   └── ...
├── ac-uploads/            # Fichiers uploadés par les PRMPs
│   ├── {ac_id}/
│   │   ├── ptab/
│   │   ├── tdr/
│   │   └── propositions/
├── generated/             # Documents générés
│   ├── {ac_id}/
│   │   ├── {marche_id}/
│   │   │   ├── dao.docx
│   │   │   ├── dao.pdf
│   │   │   └── pv-attribution.docx
└── archives/              # Archivage légal long terme
    ├── {ac_id}/
    │   └── {annee}/
    │       └── ...
```

### 7.2 Politiques de rétention

| Bucket | Rétention | Format |
|---|---|---|
| `armp-sources` | Permanent | DOCX original |
| `ac-uploads` | Tier abonnement (2/5/10 ans) | Format upload |
| `generated` | Tier abonnement | DOCX + PDF |
| `archives` | 10 ans minimum (légal) | PDF/A |

---

## 8. Asynchronisme et jobs

### 8.1 Architecture Celery + Redis

Les tâches longues (génération DOCX, extraction PDF, etc.) sont **asynchrones** :

```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│  FastAPI    │  push   │   Redis     │  pull   │   Celery    │
│  (REST)     │ ──────> │   (queue)   │ ──────> │  (workers)  │
└─────────────┘         └─────────────┘         └─────────────┘
      │                                                 │
      │ status polling                                  │
      └─────────────────────────────────────────────────┘
                      Status DB
```

### 8.2 Tâches Celery principales

```python
# workers/tasks.py

@celery_app.task(bind=True, max_retries=3)
def generer_dao_async(self, marche_id: str, variables: dict):
    """Génère un DAO de manière asynchrone (~30s)."""
    try:
        document = generer_document_sync(marche_id, variables)
        return {"document_id": str(document.id), "status": "completed"}
    except Exception as e:
        raise self.retry(exc=e, countdown=60)


@celery_app.task
def extraire_propositions_pdf_async(marche_id: str, file_paths: list[str]):
    """Extrait par LLM les sections TECH/FIN des PDFs uploadés."""
    ...


@celery_app.task
def envoyer_alertes_workflow_async():
    """Tâche planifiée toutes les heures : envoie les alertes J-3, J-7, etc."""
    ...
```

### 8.3 Polling côté frontend

```typescript
// Sur l'écran de génération
const { data: jobStatus } = useQuery({
  queryKey: ['job', jobId],
  queryFn: () => apiClient.getJobStatus(jobId),
  refetchInterval: (data) => {
    if (data?.status === 'completed' || data?.status === 'failed') return false
    return 2000 // poll every 2s
  },
})
```

---

## 9. Cache et performance

### 9.1 Stratégie de cache

| Données | Cache | TTL |
|---|---|---|
| Profil AC | Redis | 1 heure |
| Configuration seuils | Redis | 24 heures |
| Embeddings RAG | pgvector (persistant) | Permanent |
| Réponses LLM courantes | Redis | 7 jours |
| Métriques dashboard | Redis | 5 minutes |

### 9.2 Optimisations frontend

- **Server Components** par défaut (Next.js 14)
- **Streaming** pour les longues réponses (Suspense)
- **Prefetch** des routes probables
- **Debounce** sur les saisies (mini-Excel notamment)
- **Virtualization** pour les longues listes (TanStack Virtual)

### 9.3 Optimisations LLM

- **Prompt caching** Anthropic activé (réduit coût ~75 %)
- **Batch processing** quand possible (extraction multiple PDFs)
- **Modèle adapté à la tâche** :
  - Claude Sonnet 4 : génération de documents, raisonnement complexe
  - Claude Haiku 4.5 : classification, extraction simple, réponses rapides

---

## 10. Sécurité

### 10.1 Principes

- **Defense in depth** : plusieurs couches (HTTPS, auth, RLS, validation)
- **Least privilege** : chaque user voit uniquement ses données
- **Secret management** : variables d'environnement, pas de secrets en clair
- **Audit logging** : toutes les actions sensibles tracées (table immutable)

### 10.2 Sécurité applicative

| Couche | Mesure |
|---|---|
| **Réseau** | TLS 1.3, HSTS, CSP strict |
| **Auth** | Supabase Auth + 2FA TOTP |
| **API** | Rate limiting (FastAPI middleware) |
| **DB** | RLS Supabase + chiffrement at-rest |
| **Storage** | URLs signées, pas d'accès public |
| **Logs** | Pas de données sensibles dans les logs |
| **Code** | ESLint security plugins + Bandit (Python) |

### 10.3 Conformité

- **RGPD** (si users européens potentiels) + loi béninoise sur les données personnelles
- **Backups** : 3 copies, 2 régions, vérifiés quotidiennement
- **Tests de pénétration** : annuel à partir de Year 2
- **Plan de reprise d'activité** : RTO 4h, RPO 1h

---

## 11. Déploiement

### 11.1 Environnements

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   LOCAL      │     │   STAGING    │     │     PROD     │
│              │     │              │     │              │
│ Docker Compose│ →  │   Vercel     │ →  │   Vercel     │
│ Supabase CLI │     │  Supabase    │     │  Supabase    │
│              │     │  (project    │     │  (project    │
│              │     │  -staging)   │     │   -prod)     │
└──────────────┘     └──────────────┘     └──────────────┘
```

### 11.2 Frontend (Vercel)

- Déploiement automatique sur push `main` (prod) et `staging` (staging)
- Preview deployments par PR
- Edge functions pour les API Routes
- Analytics Vercel intégré

### 11.3 Backend (Render ou Fly.io)

```
- 1 service web FastAPI (auto-scaling)
- 1 service Celery worker
- 1 service Celery beat (tâches planifiées)
- Redis managé
```

Coût estimé Year 1 : **~50-80 USD/mois** total infra (Vercel + Render + Supabase Free puis Pro).

### 11.4 CI/CD

```yaml
# .github/workflows/ci.yml (extrait)
- Lint (ESLint, Prettier, Ruff, Black)
- Type check (TypeScript, mypy)
- Tests unitaires (Vitest, pytest)
- Tests E2E (Playwright) sur les 14 documents-types
- Build
- Deploy (auto sur main et staging)
```

### 11.5 Observabilité

- **Sentry** : erreurs frontend + backend
- **Logflare** ou **Better Stack** : logs centralisés
- **Vercel Analytics** : performance frontend
- **Custom dashboards** Supabase : métriques métier

---

## 12. Choix de bibliothèques tierces (V1)

### 12.1 Frontend

| Domaine | Bibliothèque | Pourquoi |
|---|---|---|
| Framework | Next.js 14 | RSC + App Router |
| UI | shadcn/ui + Tailwind | Customisable, modern |
| Tableaux | Handsontable | Mature, mini-Excel |
| Éditeur WYSIWYG | TipTap | Extensible, tableaux |
| Graphiques | Recharts | Léger, React-native |
| Forms | React Hook Form + Zod | Performant, validation |
| Animations | Framer Motion | Standard de fait |
| Icons | Lucide React | Cohérent, libre |
| State serveur | TanStack Query | Cache + refetch intelligent |
| State client | Zustand | Léger, simple |
| Dates | date-fns | Modulaire, locale fr |

### 12.2 Backend

| Domaine | Bibliothèque |
|---|---|
| Framework | FastAPI |
| Validation | Pydantic v2 |
| ORM | SQLAlchemy 2.0 |
| Migrations | Alembic |
| LLM | anthropic (SDK officiel) |
| DOCX | python-docx + lxml |
| PDF | weasyprint (HTML→PDF) + LibreOffice (DOCX→PDF) |
| Async | Celery + Redis |
| Tests | pytest + pytest-asyncio |
| HTTP | httpx |

---

## 13. Roadmap technique

### V1 (Mois 1-12) — couvert par ce document

- Setup complet
- 14 documents-types ARMP
- 31 agents IA
- Mono-user PRMP
- Pas d'intégrations externes
- ~60 écrans

### V1.5 (Mois 13-15)

- Multi-AC pour cabinets externalisés
- Notifications WhatsApp
- App mobile native (Expo)
- Intégration BCEAO API (taux change auto)

### V2 (Year 2)

- Intégration SIGMaP
- API publique
- Multi-langue (anglais)
- White-labeling
- Tests pénétration + ISO 27001

### V3 (Year 3+)

- Marketplace soumissionnaires
- Indices anonymisés
- Expansion UEMOA
- Blockchain pour signatures

---

## 14. Avertissements et risques techniques

### 14.1 Complexité du module DOCX

**Le module DOCX (section 4) est le plus risqué.** Les documents-types ARMP sont complexes : 27 tables dans certains, polymorphisme à 7 valeurs (Doc 12), interdépendances de formulaires (Doc 6).

**Mitigation** :
- Tests E2E avec **golden files** (DOCX de référence à comparer)
- Génération **incrémentale** : commencer par les plus simples (DC Travaux)
- **Validation visuelle** : ouvrir chaque DOCX généré dans LibreOffice et vérifier
- **Délai R&D** prévu dans le planning (Sprint 4-6)

### 14.2 Coûts LLM

Avec ~10 AC actives × 30 marchés/an × ~10 appels LLM/marché × ~5 k tokens/appel :
- 15 millions de tokens/an
- À 15 USD / 1M tokens (Claude Sonnet) = 225 USD/an
- + Embeddings + assistant + extraction : x3 = **~675 USD/an** en Year 1

Année 5 (220 AC × 50 marchés/an) : **~50 000 USD/an** en coûts LLM, soit ~10 % du CA.

**Mitigation** : prompt caching, modèle adapté (Haiku quand suffisant), optimisations.

### 14.3 Dette technique solo

Risque élevé en solo dev. **Mitigation** :
- Tests dès le début (pas après)
- Refacto continu (15 % du temps de chaque sprint)
- Documentation à jour à chaque sprint
- Pair programming avec Claude Code (qui détecte les anti-patterns)

---

*Fin du document Architecture Technique. Suite : `05-modele-donnees.md` pour les schémas PostgreSQL.*
