# 07 — Planning Détaillé

> **Le QUAND** : 12 mois de développement solo Claude Code, découpés en 24 sprints de 2 semaines.
> 
> Avec gain de **~2 mois** lié aux décisions D-001 (mono-user) et D-002 (pas d'intégrations) → **2 mois de buffer** intégrés.

---

## 1. Vue d'ensemble — 12 mois en 3 paliers

### 1.1 Les 3 paliers de livraison

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│  PALIER 1 — MVP DÉMONTRABLE                       Mois 1-4      │
│  ▸ Setup + 1 procédure pilote (DAO Travaux)                    │
│  ▸ Démonstration AC pilotes possible                           │
│  ▸ Décision : continuer ou pivoter                             │
│                                                                 │
│  PALIER 2 — V1 BÊTA                               Mois 5-8      │
│  ▸ Pack T/F/S complet (DAO + DRP + DC)                         │
│  ▸ Rapports d'évaluation T/F/S                                 │
│  ▸ 2-3 AC pilotes en production                                │
│  ▸ Décision : Pack PI en V1 ou V1.5 ?                          │
│                                                                 │
│  PALIER 3 — V1 FINALE                             Mois 9-12     │
│  ▸ Pack PI complet (DP + DRP-PI + DC-PI + Présélection)        │
│  ▸ Rapport éval PI                                             │
│  ▸ Polish UX, tests E2E, sécurité                              │
│  ▸ Lancement commercial 10 AC payantes                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Pourquoi cette séquence ?

| Justification | Conséquence |
|---|---|
| **Pack T/F/S avant PI** | T/F/S représente 70-80 % des marchés en volume → product-market fit prouvé plus tôt |
| **Outputs T/F/S avant PI** | Rapports T/F/S réutilisent leurs modules dans Doc 13 → 80 % mutualisation avec Doc 12 |
| **MVP à M4** | Permet démo AC pilotes en milieu Year 1 (génère feedback) |
| **PI en fin** | C'est la partie la plus complexe (DP PI = 10 jours sprint, polymorphisme à 7 valeurs) |
| **2 mois buffer** | Aléas inévitables en solo : maladie, blocage technique, refonte |

### 1.3 Calendrier global

| Période | Sprints | Palier | Livrable principal |
|---|---|---|---|
| Avril-Mai 2026 | 1-2 | Setup | Squelette repo + auth + premier écran |
| Juin-Juillet 2026 | 3-7 | MVP | DAO Travaux end-to-end |
| Août 2026 | 8 | **PALIER 1 ✓** | **MVP démontrable** |
| Sept-Oct 2026 | 9-12 | T/F/S inputs | DAO S/F + DRP T + DRP F-S + DC T + DC F-S |
| Nov-Déc 2026 | 13-16 | T/F/S outputs | Rapport éval T/F/S + workflows + dashboard |
| Déc 2026 | 16 | **PALIER 2 ✓** | **V1 béta T/F/S** |
| Janv-Fév 2027 | 17-20 | PI inputs | Présélection + DP PI + DRP-PI + DC-PI |
| Mars 2027 | 21-22 | PI outputs | Rapport éval PI + assistant IA finalisé |
| Avril 2027 | 23-24 | Polish | Tests E2E, sécurité, perf, support docs |
| **Mai 2027** | **24** | **PALIER 3 ✓** | **V1 FINALE LIVRÉE** |

---

## 2. PALIER 1 — Setup + MVP (Mois 1-4)

### Sprint 1 (S1) — Avril 2026 - Semaines 1-2

**Objectif** : socle technique opérationnel.

#### Tâches

| Tâche | Estimé |
|---|---|
| Setup repo monorepo (frontend + backend) avec Claude Code | 0.5j |
| Setup Supabase (project + auth + storage + RLS) | 0.5j |
| Setup Vercel (frontend) + Render (backend) | 0.5j |
| Setup CI/CD GitHub Actions (lint + tests + deploy) | 1j |
| Setup observabilité (Sentry + logs) | 0.5j |
| **Frontend** : layout de base Next.js 14 + shadcn/ui + Tailwind | 2j |
| **Frontend** : pages auth (login, signup) | 1j |
| **Backend** : FastAPI hello world + Pydantic settings | 1j |
| **Backend** : configuration SQLAlchemy + Alembic | 1j |
| **Backend** : test endpoint protégé par JWT Supabase | 0.5j |
| **Domain** : entités de base (User, AC) en code | 1j |
| Documentation `CLAUDE.md` du projet | 0.5j |

**Livrable S1** :
- ✅ Repo opérationnel avec CI/CD
- ✅ Authentification fonctionnelle (signup, login, logout)
- ✅ Premier écran (dashboard vide, "Hello PRMP")
- ✅ Déploiement staging continu

**Risques S1** : configuration initiale toujours plus longue qu'estimée (+1-2 jours possibles).

---

### Sprint 2 (S2) — Avril 2026 - Semaines 3-4

**Objectif** : modèle de données complet + onboarding AC.

#### Tâches

| Tâche | Estimé |
|---|---|
| Migrations Alembic : 22 tables principales (cf `05-modele-donnees.md`) | 2j |
| Seed des tables référence (seuils, règles transversales) | 1j |
| RLS policies sur toutes les tables sensibles | 1j |
| **Backend** : router AC (CRUD profil) | 1j |
| **Frontend** : flow onboarding (3 étapes inscription + 4 sections profil AC) | 3j |
| **Frontend** : page paramètres profil PRMP | 1j |
| Tests unitaires + E2E onboarding | 1j |

**Livrable S2** :
- ✅ Une PRMP peut s'inscrire et configurer son AC complète
- ✅ Données persistées correctement avec RLS

---

### Sprint 3 (S3) — Mai 2026 - Semaines 1-2

**Objectif** : ingestion et vectorisation du corpus métier (RAG fondations).

#### Tâches

| Tâche | Estimé |
|---|---|
| Activer pgvector + créer table `corpus_documents` | 0.5j |
| Script d'ingestion : `~/prmp-corpus/procedures/*.md` (20 fiches) | 1j |
| Script d'ingestion : `~/prmp-corpus/specifications/*.md` (13 spécifications) | 1j |
| Stratégie de chunking par section H2 | 1j |
| Génération embeddings (Voyage AI ou Anthropic) — script batch | 1j |
| Index HNSW pgvector + index FTS Postgres | 0.5j |
| **Domain** : `AgentRecherche_Corpus` (RAG hybride) | 2j |
| **Backend** : router `/assistant/search` (test) | 1j |
| **Tests** : 20 questions de référence avec réponses attendues | 1j |
| **Frontend** : page test "Search Corpus" | 1j |

**Livrable S3** :
- ✅ Corpus de ~5 000 chunks indexés (vectoriel + full-text)
- ✅ Recherche hybride opérationnelle
- ✅ 20 questions test passent avec recall > 80 %

**Note** : c'est le **prérequis** de tous les agents IA. Ne pas le bâcler.

---

### Sprint 4 (S4) — Mai 2026 - Semaines 3-4

**Objectif** : import PTAB + génération PPM provisoire (M01).

#### Tâches

| Tâche | Estimé |
|---|---|
| **Domain** : `AgentExtracteurPTAB` (Claude Sonnet 4) | 3j |
| **Domain** : `CalculateurSeuils` (mode passation auto) | 1j |
| **Backend** : routers `/ptab/upload`, `/ppm/generate-from-ptab` | 1.5j |
| **Backend** : tâche Celery extraction PTAB asynchrone | 1j |
| **Frontend** : upload PTAB + barre progression | 1j |
| **Frontend** : écran vérification extraction (lignes ambiguës) | 1.5j |
| **Frontend** : vue PPM Mini-Excel (Handsontable) — premier jet | 2j |
| Tests E2E : import PTAB → PPM affiché | 0.5j |

**Livrable S4** :
- ✅ Une PRMP peut uploader un PTAB Excel
- ✅ L'IA extrait les lignes marchés
- ✅ Le PPM provisoire s'affiche dans le mini-Excel
- ✅ Calcul automatique du mode de passation

---

### Sprint 5 (S5) — Juin 2026 - Semaines 1-2

**Objectif** : édition PPM + analyse conformité (M01 + M02).

#### Tâches

| Tâche | Estimé |
|---|---|
| **Frontend** : édition Mini-Excel avancée (validation, recalcul auto, copier-coller) | 2j |
| **Frontend** : auto-save toutes les 30s | 0.5j |
| **Backend** : endpoints CRUD `ppm_lignes` | 1j |
| **Domain** : `AgentValidateur_PPM` (analyses conformité) | 2j |
| **Domain** : `AgentJuriste_Conformite` (validations 27 règles) | 2j |
| **Frontend** : panneau latéral conformité avec alertes | 1.5j |
| **Frontend** : workflow "Valider PPM" + signature électronique | 1j |

**Livrable S5** :
- ✅ Édition fluide du PPM (sauvegarde auto, validation cellules)
- ✅ Détection des non-conformités (bloquantes/warning/conseils)
- ✅ Validation finale PPM avec verrouillage

---

### Sprint 6 (S6) — Juin 2026 - Semaines 3-4

**Objectif** : skeleton du module DOCX + premier DAO Travaux simple.

#### Tâches

| Tâche | Estimé |
|---|---|
| **Infrastructure DOCX** : `docx_unpacker.py` + `docx_packer.py` | 1j |
| **Infrastructure DOCX** : `placeholder_engine.py` | 1.5j |
| **Infrastructure DOCX** : `conditional_blocks_engine.py` | 1j |
| **Infrastructure DOCX** : `document_polymorphic_engine.py` | 1.5j |
| **Infrastructure DOCX** : `pdf_converter.py` (LibreOffice headless) | 1j |
| Conversion des spécifications Doc 1 → 3 fichiers YAML | 1j |
| **Domain** : `AgentExtracteurTDR_Travaux` | 2j |
| Tests : génération DOCX simple à partir d'un cas pilote | 1j |

**Livrable S6** :
- ✅ Module DOCX core fonctionne (unpack/edit/pack)
- ✅ YAML configs Doc 1 prêts
- ✅ Premier DOCX généré avec succès (basique)

**⚠ Risque élevé** : le module DOCX est techniquement délicat. Ce sprint peut déborder sur S7.

---

### Sprint 7 (S7) — Juillet 2026 - Semaines 1-2

**Objectif** : génération DAO Travaux end-to-end (cœur MVP).

#### Tâches

| Tâche | Estimé |
|---|---|
| **Domain** : `AgentRedacteur_DAO_Travaux` complet | 3j |
| **Domain** : 4 wizards (allotissement, qualification, préférences, calendrier) | 2j |
| **Domain** : 3 calculateurs (garantie, délais, OAB préliminaire) | 1j |
| **Backend** : router `/marches/{id}/generer-dao` (Celery async) | 1j |
| **Frontend** : wizard 5 étapes génération DAO | 3j |
| **Frontend** : Mini-Word (TipTap) avec navigation par section | 2j |

**Livrable S7** :
- ✅ Wizard 5 étapes fonctionne
- ✅ DAO Travaux complet généré (~263 pages)
- ✅ Mini-Word permet révision et export

---

### Sprint 8 (S8) — Juillet 2026 - Semaines 3-4 — **PALIER 1 ✓**

**Objectif** : finitions MVP + démonstration possible.

#### Tâches

| Tâche | Estimé |
|---|---|
| Validation visuelle du DAO Travaux généré (LibreOffice) | 1j |
| Corrections layout, footnotes, numérotation TOC | 2j |
| Golden files DAO Travaux (3 cas pilotes) | 1j |
| Tests E2E complets : signup → PPM → DAO → export | 1j |
| **Frontend** : module M04 Avis Général (génération + export) | 1j |
| **Frontend** : dashboard basique (KPIs simples) | 1.5j |
| **Frontend** : page liste marchés | 1j |
| **Documentation utilisateur** : guide de démarrage rapide | 0.5j |
| **Démo** : préparer un slide deck + scénario de démo | 1j |

**🎯 PALIER 1 atteint** :
- ✅ MVP fonctionnel : DAO Travaux end-to-end
- ✅ Démontrable à AC pilotes
- ✅ Première itération de feedback possible

**Décision à prendre fin S8** :
- ✅ Continuer sur la roadmap V1 ?
- ⚠️ Pivoter sur certains aspects (UX, scope) ?
- ⚠️ Recruter un designer freelance ponctuel ?

---

## 3. PALIER 2 — V1 béta T/F/S (Mois 5-8)

### Sprint 9 (S9) — Août 2026 - Semaines 1-2

**Objectif** : DAO Services + DAO Fournitures (parallélisation des références T/F/S).

#### Tâches

| Tâche | Estimé |
|---|---|
| **Domain** : `AgentExtracteurTDR_Services` | 1.5j |
| Conversion spec Doc 2 → 3 YAML (placeholders, footnotes, conditional blocks) | 1.5j |
| **Domain** : `AgentRedacteur_DAO_Services` | 2j |
| Adaptation wizards Services (vs Travaux) | 1j |
| **Domain** : `AgentExtracteurTDR_Fournitures` | 1.5j |
| Conversion spec Doc 3 → 3 YAML | 1.5j |
| **Domain** : `AgentRedacteur_DAO_Fournitures` | 2j |
| Tests + golden files Services + Fournitures | 1j |

**Livrable S9** :
- ✅ Génération DAO Services + DAO Fournitures opérationnelle
- ✅ Pack T/F/S inputs principaux complets

---

### Sprint 10 (S10) — Août 2026 - Semaines 3-4

**Objectif** : DRP Travaux + DRP F/S + DC F/S + DC Travaux (variants rapides).

> 💡 **Tirer parti des héritages** identifiés dans les spécifications : ces 4 documents sont des variants de Doc 1, 2, 3 → ~3-4 jours chacun (au lieu de 15-20).

#### Tâches

| Tâche | Estimé |
|---|---|
| **Domain** : `AgentRedacteur_DRP_Travaux` (extends DAO_Travaux) | 2j |
| Conversion spec Doc 8 → 3 YAML | 0.5j |
| **Domain** : `AgentRedacteur_DRP_FS` (polymorphe F/S) | 3j |
| Conversion spec Doc 9 → 3 YAML + polymorphisme | 1j |
| **Domain** : `AgentRedacteur_DC_FS` (extends DRP_FS) | 1.5j |
| **Domain** : `AgentRedacteur_DC_Travaux` (extends DRP_Travaux) | 1j |
| **Domain** : `AgentRedacteur_Prequalification` (Doc 4) | 1.5j |
| Tests + golden files | 1j |

**Livrable S10** :
- ✅ 4 documents variants T/F/S générés
- ✅ Préqualification AOP générée
- ✅ Pack T/F/S inputs **COMPLET** (8 documents)

---

### Sprint 11 (S11) — Septembre 2026 - Semaines 1-2

**Objectif** : workflows procéduraux + suivi des marchés.

#### Tâches

| Tâche | Estimé |
|---|---|
| **Domain** : modélisation des 9 workflows T/F/S (états, transitions, délais) | 2j |
| **Domain** : `AgentSuivi_Procedure` | 2j |
| **Domain** : `AgentDelai_Vigilant` (Celery beat horaire) | 2j |
| **Backend** : routers workflow (avancer étape, etc.) | 1j |
| **Frontend** : page fiche marché avec timeline workflow | 2j |
| **Frontend** : système d'alertes in-app | 1j |

**Livrable S11** :
- ✅ Marchés progressent dans leur workflow
- ✅ Alertes proactives (J-7, J-3, J-1)
- ✅ Timeline visuelle dans l'UI

---

### Sprint 12 (S12) — Septembre 2026 - Semaines 3-4

**Objectif** : module évaluation T/F/S (cœur Doc 13).

#### Tâches

| Tâche | Estimé |
|---|---|
| **Domain** : `AgentExtracteurPropositionPDF` (extraction sections T/F/S) | 2j |
| **Domain** : `MoteurEvaluationTFS` | 2j |
| **Domain** : `AgentAnalyste_OAB` (formule M) | 1j |
| **Domain** : `CalculateurPreferencesUEMOA` (avec préférence par composante fn 15) | 1j |
| **Domain** : `ValidateurCoherenceClassement` | 1j |
| Conversion spec Doc 13 → 3 YAML + polymorphisme T/F/S | 1.5j |
| Tests intégration : marché T/F/S → évaluation → classement | 1.5j |

**Livrable S12** :
- ✅ Moteur d'évaluation T/F/S opérationnel
- ✅ Formule OAB calculée
- ✅ Préférences UEMOA par composante

---

### Sprint 13 (S13) — Octobre 2026 - Semaines 1-2

**Objectif** : génération rapport éval T/F/S + UI évaluation.

#### Tâches

| Tâche | Estimé |
|---|---|
| **Domain** : `AgentEvaluateur_TFS` (Doc 13 complet) | 2j |
| **Domain** : `AgentRedacteur_PV_Ouverture` | 1j |
| **Domain** : `GenerateurJustificationLLM` | 1j |
| **Frontend** : wizard évaluation T/F/S (8 étapes) | 4j |
| **Frontend** : tableaux notation et OAB | 2j |
| Tests E2E rapport éval T/F/S | 1j |
| Golden file Doc 13 | 1j |

**Livrable S13** :
- ✅ Rapport d'évaluation T/F/S complet (27 tables)
- ✅ PV d'ouverture + PV d'attribution
- ✅ Workflow évaluation fluide

---

### Sprint 14 (S14) — Octobre 2026 - Semaines 3-4

**Objectif** : module archivage + workflow post-attribution.

#### Tâches

| Tâche | Estimé |
|---|---|
| **Domain** : `WorkflowPostAttribution` (J+3 pièces, J+5 recours) | 2j |
| **Domain** : `AgentArchiviste` (PDF/A, hash, signature) | 2j |
| **Backend** : recherche full-text + filtres archives | 1j |
| **Frontend** : module M08 Archivage (recherche + consultation) | 2j |
| **Frontend** : gestion recours (avec suspension procédure) | 2j |

**Livrable S14** :
- ✅ Tous les documents validés sont archivés en PDF/A
- ✅ Recherche puissante dans les archives
- ✅ Workflow recours opérationnel

---

### Sprint 15 (S15) — Novembre 2026 - Semaines 1-2

**Objectif** : suivi exécution + dashboard avancé.

#### Tâches

| Tâche | Estimé |
|---|---|
| **Domain** : `AgentSuivi_Execution` (contrats, avenants, réceptions) | 2j |
| **Backend** : routers contrats + avenants + receptions | 1.5j |
| **Frontend** : module M09 Dashboard (KPIs, alertes, calendrier, Gantt) | 3j |
| **Frontend** : module suivi contrats + jalons paiement | 2j |
| **Frontend** : génération PV de réception | 1j |

**Livrable S15** :
- ✅ Cycle complet : DAO → évaluation → contrat → exécution → réception
- ✅ Dashboard riche et informatif

---

### Sprint 16 (S16) — Novembre 2026 - Semaines 3-4 — **PALIER 2 ✓**

**Objectif** : finitions Pack T/F/S + AC pilotes en production.

#### Tâches

| Tâche | Estimé |
|---|---|
| Tests E2E complets sur les 9 procédures T/F/S | 2j |
| Corrections bugs remontés par tests | 2j |
| **Frontend** : module M10 Assistant IA (V1 basique) | 3j |
| **Backend** : streaming SSE pour chat | 1j |
| Migration des AC pilotes en production | 1j |
| Documentation utilisateur (V1 béta) | 1j |

**🎯 PALIER 2 atteint (fin novembre 2026)** :
- ✅ V1 béta T/F/S complète
- ✅ 9 procédures couvertes (AOO T/F/S + AOP + DRP T + DRP F-S + DC T + DC F-S)
- ✅ Cycle complet du marché
- ✅ Assistant IA basique
- ✅ 2-3 AC pilotes en production

**Décision à prendre fin S16** :
- ✅ Continuer sur le Pack PI ?
- ⚠️ Si retard cumulé > 3 semaines : reporter Pack PI en V1.5 et passer directement au polish + commercialisation

---

## 4. PALIER 3 — V1 finale Pack PI + polish (Mois 9-12)

### Sprint 17 (S17) — Décembre 2026 - Semaines 1-2

**Objectif** : Présélection PI + DP PI (les références).

> 💡 Le DP PI est le plus complexe : 952 lignes de spec, 60 footnotes, polymorphisme à 7 méthodes × 2 modes rémunération.

#### Tâches

| Tâche | Estimé |
|---|---|
| **Domain** : `AgentExtracteurTDR_PI` | 2j |
| **Domain** : `AgentRedacteur_PreselectionPI` (Doc 5) | 2j |
| Conversion spec Doc 5 → 3 YAML | 1j |
| **Domain** : `AgentRedacteur_DP_PI` (Doc 6) — sprint clé | 4j |
| Conversion spec Doc 6 → 3 YAML + polymorphisme méthode × rémunération | 1j |

**Livrable S17** :
- ✅ Présélection PI fonctionnelle
- ✅ DP PI partiellement (à finaliser S18)

**Risque élevé** : DP PI peut déborder. Buffer prévu en S18.

---

### Sprint 18 (S18) — Décembre 2026 - Semaines 3-4

**Objectif** : finalisation DP PI + DRP-PI + DC-PI.

#### Tâches

| Tâche | Estimé |
|---|---|
| Finalisation `AgentRedacteur_DP_PI` (corrections + tests) | 2j |
| Golden files DP PI (5 cas couvrant les méthodes principales) | 1.5j |
| **Domain** : `AgentRedacteur_DRP_PI` (extends DP_PI) | 2j |
| Conversion spec Doc 7 → 3 YAML | 0.5j |
| **Domain** : `AgentRedacteur_DC_PI` (extends DRP_PI) | 1j |
| **Domain** : `CalculateurTauxJournalierPI` (formule Doc 6) | 1j |
| Tests intégration PI | 1j |

**Livrable S18** :
- ✅ Pack PI inputs **COMPLET** (Présélection + DP + DRP-PI + DC-PI)
- ✅ Golden files

---

### Sprint 19 (S19) — Janvier 2027 - Semaines 1-2

**Objectif** : moteur évaluation PI (Doc 12).

> Le sprint le plus long : 8 jours estimés en spécification.

#### Tâches

| Tâche | Estimé |
|---|---|
| **Domain** : `MoteurEvaluationPI` complet (SFQC, SFQ, SMC, SCBD, SQC) | 3j |
| **Domain** : `CalculateurNoteCombineeSFQC` | 1j |
| **Domain** : `CalculateurNoteMoyenne4Eval` (notation collégiale) | 1j |
| **Domain** : `ConvertisseurMonetaireBCEAO` (saisie manuelle V1) | 0.5j |
| Adaptation `AgentExtracteurPropositionPDF` pour PI (TECH-1..10 + FIN-1..5) | 2j |
| Conversion spec Doc 12 → 3 YAML + polymorphisme méthode (7 valeurs) | 1.5j |
| Tests intégration PI évaluation | 1j |

**Livrable S19** :
- ✅ Moteur d'évaluation PI complet
- ✅ Calculs SFQC/SFQ/SMC/SCBD opérationnels

---

### Sprint 20 (S20) — Janvier 2027 - Semaines 3-4

**Objectif** : génération rapport éval PI + UI évaluation PI.

#### Tâches

| Tâche | Estimé |
|---|---|
| **Domain** : `AgentEvaluateur_PI` (Doc 12 complet) | 2j |
| Génération des 5 sous-documents (PV ouverture × 2 + rapports × 2 + PV attribution) | 2j |
| **Frontend** : wizard évaluation PI (saisie notes 4 évaluateurs) | 3j |
| **Frontend** : tableaux notation collégiale + OAB + classement | 2j |
| Tests E2E + Golden file Doc 12 | 1j |

**Livrable S20** :
- ✅ Rapport d'évaluation PI complet
- ✅ UI saisie notes collégiales fluide

---

### Sprint 21 (S21) — Février 2027 - Semaines 1-2

**Objectif** : finalisation Assistant IA + polish UX.

#### Tâches

| Tâche | Estimé |
|---|---|
| **Domain** : `AgentAssistant_Conversationnel` complet (avec mémoire) | 2j |
| **Domain** : `AgentPreNotation_Evaluation` (suggestions IA) | 2j |
| **Frontend** : améliorations Assistant (citations sources, suggestions contextuelles) | 2j |
| **Frontend** : améliorations UX globales (animations, états loading) | 2j |
| **Frontend** : raccourcis clavier (Ctrl+K palette) | 1j |
| Documentation utilisateur complète | 1j |

**Livrable S21** :
- ✅ Assistant IA pleinement fonctionnel
- ✅ UX peaufinée

---

### Sprint 22 (S22) — Février 2027 - Semaines 3-4

**Objectif** : sécurité + observabilité + tests E2E exhaustifs.

#### Tâches

| Tâche | Estimé |
|---|---|
| Audit sécurité : validation OWASP Top 10 | 2j |
| Pen-test léger interne (ou via service externe) | 2j |
| Mise en place 2FA TOTP obligatoire | 0.5j |
| Tests E2E Playwright sur les 13 documents-types | 3j |
| Tests de charge : 100 users simultanés | 1j |
| Optimisation perf (queries lentes, N+1, cache) | 1.5j |

**Livrable S22** :
- ✅ Sécurité validée
- ✅ Tests E2E couvrent les 13 documents
- ✅ Performance stable

---

### Sprint 23 (S23) — Mars 2027 - Semaines 1-2

**Objectif** : module fiche retrait + finalisations diverses.

#### Tâches

| Tâche | Estimé |
|---|---|
| **Domain** : `AgentRedacteur_FicheRetrait` (Doc 14 — trivial) | 0.5j |
| **Frontend** : améliorations dashboard (export rapports, filtres avancés) | 1.5j |
| **Frontend** : module facturation + abonnement (Stripe) | 2j |
| **Frontend** : page d'aide / FAQ / tutoriels vidéo embedded | 1.5j |
| **Backend** : webhooks Stripe (paiements) | 1j |
| Tests + corrections bugs remontés des AC pilotes | 2.5j |

**Livrable S23** :
- ✅ Couverture 14/14 documents-types ARMP
- ✅ Module abonnement opérationnel
- ✅ FAQ disponible

---

### Sprint 24 (S24) — Mars 2027 - Semaines 3-4 — **PALIER 3 ✓ — V1 FINALE**

**Objectif** : lancement commercial V1.

#### Tâches

| Tâche | Estimé |
|---|---|
| Migration finale AC pilotes vers V1 finale | 1j |
| Communications marketing (blog post, démo vidéo, LinkedIn) | 2j |
| Outreach commercial : 30 AC ciblées (mailing + démos) | 3j |
| Préparation événement de lancement (webinaire, présentation) | 1j |
| Support hotline pendant les 2 premières semaines | 2j |
| Documentation finale + handoff CLAUDE.md à jour | 1j |

**🎯 PALIER 3 atteint (fin mars 2027) — V1 LIVRÉE** :
- ✅ Couverture complète 14 documents-types
- ✅ 31 agents IA opérationnels
- ✅ Cycle complet : PPM → Avis Général → DAO → Évaluation → Contrat → Exécution → Réception → Archivage
- ✅ 10 AC payantes ciblées
- ✅ Premier MRR : 950 k FCFA/mois

**Buffer restant** : avril-mai 2027 pour absorber retards éventuels et préparer la V1.5.

---

## 5. Vue tabulaire condensée

### 5.1 Table de planning

| Sprint | Mois | Focus | Livrable | Risque |
|---|---|---|---|---|
| S1 | Avril 26 | Setup | Repo + auth | 🟢 Faible |
| S2 | Avril 26 | DB + onboarding | Profil AC | 🟢 |
| S3 | Mai 26 | RAG fondation | Corpus indexé | 🟠 Moyen |
| S4 | Mai 26 | M01 PPM (1) | Import PTAB | 🟠 |
| S5 | Juin 26 | M01 + M02 | Édition + conformité | 🟢 |
| S6 | Juin 26 | DOCX engine | Module DOCX core | 🔴 Élevé |
| S7 | Juillet 26 | DAO Travaux (1) | Wizard 5 étapes | 🟠 |
| **S8** | **Juillet 26** | **PALIER 1** | **MVP DÉMO** | 🟢 |
| S9 | Août 26 | DAO S + F | DAO S, DAO F | 🟢 |
| S10 | Août 26 | DRP + DC + Préqualif | 5 docs T/F/S | 🟢 |
| S11 | Sept 26 | Workflows | Suivi marchés | 🟢 |
| S12 | Sept 26 | Eval T/F/S engine | OAB + classement | 🟠 |
| S13 | Oct 26 | Eval T/F/S UI | Doc 13 généré | 🟠 |
| S14 | Oct 26 | Archivage + recours | M08 + recours | 🟢 |
| S15 | Nov 26 | Suivi + Dashboard | M09 complet | 🟢 |
| **S16** | **Nov 26** | **PALIER 2** | **V1 BÉTA T/F/S** | 🟢 |
| S17 | Déc 26 | Présélection + DP PI (1) | DP PI partiel | 🔴 |
| S18 | Déc 26 | DP PI fin + DRP-PI + DC-PI | Pack PI inputs | 🔴 |
| S19 | Janv 27 | Eval PI engine | MoteurEvaluationPI | 🔴 |
| S20 | Janv 27 | Eval PI UI | Doc 12 généré | 🟠 |
| S21 | Fév 27 | Assistant IA | M10 finalisé | 🟢 |
| S22 | Fév 27 | Sécurité + tests | Audit OK | 🟢 |
| S23 | Mars 27 | Polish | Stripe + FAQ | 🟢 |
| **S24** | **Mars 27** | **PALIER 3** | **V1 FINALE** | 🟢 |

---

## 6. Gestion des risques

### 6.1 Risques majeurs identifiés

| Risque | Sprint | Probabilité | Impact | Mitigation |
|---|---|---|---|---|
| **Module DOCX déborde** | S6 | Élevée | Critique | Buffer S7 + simplifier features non critiques |
| **DP PI plus complexe que prévu** | S17-18 | Élevée | Critique | Si retard >5j, basculer en V1.5 et finaliser à 13/14 docs |
| **Burnout solo dev** | Continu | Élevée | Critique | Sprints courts + rituels week-end + paliers démontrables |
| **Bugs DOCX qualité visuelle** | S8, S13, S20 | Élevée | Élevé | Validation LibreOffice systématique + golden files |
| **AC pilotes peu réactives** | S8+ | Moyenne | Élevé | Pilotes "amis" identifiés dès S1 + gratuité 6 mois |
| **Coûts LLM dérapent** | Continu | Moyenne | Moyen | Prompt caching + Haiku quand possible + monitoring coûts |
| **Maladie / event personnel** | Aléatoire | Moyenne | Élevé | Buffer 2 mois + paliers indépendants + documentation à jour |

### 6.2 Plans de décrochage

#### Si retard > 3 semaines à S16

**Plan A** : reporter Pack PI en V1.5 (mai-juillet 2027), commercialiser V1 béta T/F/S immédiatement.
- ✅ T/F/S = 70-80 % du marché → suffisant pour démarrer
- ✅ Avantage : product-market fit T/F/S validé avant complexité PI
- ❌ Inconvénient : périmètre marketing réduit en V1

#### Si retard > 6 semaines à S20

**Plan B** : V1 = Pack T/F/S + Présélection PI + DP PI (sans rapport éval PI).
- ⚠️ Compromis : rapport éval PI = la moitié de la valeur PI
- Acceptable si AC pilotes sont d'abord T/F/S

#### Si retard > 10 semaines

**Plan C** : reconsidérer le projet, recruter un dev senior.

### 6.3 Indicateurs de santé du planning

À mesurer chaque vendredi soir :

| KPI | Objectif | Seuil alerte |
|---|---|---|
| Sprints terminés à temps | 100 % | < 80 % sur 4 sprints consécutifs |
| Vélocité (% tâches estimées vs réalisées) | 100 % | < 75 % |
| Bugs critiques en backlog | < 5 | > 10 |
| Test coverage (code métier) | > 70 % | < 50 % |
| Temps moyen entre commits | < 2j | > 5j |

---

## 7. Recommandations méthodologiques solo + Claude Code

### 7.1 Routine hebdomadaire idéale

| Jour | Activité |
|---|---|
| **Lundi matin** | Planning sprint + objectifs semaine (1h) |
| **Lundi-Jeudi** | Codage actif avec Claude Code (6-7h/jour) |
| **Vendredi matin** | Tests E2E + vérification visuelle DOCX (3-4h) |
| **Vendredi après-midi** | Revue + refacto + mise à jour docs (2-3h) |
| **Samedi matin** | Veille techno + lecture (1-2h, optionnel) |
| **Samedi après-midi + dimanche** | **OFF** — santé mentale = projet pérenne |

### 7.2 Tâches scopées avec Claude Code

**❌ Mauvais** : "Code le module PPM"  
**✅ Bon** : "Implémente l'agent ExtracteurPTAB selon `06-architecture-agents-IA.md` §2.1, en respectant le format Pydantic défini, avec tests unitaires sur 3 cas (PTAB simple, PTAB ambigu, PTAB malformé)"

**Règle d'or** : une tâche Claude Code = 30 à 90 min de travail (même si Claude met 5 minutes à coder, le review prend du temps).

### 7.3 Documentation continue

À chaque fin de sprint, mettre à jour :
- `CHANGELOG.md` (haut niveau)
- Spécifications techniques détaillées
- Tests + golden files
- `CLAUDE.md` racine du projet

**Documentation ≠ corvée** : c'est le **multiplicateur** quand on travaille avec Claude Code.

### 7.4 Rituels santé mentale

- **Pas de code après 19h** (sauf urgence absolue)
- **1 vraie pause déjeuner** (loin de l'écran)
- **Mensuel** : check-in avec un mentor / pair externe
- **Trimestriel** : 1 semaine off complète

---

## 8. Synthèse : 24 sprints, 12 mois, 3 paliers, V1 livrée

### 8.1 Récapitulatif

- **24 sprints de 2 semaines**
- **3 paliers démontrables** (M4, M8, M12)
- **2 mois de buffer** intégrés grâce aux décisions D-001 + D-002
- **Plans de décrochage** documentés
- **Solo + Claude Code** = méthode disciplinée

### 8.2 La règle d'or

> *Mieux vaut livrer un produit excellent à 80 % du périmètre prévu, que livrer un produit médiocre à 100 %.*
> 
> Si le buffer s'épuise → activer Plan A (reporter PI en V1.5) sans hésitation.

---

*Fin du Planning Détaillé. Suite : `08-organisation-projet.md` pour la méthode + KPIs + outils.*
