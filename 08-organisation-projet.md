# 08 — Organisation Projet

> **Méthode + outils + KPIs + gestion risques** pour mener PRMPpro V1 à terme en solo + Claude Code.

---

## 1. Méthodologie

### 1.1 Principes directeurs

PRMPpro est développé en **solo augmenté** (1 humain + Claude Code) sur 12 mois. Cela impose des principes spécifiques :

| Principe | Application concrète |
|---|---|
| **Documentation comme infrastructure** | Tout est documenté en `.md` consultable par Claude Code |
| **Petites itérations** | Sprints de 2 semaines max, pas de "big bang" |
| **Démontrable en continu** | Chaque sprint doit produire quelque chose de visible |
| **Tests automatisés tôt** | Pas de tests = dette mortelle en solo |
| **Refacto en continu** | 15 % du temps de chaque sprint (jamais de "refacto plus tard") |
| **Santé mentale > vélocité** | Pas de week-end de code, pas de soirées tardives |
| **Discipline financière** | Pas de levée prématurée, pré-ventes d'abord |

### 1.2 Méthode : Kanban Solo

Pas de Scrum classique (pas d'équipe). Un **Kanban Solo** allégé avec rythme bi-hebdomadaire :

```
┌───────────────────────────────────────────────────────────────────┐
│  KANBAN BOARD — sprint S{N}                                       │
├───────────────────────────────────────────────────────────────────┤
│                                                                   │
│  📥 BACKLOG       🎯 TO DO       ⚙️ IN PROGRESS    ✅ DONE       │
│                  (max 8)         (max 2)                          │
│                                                                   │
│  Tâche prio 3                    Tâche A                          │
│  Tâche prio 4    Tâche prio 1                       Tâche B       │
│  Tâche prio 5    Tâche prio 2                       Tâche C       │
│  ...                                                              │
│                                                                   │
└───────────────────────────────────────────────────────────────────┘
```

**Règles** :
- **WIP limit** : max 2 tâches "In Progress" en même temps
- **DoD (Definition of Done)** stricte : code + tests + docs + déploiement staging
- **Rituel** : revue + replanification chaque vendredi soir (1h)

### 1.3 Lifecycle d'une tâche

```
Idée
  │
  ▼
Backlog (description + estimation)
  │
  ▼
Selection sprint (planning lundi)
  │
  ▼
TO DO
  │
  ▼ (Claude Code commence)
IN PROGRESS
  │
  ▼ (code commit + tests + revue)
REVIEW (auto-revue + Claude Code review)
  │
  ▼ (déploiement staging)
TESTING
  │
  ▼ (tests E2E + validation visuelle)
DONE (déployé prod ou staging-mergé)
```

---

## 2. Outils du quotidien

### 2.1 Stack outils

| Catégorie | Outil | Usage | Coût/mois |
|---|---|---|---|
| **Code** | VS Code + Claude Code | Éditeur principal | 0 |
| **Version Control** | GitHub | Repo + Actions CI | 0 (gratuit perso) |
| **PM** | Linear (gratuit jusqu'à 2 users) | Kanban + bugs | 0 |
| **Docs** | Notion (Free) | Documentation interne | 0 |
| **Communication** | WhatsApp Business + Email | Communication AC pilotes | 0 |
| **Design** | Figma Free | Maquettes UI | 0 |
| **Testing** | Playwright + pytest | Tests E2E + unit | 0 |
| **Monitoring** | Sentry (Free tier) + Vercel Analytics | Erreurs + perf | 0 |
| **Déploiement** | Vercel + Render | Hosting | ~30-50 USD |
| **DB** | Supabase Pro (Year 1) | DB + Auth + Storage | ~25 USD |
| **LLM** | Anthropic API | Claude Sonnet 4 + Haiku | ~50-80 USD |
| **Email** | Resend (Free) | Transactionnel | 0 |
| **Domaine + DNS** | Cloudflare | Domaine + CDN | ~10 USD/an |
| **TOTAL Year 1** | | | **~110 USD/mois** |

### 2.2 Choix Linear vs alternative

**Linear (recommandé)** :
- ✅ Interface moderne, raccourcis clavier
- ✅ Excellent pour solo
- ✅ Free tier généreux

**Alternatives** : Trello (basique mais OK), GitHub Projects (intégré au repo, gratuit et suffisant pour solo).

> 💡 **Recommandation** : commencer avec **GitHub Projects** (gratuit, intégré, simple). Migrer vers Linear si besoin réel apparaît.

### 2.3 Configuration de l'environnement de développement

#### `~/.zshrc` (ou equivalent)

```bash
# Aliases utiles pour PRMPpro
alias prmp-dev='cd ~/projects/prmppro && code . && claude'
alias prmp-front='cd ~/projects/prmppro/frontend && pnpm dev'
alias prmp-back='cd ~/projects/prmppro/backend && uvicorn app.main:app --reload'
alias prmp-tests='cd ~/projects/prmppro && pytest && cd frontend && pnpm test'
alias prmp-deploy='cd ~/projects/prmppro && git push origin staging'
```

#### Structure des terminaux (3 onglets ouverts en permanence)

```
Terminal 1 : claude (Claude Code session)
Terminal 2 : pnpm dev (frontend Next.js sur :3000)
Terminal 3 : uvicorn (backend FastAPI sur :8000)
```

---

## 3. Gestion du repo Git

### 3.1 Branches

```
main              ← Production (auto-deploy)
  ↑ (PR + tests OK)
staging           ← Pré-production (auto-deploy)
  ↑ (push direct)
feature/xxx       ← Branches features (courtes)
fix/yyy           ← Branches corrections
```

### 3.2 Convention de commit (Conventional Commits)

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**Types** :
- `feat` : nouvelle fonctionnalité
- `fix` : correction bug
- `docs` : documentation
- `refactor` : refactoring
- `test` : tests
- `chore` : tâches techniques (deps, config)
- `perf` : amélioration perf

**Exemples** :
```
feat(ppm): import PTAB Excel et extraction IA des lignes

fix(docx): corriger numérotation TOC après suppression sections polymorphes

docs(agents): documenter AgentEvaluateur_PI workflow complet

refactor(domain): extraire DocumentPolymorphicEngine en module séparé
```

### 3.3 Pull Requests (même en solo)

Même en solo, **toujours faire des PR** depuis feature → staging :

- ✅ CI s'exécute automatiquement
- ✅ Forced revue (relecture de soi-même)
- ✅ Historique propre
- ✅ Possibilité de ramener un collaborateur facilement plus tard

---

## 4. Tests et qualité du code

### 4.1 Stratégie de tests

| Type | Outil | Couverture cible | Sprint d'introduction |
|---|---|---|---|
| **Tests unitaires backend** | pytest | > 70 % code métier | Sprint 1 |
| **Tests unitaires frontend** | Vitest | > 50 % composants critiques | Sprint 5 |
| **Tests intégration agents IA** | pytest + LLM réel | Tous les 31 agents | À chaque sprint d'agent |
| **Golden files DOCX** | pytest + python-docx diff | 14/14 documents-types | À chaque sprint document |
| **Tests E2E** | Playwright | 10 scénarios critiques | Sprint 8 puis continu |
| **Tests de charge** | Artillery / k6 | 100 users simultanés | Sprint 22 |

### 4.2 Definition of Done (DoD) sprint

Une tâche **est terminée** si :

- [ ] Code écrit et committé
- [ ] Tests unitaires passent
- [ ] Tests d'intégration passent (si applicable)
- [ ] Documentation à jour (`.md` modifié si besoin)
- [ ] Linting OK (Ruff, ESLint, Prettier, Black)
- [ ] Déployée en staging
- [ ] Vérification manuelle UI (si applicable)
- [ ] PR mergée

### 4.3 Outils qualité

```yaml
# .pre-commit-config.yaml
- repo: https://github.com/astral-sh/ruff-pre-commit
  hooks:
    - id: ruff
    - id: ruff-format

- repo: local
  hooks:
    - id: prettier
      name: prettier
      entry: pnpm prettier --write
      language: system
      files: \.(ts|tsx|css|md)$

    - id: typecheck
      name: typecheck
      entry: pnpm typecheck
      language: system
```

### 4.4 CI GitHub Actions (extrait)

```yaml
name: CI

on: [push, pull_request]

jobs:
  backend:
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
      - run: pip install -r requirements.txt
      - run: ruff check .
      - run: black --check .
      - run: mypy app
      - run: pytest --cov=app --cov-report=xml

  frontend:
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
      - run: pnpm typecheck
      - run: pnpm test
      - run: pnpm build

  e2e:
    needs: [backend, frontend]
    steps:
      - uses: actions/checkout@v4
      - run: docker-compose up -d
      - run: pnpm playwright install
      - run: pnpm test:e2e
```

---

## 5. KPIs projet (suivi continu)

### 5.1 KPIs techniques

À mesurer en fin de chaque sprint :

| KPI | Objectif | Comment mesurer | Action si rouge |
|---|---|---|---|
| **Vélocité** (% tâches estimées vs livrées) | 90-100 % | Linear / GitHub | Réduire scope sprint suivant |
| **Couverture tests** | > 70 % | pytest-cov + Vitest | Ajouter tests prioritaires |
| **Bugs critiques en backlog** | < 5 | Sentry + Linear | Bug bash sprint dédié |
| **Build time** | < 5 min | GitHub Actions | Optimiser ou parallel jobs |
| **Erreurs prod** | < 5/jour (Year 1) | Sentry | Patch immédiat |
| **Uptime staging** | > 95 % | Vercel + Render dashboards | Investiguer downtime |
| **Coûts infra** | < 200 USD/mois | Vercel + Render + Anthropic dashboards | Optimisations |

### 5.2 KPIs produit

| KPI | Objectif Year 1 | Comment mesurer |
|---|---|---|
| **Documents-types couverts** | 14 / 14 | Tests E2E |
| **Procédures couvertes** | 20 / 20 | Tests E2E |
| **AC inscrites (essai)** | 30+ | Supabase |
| **AC payantes** | 10+ | Stripe |
| **MRR** | 950 k FCFA | Stripe |
| **Marchés générés via la plateforme** | 100+ | Database |
| **NPS PRMP** | > 50 | Sondages trimestriels |
| **Taux de conversion essai → payant** | > 25 % | Funnel analytics |

### 5.3 KPIs personnels (santé mentale)

À auto-évaluer chaque vendredi soir, échelle 1-5 :

| KPI | Objectif | Action si < 3 |
|---|---|---|
| **Énergie** (1=épuisé, 5=plein d'énergie) | ≥ 4 | Lever le pied, dormir |
| **Motivation** (1=découragé, 5=enthousiaste) | ≥ 3 | Pause + revoir vision |
| **Sentiment d'avancement** (1=bloqué, 5=en flow) | ≥ 4 | Décomposer tâches plus petites |
| **Équilibre vie perso/pro** | ≥ 3 | Couper plus tôt, week-end strict OFF |
| **Qualité du code écrit** | ≥ 4 | Refacto + tests sprint suivant |

> 💡 **Important** : ces KPIs ne sont **pas optionnels**. En solo, le bien-être est la condition même de la livraison. Un dev épuisé ne livre pas.

---

## 6. Gestion des risques (registre)

### 6.1 Registre des risques

| ID | Risque | Probabilité | Impact | Score | Mitigation principale | Owner | Statut |
|---|---|---|---|---|---|---|---|
| R-01 | **Burnout solo dev** | Très élevée | Critique | 25 | Sprints courts + paliers + week-end OFF | Touré | 🟠 Surveillé |
| R-02 | **Module DOCX déborde** | Élevée | Critique | 20 | Buffer S7 + simplifier | Touré | 🟠 |
| R-03 | **DP PI plus complexe** | Élevée | Critique | 20 | Plan A : reporter en V1.5 | Touré | 🟠 |
| R-04 | **AC pilotes non engagées** | Moyenne | Élevé | 12 | Pilotes "amis" + gratuité 6 mois | Touré | 🟢 |
| R-05 | **Coûts LLM dérapent** | Moyenne | Moyen | 9 | Prompt caching + Haiku | Touré | 🟢 |
| R-06 | **Bugs DOCX qualité** | Élevée | Élevé | 16 | Golden files + LibreOffice review | Touré | 🟠 |
| R-07 | **Hallucinations IA juridiques** | Moyenne | Critique | 15 | RAG strict + citations sources | Touré | 🟠 |
| R-08 | **Concurrence émerge** | Moyenne | Élevé | 12 | Time-to-market + moats corpus | - | 🟢 |
| R-09 | **Maladie / event personnel** | Moyenne | Élevé | 12 | Buffer 2 mois + docs à jour | - | 🟢 |
| R-10 | **Dette technique cumulée** | Élevée | Moyen | 12 | 15 % refacto / sprint | Touré | 🟠 |
| R-11 | **Trésorerie insuffisante** | Moyenne | Élevé | 12 | Pré-ventes + subvention | - | 🟢 |
| R-12 | **Sécurité / fuite de données** | Faible | Critique | 10 | Audit + 2FA + RLS strict | Touré | 🟢 |

**Légende score** = probabilité × impact (1-5 chacun, max 25).

### 6.2 Plans d'action par risque

#### R-01 — Burnout (le plus critique)

**Symptômes précoces** :
- Difficulté à se lever le matin
- Code de moindre qualité (bugs en augmentation)
- Procrastination sur les tâches
- Irritabilité

**Actions immédiates si détecté** :
1. **Couper 24-48h** complètement
2. **Refaire le planning** : décrocher des features non critiques
3. **Parler à un mentor / pair**
4. Si persiste > 2 semaines : envisager un coach

**Prévention** :
- Tracking mensuel des heures travaillées (objectif : ≤ 40h/semaine)
- 1 vraie pause de 1 semaine tous les 3 mois
- Sport régulier, sommeil > 7h

#### R-02 — Module DOCX déborde

**Détection** : sprint S6 doit livrer le moteur DOCX core. Si à mi-sprint, < 50 % fait → alerte.

**Plans** :
- **Plan A** : prolonger d'1 sprint (S7 absorbe)
- **Plan B** : simplifier le polymorphisme (gérer manuellement les variants au début)
- **Plan C** : utiliser bibliothèques existantes (docx-templater, etc.) au lieu de construire from scratch

#### R-03 — DP PI complexe

**Détection** : à fin S17 (DP PI partiel), évaluer.

**Plans** :
- **Plan A** : prolonger sur S18 entier (Pack PI inputs livré fin déc 26)
- **Plan B** : V1 = Pack T/F/S complet + Présélection PI seule. DP PI/DRP-PI/DC-PI/Eval PI en V1.5.
- **Plan C** : recruter un freelance senior IA pour S18-S20 (~1.5M FCFA budget)

#### R-07 — Hallucinations IA juridiques

C'est **un risque produit majeur**. Une mauvaise réponse de l'IA peut entraîner une non-conformité → recours → annulation.

**Mitigation systémique** :
- RAG strict avec **citation obligatoire des sources**
- Validation `AgentJuriste_Conformite` (déterministe) avant chaque génération
- Tests exhaustifs (golden files)
- **Disclaimer légal** dans l'UI : "PRMPpro assiste mais ne décide pas. La PRMP reste responsable."
- **Logging** de toutes les recommandations IA pour audit a posteriori

---

## 7. Communication et stakeholders

### 7.1 Stakeholders identifiés

| Stakeholder | Niveau | Type d'attente | Fréquence comm |
|---|---|---|---|
| **AC pilotes** (2-3 entités) | Très élevé | Logiciel fonctionnel + support | Hebdo (WhatsApp + email) |
| **ARMP (Bénin)** | Élevé | Conformité + transparence | Trimestriel (rapport activité) |
| **Mentor / advisor business** | Moyen | Avancement projet + KPIs | Mensuel (call 1h) |
| **Investisseurs potentiels** (Year 2) | Faible (Year 1) | Traction + KPIs | Trimestriel (newsletter) |
| **Communauté tech béninoise** | Moyen | Inspiration + visibilité | Mensuel (blog post / LinkedIn) |
| **Famille / proches** | Élevé | Santé + équilibre vie | Quotidien |

### 7.2 Routines de communication externes

| Cadence | Action | Public |
|---|---|---|
| **Quotidien** | Réponse messages WhatsApp AC pilotes | AC pilotes |
| **Hebdo** | Update WhatsApp/email status AC pilotes | AC pilotes |
| **Bi-mensuel** | Tweet / LinkedIn post sur l'avancement | Communauté |
| **Mensuel** | Blog post technique + démo vidéo | Communauté + prospects |
| **Trimestriel** | Newsletter aux investisseurs potentiels | Investisseurs |
| **Trimestriel** | Rapport ARMP (en cas de partenariat) | ARMP |
| **Semestriel** | Évènement / webinaire | Marché |

### 7.3 Modèle de "newsletter mensuelle"

```
PRMPpro - Newsletter Mois X

📊 Cette mois :
- [Réalisation 1]
- [Réalisation 2]
- [Réalisation 3]

📈 KPIs :
- AC pilotes : X
- Marchés générés via la plateforme : Y
- MRR : Z FCFA

🎯 Objectifs mois prochain :
- [...]

🐛 Difficultés rencontrées :
- [Honnêteté radicale - apprend la confiance]

💬 Témoignage AC :
- "Citation"

🙏 Aide demandée :
- [...]
```

---

## 8. Documentation projet

### 8.1 Trois niveaux de documentation

#### Niveau 1 : Stratégique (`prmppro-cahier-des-charges/`)

Le présent package — **9 fichiers `.md` de référence**. À mettre à jour à chaque décision structurelle.

#### Niveau 2 : Architecture (`docs/architecture/`)

Documentation technique évolutive :

```
docs/
├── architecture/
│   ├── decisions/                    # ADRs (Architecture Decision Records)
│   │   ├── 0001-choisir-supabase.md
│   │   ├── 0002-pgvector-vs-pinecone.md
│   │   └── ...
│   ├── diagrammes/                   # Mermaid + PNG
│   │   ├── data-flow-ppm.md
│   │   ├── sequence-generation-dao.md
│   │   └── ...
│   └── api/                          # OpenAPI auto-généré
└── runbooks/                          # Procédures opérationnelles
    ├── deploiement-prod.md
    ├── restauration-backup.md
    └── ...
```

#### Niveau 3 : Code (commentaires + `CLAUDE.md`)

- **Docstrings** sur toutes les fonctions publiques
- **`CLAUDE.md`** racine du repo + dans chaque dossier critique
- **README** dans chaque module Python important

### 8.2 ADRs (Architecture Decision Records)

À chaque décision technique structurante, créer un ADR :

```markdown
# ADR-0001 : Utiliser Supabase comme backend principal

## Statut

Accepté — Avril 2026

## Contexte

Solo dev sur 12 mois. Besoin de DB + Auth + Storage + RLS.

## Décision

Utiliser Supabase Pro plutôt que :
- AWS (trop complexe à gérer en solo)
- Firebase (NoSQL inadapté à nos besoins relationnels)
- Stack manuelle (Postgres + Auth0 + S3) trop chronophage

## Conséquences

✅ Setup en 1 jour vs 1 semaine
✅ RLS natif + auth intégrée
✅ Coût ~25 USD/mois acceptable

⚠️ Vendor lock-in modéré (PostgreSQL exportable mais pas l'auth)
⚠️ Limites scaling à terme (mais OK Year 1-3)
```

---

## 9. Onboarding futur (préparer la suite)

### 9.1 Documentation pour onboarder un dev junior

À préparer **dès Year 1** au cas où un dev rejoindrait Year 2 :

| Document | Délai | Statut |
|---|---|---|
| `CONTRIBUTING.md` (setup local, conventions) | Sprint 5 | À faire |
| `CLAUDE.md` racine (essentiels) | Sprint 1 | ✓ |
| `docs/architecture/decisions/` (10+ ADRs) | Continu | En cours |
| `docs/runbooks/` (5+ procédures opérationnelles) | Sprint 22 | À faire |
| Vidéo de "code walkthrough" (30 min) | Sprint 24 | À faire |

### 9.2 Profil de premier hire potentiel (Year 2)

| Profil | Quand | Pourquoi |
|---|---|---|
| **Freelance designer UX** | Sprint 8-9 (M3-M4) | Polish UX MVP, design system |
| **Freelance dev senior** (ponctuel) | Sprint 17-20 si retard PI | Renfort technique critique |
| **Premier hire full-time** : dev fullstack | Year 2 (Q3-Q4) | Si MRR > 5M FCFA/mois |
| **Hire commercial** | Year 2 mi-année | Si signaux PMF clairs |

---

## 10. Modèle financier opérationnel

### 10.1 Budget prévisionnel Year 1

| Poste | Mensuel | Annuel |
|---|---|---|
| **Salaire fondateur** (minimum vital) | 250 000 FCFA | 3 000 000 FCFA |
| **Infra (Vercel + Render + Supabase)** | 50 000 FCFA | 600 000 FCFA |
| **API Anthropic** (Claude Sonnet 4) | 80 000 FCFA | 960 000 FCFA |
| **Outils (Sentry, etc.)** | 20 000 FCFA | 240 000 FCFA |
| **Marketing (digital)** | 50 000 FCFA | 600 000 FCFA |
| **Comptabilité + juridique** | 25 000 FCFA | 300 000 FCFA |
| **Divers (déplacements, formations)** | 25 000 FCFA | 300 000 FCFA |
| **TOTAL** | **500 000 FCFA** | **6 000 000 FCFA** |

### 10.2 Sources de financement Year 1

| Source | Cible | Statut |
|---|---|---|
| **Bootstrap fondateur** | 5 000 000 FCFA (apport perso) | Disponible |
| **Subvention innovation** (ABE, FNDA) | 10-20 M FCFA | À solliciter Q3 2026 |
| **Pré-vente AC pilotes** | 5-10 M FCFA (contrats annuels avancés) | À structurer Q4 2026 |
| **Concours startup** (Orange Bénin, MTN, Africa50) | 5-15 M FCFA si lauréat | Candidatures |

**Plan A** : bootstrap + 1 subvention + pré-ventes → autonomie Year 1.

**Plan B** : si stratégie Plan A insuffisante, lever **30-50 M FCFA** auprès d'investisseurs anges UEMOA en milieu Year 2.

### 10.3 Tableau de bord financier mensuel

À tenir à jour chaque fin de mois (5 minutes) :

| Indicateur | Mois courant | Cumul Year 1 | Objectif Year 1 |
|---|---|---|---|
| Trésorerie | X FCFA | - | > 1 M FCFA buffer |
| MRR | X FCFA | - | 950 k FCFA fin Y1 |
| Burn rate | X FCFA/mois | - | < 500 k FCFA/mois |
| Runway | X mois | - | > 6 mois |
| Coûts infra | X FCFA | - | < 100 USD/mois |
| Coûts LLM | X FCFA | - | < 100 USD/mois |

---

## 11. Procédures opérationnelles critiques

### 11.1 Procédure : déploiement en production

```
1. Tous les tests CI passent ✓
2. Tests E2E manuels validés sur staging ✓
3. AC pilotes prévenues 24h avant ✓
4. Backup DB pris ✓
5. Tag git de version créé (v1.X.Y) ✓
6. Merge staging → main ✓
7. Vercel + Render auto-deploy ✓
8. Monitoring intensif première heure (Sentry) ✓
9. Communication post-deploy aux AC ✓
```

### 11.2 Procédure : gestion incident production

```
P0 - Outage total (site inaccessible, DB down)
  → Rollback immédiat (revenir au tag précédent)
  → Investigation + fix
  → Communication AC dans l'heure

P1 - Bug critique (génération document échoue)
  → Hotfix dans la journée
  → Communication AC

P2 - Bug majeur (UX dégradée)
  → Fix sprint suivant
  → Workaround documenté

P3 - Bug mineur
  → Backlog
```

### 11.3 Procédure : onboarding d'une AC pilote

```
1. Démo personnalisée (1h)
2. Inscription + configuration AC ensemble (1h)
3. Import 1er PTAB de l'AC (assistance)
4. Génération 1er DAO sur cas réel (assistance)
5. Suivi hebdomadaire (WhatsApp) le 1er mois
6. Suivi mensuel par la suite
7. Témoignage / case study à 3 mois
```

---

## 12. Synthèse — recettes du succès solo

### 12.1 Les 10 règles d'or

1. **Documentation = infrastructure**, pas un nice-to-have
2. **Sprints courts** (2 semaines max) avec livrables démontrables
3. **Tests dès le départ**, pas "plus tard"
4. **15 % du temps en refacto** chaque sprint
5. **Week-end strict OFF** (santé > vélocité)
6. **Claude Code = multiplicateur**, pas un magicien (scope les tâches)
7. **AC pilotes "amis"** dès le mois 1 (feedback réel)
8. **KPIs personnels** (énergie, motivation) suivis comme les KPIs techniques
9. **Plans de décrochage** documentés (anti-stress)
10. **Honnêteté radicale** dans la com externe (construit la confiance)

### 12.2 Les 3 dangers à éviter absolument

1. **Coder sans tester** → dette technique mortelle en solo
2. **Travailler 60h/semaine** → burnout en 6 mois maximum
3. **Vouloir tout faire en V1** → ne jamais finir → mort du projet

### 12.3 Le mantra

> *"Ship des choses petites mais excellentes, plus souvent que tu ne penses possible."*

---

*Fin du document Organisation Projet. Suite : `09-glossaire-corpus.md` pour le lexique métier et l'index du corpus existant.*
