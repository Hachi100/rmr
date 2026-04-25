# 06 — Architecture des Agents IA

> **Les 31 agents IA + le RAG + l'orchestration.**
> 
> Le cerveau de PRMPpro.

---

## 1. Vision d'ensemble du système IA

### 1.1 Architecture multi-agents

PRMPpro ne s'appuie pas sur **un seul modèle** qui ferait tout. Il est composé de **31 agents spécialisés** qui collaborent.

**Pourquoi 31 agents et pas un super-prompt ?**

| Avantage | Conséquence |
|---|---|
| **Spécialisation** | Chaque agent est expert d'un domaine étroit (ex : extraction TDR Travaux ≠ extraction TDR PI) |
| **Coût optimisé** | Tâches simples → Claude Haiku 4.5 (rapide, peu cher) ; tâches complexes → Claude Sonnet 4 |
| **Testabilité** | Chaque agent est unitairement testable |
| **Évolutivité** | On peut améliorer un agent sans toucher aux autres |
| **Robustesse** | Si un agent échoue, l'orchestrateur peut basculer en dégradé |
| **Lisibilité** | Architecture claire pour le solo dev (et pour Claude Code) |

### 1.2 Carte des 31 agents par catégorie

```
┌─────────────────────────────────────────────────────────────────┐
│  EXTRACTEURS (5 agents)                                         │
│  ├─ AgentExtracteurPTAB                                         │
│  ├─ AgentExtracteurTDR_Travaux                                  │
│  ├─ AgentExtracteurTDR_Services                                 │
│  ├─ AgentExtracteurTDR_Fournitures                              │
│  └─ AgentExtracteurTDR_PI                                       │
│  + AgentExtracteurPropositionPDF (extraction offres reçues)    │
├─────────────────────────────────────────────────────────────────┤
│  RÉDACTEURS DE DOCUMENTS (14 agents)                            │
│  ├─ AgentRedacteur_DAO_Travaux        (Doc 1 - référence T)     │
│  ├─ AgentRedacteur_DAO_Services       (Doc 2 - référence S)     │
│  ├─ AgentRedacteur_DAO_Fournitures    (Doc 3 - référence F)     │
│  ├─ AgentRedacteur_Prequalification   (Doc 4)                   │
│  ├─ AgentRedacteur_PreselectionPI     (Doc 5)                   │
│  ├─ AgentRedacteur_DP_PI              (Doc 6 - référence PI)    │
│  ├─ AgentRedacteur_DRP_PI             (Doc 7, hérite Doc 6)     │
│  ├─ AgentRedacteur_DRP_Travaux        (Doc 8, hérite Doc 1)     │
│  ├─ AgentRedacteur_DRP_FS             (Doc 9, polymorphe F/S)   │
│  ├─ AgentRedacteur_DC_FS              (Doc 10, hérite Doc 9)    │
│  ├─ AgentRedacteur_DC_Travaux         (Doc 11, hérite Doc 8)    │
│  ├─ AgentRedacteur_AvisGeneral                                  │
│  ├─ AgentRedacteur_PV_Ouverture                                 │
│  └─ AgentRedacteur_FicheRetrait       (Doc 14)                  │
├─────────────────────────────────────────────────────────────────┤
│  ÉVALUATEURS (3 agents)                                         │
│  ├─ AgentEvaluateur_PI                (Doc 12)                  │
│  ├─ AgentEvaluateur_TFS               (Doc 13)                  │
│  └─ AgentPreNotation_Evaluation       (suggestions IA)          │
├─────────────────────────────────────────────────────────────────┤
│  ANALYSTES & VALIDATEURS (4 agents)                             │
│  ├─ AgentAnalyste_OAB                 (formule M, justifications)│
│  ├─ AgentJuriste_Conformite           (27 règles transversales) │
│  ├─ AgentValidateur_PPM               (cohérence + alertes)     │
│  └─ AgentValidateur_Coherence_Documents                         │
├─────────────────────────────────────────────────────────────────┤
│  WORKFLOW & SUIVI (3 agents)                                    │
│  ├─ AgentSuivi_Procedure              (états, transitions)      │
│  ├─ AgentSuivi_Execution              (contrats, réceptions)    │
│  └─ AgentDelai_Vigilant               (alertes proactives)      │
├─────────────────────────────────────────────────────────────────┤
│  TRANSVERSAUX (3 agents)                                        │
│  ├─ AgentArchiviste                   (archivage légal)         │
│  ├─ AgentRecherche_Corpus             (RAG queries)             │
│  └─ AgentAssistant_Conversationnel    (M10 - chat principal)    │
└─────────────────────────────────────────────────────────────────┘

Total : 5 + 1 + 14 + 3 + 4 + 3 + 3 = 33 agents
```

> 📝 **Note** : on parle de 31 agents principaux + 2 utilitaires (`AgentRecherche_Corpus`, `AgentExtracteurPropositionPDF`) qui sont parfois invoqués comme outils plutôt que comme agents autonomes.

### 1.3 Patterns d'agents

#### Pattern 1 — Agent simple (un appel LLM)

L'agent prend une entrée structurée, appelle Claude une fois, retourne une sortie structurée. Exemple : `AgentExtracteurPTAB`.

#### Pattern 2 — Agent en chaîne (multi-étapes)

L'agent enchaîne plusieurs appels Claude. Exemple : `AgentRedacteur_DAO_Travaux` (extraction → wizards → validation → génération).

#### Pattern 3 — Agent avec outils

L'agent utilise des **tools** (fonctions Python) pour effectuer des actions. Exemple : `AgentEvaluateur_PI` qui peut appeler `MoteurEvaluationPI.calculer_note_combinee_sfqc()`.

#### Pattern 4 — Agent avec mémoire

L'agent garde un contexte conversationnel. Exemple : `AgentAssistant_Conversationnel`.

#### Pattern 5 — Agent avec héritage

Un agent hérite d'un autre (DRP-Travaux hérite de DAO-Travaux). Implémentation via classes Python + composition de prompts.

---

## 2. Spécification détaillée des agents (les plus critiques)

> Chaque agent est documenté ici avec : mission, modèle utilisé, entrées/sorties, prompt système (extrait), outils disponibles. Le détail complet est dans les **13 spécifications documents-types** déjà rédigées (`prmp-corpus/specifications/`).

### 2.1 Extracteurs

#### `AgentExtracteurPTAB`

**Mission** : analyser un fichier PTAB (Excel ou PDF) et identifier les lignes budgétaires nécessitant un prestataire externe.

**Modèle** : Claude Sonnet 4

**Entrées** :
```python
class ExtracteurPTABInput(BaseModel):
    fichier_path: str
    type_ac: str  # 'mairie' | 'ministere' | etc.
    annee_budgetaire: int
```

**Sorties** :
```python
class ExtracteurPTABOutput(BaseModel):
    lignes_brutes: list[LignePTAB]
    lignes_marches: list[LignePTAB]      # Nécessitent prestataire externe
    lignes_hors_marche: list[LignePTAB]  # Filtrées (salaires, charges, etc.)
    lignes_ambigues: list[LignePTAB]     # À valider manuellement
    rapport_extraction: str
```

**Prompt système** (extrait) :
```
Tu es un expert de la commande publique béninoise. Tu analyses un PTAB pour identifier 
les lignes qui nécessiteront un marché public.

CRITÈRES POUR "MARCHÉ" :
- Acquisition de biens/services/travaux auprès d'un prestataire externe
- Montant > seuil de dispense (paramétrable selon AC)
- Pas de salaires, frais bancaires, charges récurrentes fixes

CRITÈRES POUR "HORS-MARCHÉ" :
- Salaires et indemnités du personnel
- Frais bancaires
- Loyers (sauf si > seuil)
- Carburant en compte courant
- Électricité/eau forfaitaires
- Subventions et transferts

CRITÈRES POUR "AMBIGU" :
- Montant juste à la frontière du seuil
- Description ambiguë (ex : "frais divers")
- Catégorie inhabituelle pour ce type d'AC

Retourne ta classification avec une justification courte par ligne.
```

#### `AgentExtracteurTDR_Travaux`

**Mission** : analyser des TDR Travaux uploadés et extraire les variables nécessaires à la génération du DAO Travaux (Doc 1).

**Modèle** : Claude Sonnet 4

**Entrées** :
```python
class ExtracteurTDRTravauxInput(BaseModel):
    fichier_path: str
    montant_previsionnel_ht: float
    type_procedure: str  # 'AOO' | 'AOP' | 'AOR'
```

**Sorties** :
```python
class ExtracteurTDRTravauxOutput(BaseModel):
    objet_marche: str
    description_detaillee: str
    lieu_execution: list[str]
    delai_execution_jours: int
    bordereau_quantites_extrait: list[dict]
    plans_techniques_references: list[str]
    normes_applicables: list[str]
    visite_de_site_requise: bool
    variantes_techniques_autorisees: bool
    allotissement_recommande: bool
    nb_lots_recommandes: Optional[int]
    confiance_extraction: float  # 0-1
    points_a_valider: list[str]
```

**Outils** : `extract_text_from_docx`, `extract_text_from_pdf`, `extract_tables`, `query_corpus_metier`

**Prompt système** : voir `prmp-corpus/specifications/01-DAO-travaux-specification-agent-v2.md` §6.2

> 🔁 Les agents `ExtracteurTDR_Services`, `ExtracteurTDR_Fournitures`, `ExtracteurTDR_PI` suivent le même pattern avec des champs adaptés à chaque nature.

### 2.2 Rédacteurs (cœur de la valeur)

#### `AgentRedacteur_DAO_Travaux` (référence)

**Mission** : générer un DAO Travaux complet (Doc 1) à partir des données du marché.

**Modèle** : Claude Sonnet 4 (pour les sections critiques) + Haiku 4.5 (pour les transformations simples)

**Architecture interne** (héritage pour DRP-T et DC-T) :

```python
class AgentRedacteurDAOTravaux:
    """Agent rédacteur du DAO Travaux (référence)."""
    
    document_type = "DAO_TRAVAUX"
    base_template_path = "armp-sources/doc01-dao-travaux.docx"
    config_dir = "config/dao_travaux/"
    
    nb_variables = ~90      # Selon spécification 01-DAO-travaux
    nb_footnotes_regles = 65
    nb_branches_conditionnelles = 6
    
    async def generer(self, marche: Marche, variables: dict) -> Document:
        # Phase 1 : Wizards (collecter variables manquantes)
        await self.wizard_allotissement(marche, variables)
        await self.wizard_qualification(marche, variables)
        await self.wizard_preferences(marche, variables)
        await self.wizard_calendrier(marche, variables)
        
        # Phase 2 : Calculs automatiques
        variables["garantie_montant"] = CalculateurGarantie.calc(variables["montant_ht"])
        variables["delai_min_remise_offres"] = CalculateurDelais.min_remise_offres(...)
        
        # Phase 3 : Validation Agent Juriste
        validation = await self.juriste.valider(variables)
        if validation.erreurs_bloquantes:
            return DocumentEchec(erreurs=validation.erreurs_bloquantes)
        
        # Phase 4 : Génération DOCX
        document = await DocumentGenerationService.generer(
            document_type=self.document_type,
            variables=variables,
            polymorphic_pivot=None  # DAO Travaux pas polymorphe
        )
        
        return document
```

**Outils** : `wizard_allotissement`, `wizard_qualification`, `wizard_preferences`, `calculateur_garantie`, `validate_juridique`, `generate_dao_docx`

**Prompt système** : voir `prmp-corpus/specifications/01-DAO-travaux-specification-agent-v2.md`

#### `AgentRedacteur_DRP_Travaux` (variant héritage)

```python
class AgentRedacteurDRPTravaux(AgentRedacteurDAOTravaux):
    """Hérite du DAO Travaux + 4 adaptations DRP."""
    
    document_type = "DRP_TRAVAUX"
    base_template_path = "armp-sources/doc08-drp-travaux.docx"
    config_dir = "config/drp_travaux/"
    
    nb_variables = ~75
    nb_footnotes_regles = 45  # Dont 28 communes Doc 1
    nb_branches_conditionnelles = 4  # Pas AOP, pas international
    
    async def generer(self, marche, variables):
        # Validation supplémentaire DRP
        if not (10_000_000 <= variables["montant_ht"] < self.seuil_passation_T):
            raise ValueError("Montant hors fourchette DRP Travaux")
        
        # Routage automatique CCMP au lieu DNCMP
        variables["organe_controle"] = "CCMP"
        
        # Suppression de l'option international
        variables["mode_publication"] = "affichage_local"
        variables["delai_remise_offres_jours_ouvrables"] = 10
        
        return await super().generer(marche, variables)
```

#### `AgentRedacteur_DRP_FS` (polymorphe combiné)

```python
class AgentRedacteurDRP_FS:
    """Document polymorphe F/S — utilise DocumentPolymorphicEngine."""
    
    document_type = "DRP_FS"
    base_template_path = "armp-sources/doc09-drp-fs.docx"
    
    async def generer(self, marche, variables):
        # PHASE 1 - OBLIGATOIRE : déterminer la nature
        nature = variables.get("nature_marche")
        if nature not in ("FOURNITURES", "SERVICES"):
            raise ValueError("DRP F/S : nature_marche obligatoire (F ou S)")
        
        # PHASE 2 - Déléguer aux wizards adaptés
        if nature == "FOURNITURES":
            await AgentRedacteurDAOFournitures.wizards_specifiques(...)
        else:
            await AgentRedacteurDAOServices.wizards_specifiques(...)
        
        # PHASE 3 - Génération avec polymorphisme F/S
        document = await DocumentGenerationService.generer(
            document_type="DRP_FS",
            variables=variables,
            polymorphic_pivot=nature
        )
        
        return document
```

#### `AgentRedacteur_DP_PI` (référence PI)

**Mission** : générer un DP PI (Doc 6) — le plus complexe des inputs (~160 pages, 60 footnotes, 297 placeholders).

**Modèle** : Claude Sonnet 4

**Caractéristique unique** : polymorphisme à 7 méthodes (SFQC, SFQ, SMC, SCBD, SQC, SCI, SED) × 2 modes rémunération (forfaitaire, temps passé).

**Spécifications complètes** : `prmp-corpus/specifications/06-DP-PI-specification-agent.md`

### 2.3 Évaluateurs (cœur de la valeur outputs)

#### `AgentEvaluateur_PI` (Doc 12)

**Mission** : analyser les propositions PI reçues et produire le rapport d'évaluation complet (5 sous-documents).

**Modèle** : Claude Sonnet 4

**Architecture interne** :

```python
class AgentEvaluateurPI:
    """Le premier agent OUTPUT du système."""
    
    async def evaluer(
        self,
        marche: Marche,
        propositions_paths: list[str],
        notes_evaluateurs: dict,  # {soum_id: {evaluateur: {critere: note}}}
    ) -> RapportEvaluationPI:
        
        # Phase 1 : Importation et extraction IA
        propositions_extraites = []
        for path in propositions_paths:
            extraction = await AgentExtracteurPropositionPDF.extraire(
                path, type_doc="PI"
            )
            propositions_extraites.append(extraction)
        
        # Phase 2 : PV ouverture techniques (auto-rempli depuis extraction)
        pv_ouverture = await AgentRedacteur_PV_Ouverture.generer(
            marche, propositions_extraites
        )
        
        # Phase 3 : Calculs notation collégiale
        for soum_id, notes in notes_evaluateurs.items():
            # NM par critère = (A+B+C+D)/4
            # Détection écarts substantiels
            # Note globale = Σ(NM × pondération_critère)
            score = CalculateurNoteMoyenne4Eval.calculer(notes)
            evaluation.note_technique_totale = score.totale
            evaluation.ecarts_substantiels = score.ecarts_alertes
        
        # Phase 4 : Détermination cabinets qualifiés
        qualifies = [s for s in soumissionnaires if s.note_tech >= note_min]
        
        # Phase 5 : Évaluation financière selon méthode
        moteur = MoteurEvaluationPI(marche.methode_pi)
        if marche.methode_pi == "SFQC":
            for soum in qualifies:
                soum.note_financiere = moteur.calculer_sf(soum, qualifies)
                soum.score_combine = (
                    soum.note_tech * marche.ponderation_T_pct / 100 +
                    soum.note_financiere * (100 - marche.ponderation_T_pct) / 100
                )
        # SFQ, SMC, SCBD : autres algorithmes
        
        # Phase 6 : Classement final + recommandation
        classement = sorted(qualifies, key=lambda s: s.score_final, reverse=True)
        attributaire = classement[0]
        
        # Phase 7 : Génération justification (LLM)
        justification = await AgentGenerateurJustificationLLM.generer(
            attributaire, classement, methode=marche.methode_pi
        )
        
        # Phase 8 : Génération rapport DOCX
        rapport = await DocumentGenerationService.generer(
            document_type="RAPPORT_EVAL_PI",
            variables={
                "soumissionnaires": propositions_extraites,
                "notes": notes_evaluateurs,
                "classement": classement,
                "attributaire": attributaire,
                "justification": justification,
                ...
            },
            polymorphic_pivot=marche.methode_pi
        )
        
        # Phase 9 : Démarrer workflow post-attribution
        await WorkflowPostAttribution.demarrer(
            marche=marche,
            attributaire=attributaire,
            j3_pieces=True,
            j5_recours=True,
        )
        
        return rapport
```

**Outils** : tous les calculateurs + extracteur PDF + générateur LLM + workflow post-attribution

**Spécifications complètes** : `prmp-corpus/specifications/12-rapport-eval-PI-specification-agent.md`

#### `AgentEvaluateur_TFS` (Doc 13)

**Mission** : variant du Doc 12 pour la famille T/F/S avec polymorphisme `nature_marche` (3 valeurs au lieu de 7 méthodes).

**Différences clés** :
- Pas de notation collégiale 4 évaluateurs
- Évaluation en 1 phase (pas tech puis fin)
- Application formule OAB obligatoire : M = 0,80 × (0,6×Fm + 0,4×Fc)
- Préférences UEMOA par composante (fn 15)

**Spécifications complètes** : `prmp-corpus/specifications/13-rapport-eval-TFS-specification-agent.md`

#### `AgentPreNotation_Evaluation`

**Mission** : suggérer une note pour chaque critère d'évaluation, avec justification, à partir de la lecture de la proposition.

**Modèle** : Claude Sonnet 4

**Particularité** : son output n'est jamais utilisé directement — la PRMP doit valider/corriger. C'est un **assistant**, pas un décideur.

```python
class AgentPreNotation:
    async def suggerer_notes(
        self,
        proposition_extraite: PropositionExtractionPI,
        bareme: BaremeEvaluation,
    ) -> list[SuggestionNote]:
        suggestions = []
        for critere in bareme.criteres:
            prompt = f"""
            Tu lis la proposition technique de {proposition_extraite.cabinet}.
            
            Critère à noter : {critere.nom} ({critere.points_max} points max)
            Sous-critères : {critere.sous_criteres}
            
            Voici les sections pertinentes de la proposition :
            {proposition_extraite.sections_pertinentes(critere)}
            
            Évalue cette proposition sur ce critère.
            Retourne :
            - Une note suggérée (justifiée)
            - Les points forts (3-5)
            - Les points faibles (3-5)
            - Une note de confiance (0-1) sur ta suggestion
            """
            ...
            suggestions.append(SuggestionNote(...))
        return suggestions
```

### 2.4 Analystes & Validateurs

#### `AgentAnalyste_OAB`

**Mission** : appliquer la formule OAB et gérer le workflow de justification.

**Modèle** : Pas de LLM pour le calcul (formule déterministe), Claude Sonnet 4 pour la rédaction des courriers de demande de justification.

```python
class AgentAnalysteOAB:
    K1 = 0.80
    K2_FM = 0.6
    K2_FC = 0.4
    
    def calculer_M(
        self, 
        offres_corrigees: list[float], 
        estimation_previsionnelle: float
    ) -> dict:
        N = len(offres_corrigees)
        Fm = sum(offres_corrigees) / N
        Fc = estimation_previsionnelle
        M = self.K1 * (self.K2_FM * Fm + self.K2_FC * Fc)
        
        offres_oab = [
            (i, prix) for i, prix in enumerate(offres_corrigees) if prix < M
        ]
        
        return {
            "M": round(M, 2),
            "Fm": round(Fm, 2),
            "Fc": Fc,
            "N": N,
            "offres_anormalement_basses": offres_oab,
            "formule_appliquee": f"M = 0,80 × (0,6 × {Fm:,.0f} + 0,4 × {Fc:,.0f}) = {M:,.0f} FCFA",
        }
    
    async def generer_courrier_justification(self, soumissionnaire, prix_oab, M):
        """LLM rédige le courrier de demande de justification (1 page)."""
        ...
```

#### `AgentJuriste_Conformite`

**Mission** : valider qu'un document généré respecte les **27 règles transversales** + règles spécifiques du document-type.

**Modèle** : pas systématiquement LLM. Beaucoup de validations sont déterministes (ex : "garantie = 1 % du montant ?"). LLM seulement pour les zones grises.

```python
class AgentJuristeConformite:
    REGLES_TRANSVERSALES = [
        "GARANTIE_1PCT",          # Art. 68 CMP
        "PUBLICATION_UEMOA",      # 12 j ouvrables
        "PIECES_3J_OUVRABLES",    # Art. 73
        "OHADA_GARANTIES",
        "MPME_2020_03",
        # ... 22 autres
    ]
    
    async def valider(self, document: DocumentEnGeneration) -> ResultatValidation:
        erreurs_bloquantes = []
        warnings = []
        conseils = []
        
        # 1. Validations déterministes (rapides, sans LLM)
        for regle_code in self.REGLES_TRANSVERSALES:
            regle = ReglesTransversales.get(regle_code)
            resultat = regle.appliquer(document.variables)
            if resultat.statut == "BLOQUANT":
                erreurs_bloquantes.append(resultat)
            elif resultat.statut == "WARNING":
                warnings.append(resultat)
        
        # 2. Validations spécifiques au document-type
        regles_specifiques = ReglesSpecifiques.get(document.type)
        for regle in regles_specifiques:
            resultat = await regle.appliquer(document)
            ...
        
        # 3. Validation LLM pour zones grises (si nécessaire)
        if document.type in ["DAO_TRAVAUX", "DP_PI"] and len(warnings) > 0:
            llm_check = await self._llm_review(document)
            ...
        
        return ResultatValidation(
            statut="OK" if not erreurs_bloquantes else "ECHEC",
            erreurs_bloquantes=erreurs_bloquantes,
            warnings=warnings,
            conseils=conseils,
        )
```

### 2.5 Workflow & Suivi

#### `AgentSuivi_Procedure`

**Mission** : pilote l'avancement des marchés dans leur workflow.

```python
class AgentSuiviProcedure:
    async def avancer_etape(
        self, 
        marche: Marche, 
        action: str, 
        payload: dict
    ) -> Marche:
        etape_actuelle = marche.phase_actuelle
        transition = WorkflowTransitions.get(
            from_=etape_actuelle, 
            action=action,
            type_procedure=marche.mode_passation
        )
        
        if not transition:
            raise InvalidTransition(...)
        
        # Vérifier les pré-conditions
        if not await transition.precondition(marche):
            raise PreconditionFailed(...)
        
        # Exécuter les actions associées (génération doc, notification, etc.)
        for action in transition.actions:
            await action.execute(marche, payload)
        
        # Mettre à jour la phase
        marche.phase_actuelle = transition.to
        marche.avancement_pct = self._calculer_avancement(marche)
        
        # Démarrer les timers le cas échéant (J+3, J+5)
        for timer in transition.timers:
            await self.delai_vigilant.demarrer_timer(marche, timer)
        
        await marches_repo.save(marche)
        return marche
```

#### `AgentDelai_Vigilant`

**Mission** : surveiller en continu les échéances et alerter la PRMP avant dépassement.

**Mode** : Celery beat (tâche planifiée toutes les heures).

```python
@celery_app.task
def task_delai_vigilant_horaire():
    """Tâche planifiée toutes les heures."""
    now = datetime.utcnow()
    
    # 1. Marchés avec date_limite_remise_offres approchant
    marches_offres = repo.find_marches_avec_offres_imminentes(now)
    for marche in marches_offres:
        delta = marche.date_limite_remise_offres - now
        if delta < timedelta(days=7) and not marche.alerte_J7_envoyee:
            envoyer_alerte(marche, "J-7 avant remise des offres")
        if delta < timedelta(days=1) and not marche.alerte_J1_envoyee:
            envoyer_alerte(marche, "J-1 avant remise des offres")
    
    # 2. Pièces administratives à recevoir (J+3 art. 73)
    attributions = repo.find_attributions_pieces_attendues(now)
    for attribution in attributions:
        if attribution.date_limite_pieces < now and not attribution.pieces_ok:
            envoyer_alerte_critique(
                attribution.marche, 
                "Pièces non reçues - délai dépassé"
            )
    
    # 3. Recours à décider (3 profils différents)
    recours_pendings = repo.find_recours_pending_decision()
    for recours in recours_pendings:
        if recours.date_limite_decision_prmp < now:
            envoyer_alerte_critique(
                recours.marche, 
                "Décision PRMP recours en retard"
            )
```

### 2.6 Transversaux

#### `AgentRecherche_Corpus` (RAG)

**Mission** : interroger le corpus de connaissance vectorisé pour répondre aux questions.

**Architecture** : recherche hybride (vectorielle + full-text) avec re-ranking.

```python
class AgentRechercheCorpus:
    async def chercher(
        self, 
        query: str, 
        top_k: int = 5,
        filtres: dict = None
    ) -> list[Document]:
        # 1. Embedder la query
        query_embedding = await self.embedder.embed(query)
        
        # 2. Recherche vectorielle (pgvector)
        resultats_vectoriels = await self.repo.search_similar(
            embedding=query_embedding,
            limit=top_k * 3,
            filtres=filtres,
        )
        
        # 3. Recherche full-text (Postgres FTS)
        resultats_textuels = await self.repo.search_fulltext(
            query=query,
            limit=top_k * 3,
            filtres=filtres,
        )
        
        # 4. Fusion + re-ranking (RRF)
        candidats = self._reciprocal_rank_fusion(
            resultats_vectoriels, resultats_textuels
        )
        
        # 5. Re-ranking LLM (top 10 → top 5)
        top_candidats = candidats[:10]
        re_ranked = await self._llm_rerank(query, top_candidats)
        
        return re_ranked[:top_k]
```

#### `AgentAssistant_Conversationnel` (le copilote M10)

**Mission** : conversation libre avec la PRMP, en s'appuyant sur le RAG.

**Modèle** : Claude Sonnet 4 (pour la qualité de raisonnement)

```python
class AgentAssistantConversationnel:
    async def chat_stream(
        self,
        user: PRMPUser,
        conversation_id: UUID,
        nouveau_message: str,
        contexte: dict,  # marche actif, document ouvert, etc.
    ) -> AsyncIterator[str]:
        
        # 1. Charger l'historique
        messages_passes = await repo.get_messages(conversation_id)
        
        # 2. Recherche corpus (RAG) en amont
        sources_pertinentes = await self.recherche_corpus.chercher(
            query=nouveau_message,
            top_k=5,
            filtres={"types_pertinents": self._inferer_filtres(contexte)},
        )
        
        # 3. Construction du prompt système avec contexte
        system_prompt = self._build_system_prompt(
            user=user,
            contexte=contexte,
            sources=sources_pertinentes,
        )
        
        # 4. Streaming Claude
        async for chunk in self.claude.stream(
            model="claude-sonnet-4",
            system=system_prompt,
            messages=messages_passes + [{"role": "user", "content": nouveau_message}],
            max_tokens=2000,
            tools=self._tools(),  # Outils mis à disposition de l'assistant
        ):
            yield chunk
        
        # 5. Sauvegarder le message + sources
        await repo.save_message(...)
```

**Prompt système (extrait)** :
```
Tu es l'assistant IA de PRMPpro, le copilote de la PRMP béninoise. 
Tu es expert de la commande publique au Bénin (loi n°2020-26 du 29 septembre 2020).

L'utilisatrice est : {user.nom} {user.prenom}, PRMP de {ac.nom}.
Elle est actuellement sur : {contexte.page_courante}.
{si marche_actif: "Elle travaille sur le marché : ..."}

CES SOURCES SONT PERTINENTES POUR SA QUESTION :
{sources_pertinentes}

RÈGLES STRICTES :
1. Réponds uniquement sur la commande publique au Bénin
2. Cite TOUJOURS tes sources (article de loi, manuel ARMP, fiche métier)
3. Si tu ne sais pas, dis-le clairement
4. Ne jamais inventer un article ou une règle
5. Pour les calculs critiques (garantie, OAB), utilise les outils dédiés
6. Tu ne décides jamais à la place de la PRMP - tu informes et conseilles
7. Tu communiques en français clair, sans jargon technique
```

---

## 3. Le système RAG (Retrieval-Augmented Generation)

### 3.1 Architecture du RAG

```
┌────────────────────────────────────────────────────────────┐
│  CORPUS DE CONNAISSANCE                                    │
│                                                            │
│  ┌──────────────────┐  ┌──────────────────┐              │
│  │ Fiches métier    │  │ Spécifications   │              │
│  │ (~20 procédures) │  │ documents-types  │              │
│  └──────────────────┘  └──────────────────┘              │
│                                                            │
│  ┌──────────────────┐  ┌──────────────────┐              │
│  │ Règles juridiques│  │ Manuels ARMP     │              │
│  │ (27 transverses) │  │ + check-lists    │              │
│  └──────────────────┘  └──────────────────┘              │
│                                                            │
│  ┌──────────────────┐  ┌──────────────────┐              │
│  │ Loi 2020-26      │  │ Décrets          │              │
│  │ + UEMOA          │  │ (600/602/605)    │              │
│  └──────────────────┘  └──────────────────┘              │
│                                                            │
└────────────────────────────────────────────────────────────┘
                         │
                         ▼
        ┌─────────────────────────────────┐
        │    INGESTION & CHUNKING         │
        │  - Découpage par section        │
        │  - 500-1000 tokens / chunk      │
        │  - Overlap 100 tokens           │
        └─────────────────────────────────┘
                         │
                         ▼
        ┌─────────────────────────────────┐
        │    EMBEDDING (Voyage AI ou      │
        │     Anthropic future endpoint)  │
        │  Modèle : voyage-large-2 (1536d)│
        └─────────────────────────────────┘
                         │
                         ▼
        ┌─────────────────────────────────┐
        │  STOCKAGE pgvector              │
        │  + index full-text PG (FTS)     │
        └─────────────────────────────────┘
                         │
                         ▼ (au runtime)
        ┌─────────────────────────────────┐
        │  REQUÊTE HYBRIDE                │
        │  (vectorielle + textuelle)      │
        │  + Re-ranking LLM               │
        └─────────────────────────────────┘
                         │
                         ▼
                  Top 5 sources
```

### 3.2 Stratégie de chunking

Différente selon le type de document :

| Type | Stratégie de chunking |
|---|---|
| **Fiche métier** (Markdown) | Par section H2 (typiquement 500-1500 tokens) |
| **Spécification document-type** (Markdown) | Par section H2 ou par footnote groupée |
| **Loi 2020-26** | Par article (très naturel) |
| **Manuel ARMP** | Par sous-section (titre niveau 3) |
| **Check-list** | Par item de check-list (chunk court) |

### 3.3 Métadonnées attachées à chaque chunk

```python
class ChunkMetadata(BaseModel):
    type_corpus: str  # 'fiche_procedure' | 'specification' | 'regle' | 'loi' | etc.
    source: str       # 'fiche-1-aoo-travaux.md'
    section: str      # 'I.2 Délais légaux'
    
    # Filtres recherche
    natures_marche: list[str]    # ['TRAVAUX', 'FOURNITURES', ...]
    procedures: list[str]        # ['AOO', 'DRP', ...]
    articles_lois: list[str]     # ['Art. 68', 'Art. 73', ...]
    
    # Hiérarchie
    parent_doc: str
    chunk_index: int
    total_chunks: int
```

Cela permet des **filtres puissants** au moment de la recherche :

```python
# Question : "Quel délai pour les pièces ?"
# Filtre : articles_lois CONTAINS 'Art. 73' → réponse précise
```

### 3.4 Réindexation

- **Réindexation incrémentale** : à chaque modification d'un document du corpus, re-embedding + update du chunk concerné
- **Réindexation full** : trimestrielle, pour bénéficier des améliorations de modèles d'embeddings

---

## 4. Orchestration des agents

### 4.1 Le `Orchestrateur` central

```python
class Orchestrateur:
    """Pilote l'exécution des agents pour une tâche métier."""
    
    def __init__(self):
        self.agents = self._charger_tous_les_agents()
    
    async def executer(
        self, 
        tache: TacheMetier, 
        contexte: dict
    ) -> ResultatTache:
        
        # 1. Identifier les agents nécessaires
        plan = self._planifier(tache)
        
        # 2. Exécuter selon le plan (séquentiel, parallèle, ou conditionnel)
        for etape in plan.etapes:
            if etape.type == "AGENT_CALL":
                resultat = await self._call_agent(etape.agent, etape.input)
            elif etape.type == "PARALLEL":
                resultats = await asyncio.gather(*[
                    self._call_agent(a, i) for a, i in etape.calls
                ])
            elif etape.type == "CONDITIONAL":
                if etape.condition(contexte):
                    resultat = await self._call_agent(etape.agent_if_true, ...)
                else:
                    resultat = await self._call_agent(etape.agent_if_false, ...)
            
            # Stocker le résultat dans le contexte
            contexte[etape.output_key] = resultat
        
        return ResultatTache(succes=True, contexte=contexte)
```

### 4.2 Exemple de plan pour "Générer DAO Travaux"

```python
plan = Plan(
    etapes=[
        Etape(
            type="AGENT_CALL",
            agent="ExtracteurTDR_Travaux",
            input={"fichier_path": ...},
            output_key="extraction_tdr",
        ),
        Etape(
            type="AGENT_CALL",
            agent="JuristeConformite",
            input={"variables": ..., "document_type": "DAO_TRAVAUX"},
            output_key="validation",
        ),
        Etape(
            type="CONDITIONAL",
            condition=lambda ctx: not ctx["validation"].erreurs_bloquantes,
            agent_if_true="RedacteurDAOTravaux",
            agent_if_false="GestionEchecValidation",
        ),
    ]
)
```

---

## 5. Fichiers de configuration des agents

### 5.1 Structure

```
backend/app/domain/agents/
├── orchestrateur.py
├── _base_agent.py           # Classe abstraite
├── extracteurs/
│   ├── ptab.py
│   ├── tdr_travaux.py
│   ├── tdr_services.py
│   ├── tdr_fournitures.py
│   ├── tdr_pi.py
│   └── proposition_pdf.py
├── redacteurs/
│   ├── _base_redacteur.py
│   ├── dao_travaux.py        # Référence T
│   ├── dao_services.py       # Référence S
│   ├── dao_fournitures.py    # Référence F
│   ├── prequalification.py
│   ├── preselection_pi.py
│   ├── dp_pi.py              # Référence PI
│   ├── drp_pi.py             # Hérite dp_pi
│   ├── drp_travaux.py        # Hérite dao_travaux
│   ├── drp_fs.py             # Polymorphe F/S
│   ├── dc_fs.py              # Hérite drp_fs
│   ├── dc_travaux.py         # Hérite drp_travaux
│   ├── avis_general.py
│   ├── pv_ouverture.py
│   └── fiche_retrait.py
├── evaluateurs/
│   ├── pi.py                 # Doc 12
│   ├── tfs.py                # Doc 13
│   └── pre_notation.py
├── analystes/
│   ├── oab.py
│   ├── juriste_conformite.py
│   ├── validateur_ppm.py
│   └── validateur_coherence_documents.py
├── workflow/
│   ├── suivi_procedure.py
│   ├── suivi_execution.py
│   └── delai_vigilant.py
└── transversaux/
    ├── archiviste.py
    ├── recherche_corpus.py
    └── assistant_conversationnel.py
```

### 5.2 Prompts versionnés

Les **prompts système** sont stockés dans des fichiers `.md` ou `.txt` séparés du code, pour faciliter l'itération :

```
backend/app/domain/agents/prompts/
├── extracteur_ptab.md
├── extracteur_tdr_travaux.md
├── redacteur_dao_travaux.md
├── evaluateur_pi.md
├── assistant_conversationnel.md
└── ...
```

Chaque prompt suit la structure :

```markdown
# Agent: [Nom]
# Version: 1.0.0
# Modèle cible: claude-sonnet-4

## Mission

[Description en 2-3 phrases]

## Inputs attendus

[Format Pydantic]

## Outputs attendus

[Format Pydantic]

## Prompt système

[Texte du prompt]

## Exemples (few-shot)

[Exemples d'inputs/outputs]

## Tests d'évaluation

[Liste des cas à tester]
```

---

## 6. Tests des agents

### 6.1 Stratégie de tests

| Niveau | Outil | Objectif |
|---|---|---|
| **Unit tests** | pytest + mocks | Logique de chaque agent isolément |
| **Tests d'intégration** | pytest + Anthropic SDK réel | Vérifier les appels LLM |
| **Tests métier (golden files)** | pytest + fixtures DOCX | Comparaison output vs attendu |
| **Tests de régression** | CI sur chaque PR | S'assurer qu'aucun changement ne casse les agents |
| **Évaluations qualitatives** | Manuel + scoring | Notes de qualité des réponses (NPS-like) |

### 6.2 Golden files

Pour les agents rédacteurs, on conserve des **DOCX de référence** générés à partir de cas connus :

```
tests/golden/
├── dao_travaux/
│   ├── cas_01_aoo_simple.input.json
│   ├── cas_01_aoo_simple.expected.docx
│   ├── cas_02_aop_alloti.input.json
│   ├── cas_02_aop_alloti.expected.docx
│   └── ...
├── dp_pi/
│   ├── cas_01_sfqc_forfaitaire.input.json
│   ├── cas_01_sfqc_forfaitaire.expected.docx
│   └── ...
└── ...
```

Sur chaque PR, le CI compare la sortie générée vs le golden file (avec tolérance pour les éléments variables comme dates).

---

## 7. Coûts LLM estimés

### 7.1 Coût par appel typique

| Agent | Modèle | Tokens input moyens | Tokens output | Coût/appel |
|---|---|---|---|---|
| ExtracteurPTAB | Sonnet 4 | 8k | 2k | ~0,06 USD |
| ExtracteurTDR | Sonnet 4 | 6k | 2k | ~0,05 USD |
| RedacteurDAOTravaux | Sonnet 4 | 15k | 5k | ~0,15 USD |
| RedacteurDPPi | Sonnet 4 | 18k | 6k | ~0,18 USD |
| EvaluateurPI | Sonnet 4 | 25k | 8k | ~0,25 USD |
| EvaluateurTFS | Sonnet 4 | 20k | 6k | ~0,20 USD |
| AnalysteOAB | Pas de LLM | 0 | 0 | 0 |
| JuristeConformite | Sonnet 4 (partiel) | 5k | 1k | ~0,02 USD |
| AssistantConversationnel | Sonnet 4 | 10k | 1.5k | ~0,07 USD/échange |
| RechercheCorpus | Embedding seul | 100 | - | ~0,001 USD |

### 7.2 Coût total par marché complet

Pour un marché AOO Travaux du début à la fin :

| Étape | Coût |
|---|---|
| Création + extraction TDR | 0,05 USD |
| Génération DAO | 0,15 USD |
| Validations (juriste) | 0,02 USD |
| PV ouverture | 0,03 USD |
| Évaluation T/F/S | 0,20 USD |
| Génération PV attribution | 0,03 USD |
| Assistant (~10 échanges) | 0,70 USD |
| **Total** | **~1,18 USD / marché** |

### 7.3 Coût annuel projeté

| Année | AC | Marchés | Coût LLM |
|---|---|---|---|
| Year 1 | 10 | 300 | ~360 USD |
| Year 3 | 80 | 4 000 | ~5 000 USD |
| Year 5 | 220 | 11 000 | ~13 500 USD |

**Avec optimisations** (prompt caching Anthropic = -75 % sur les inputs cachés, modèle Haiku quand possible) : on peut diviser **par 2 à 3** ces coûts.

---

## 8. Évolution des agents

### 8.1 Versioning

Chaque agent est **versionné** :

```python
class AgentRedacteurDAOTravaux:
    VERSION = "2.1.0"
    PROMPT_VERSION = "1.5.0"
```

Quand on modifie un prompt critique, on **bump la version** et on **conserve l'ancien prompt** pour tester la régression.

### 8.2 A/B testing (V1.5+)

Permettre de tester deux versions d'un agent en parallèle sur 5 % du trafic, comparer les métriques de qualité.

### 8.3 Feedback loop

Chaque génération de document peut être **notée** par la PRMP (1-5 étoiles + commentaire). Ces feedbacks alimentent l'amélioration continue.

---

## 9. Architecture évolutive

### 9.1 Possibilité de switch de modèle

L'architecture abstrait les modèles LLM :

```python
class LLMProvider(Protocol):
    async def generate(self, ...) -> str: ...
    async def stream(self, ...) -> AsyncIterator[str]: ...

class AnthropicProvider(LLMProvider):
    """Implémentation Anthropic Claude."""
    ...

class MistralProvider(LLMProvider):
    """Future implémentation Mistral (failover)."""
    ...
```

En cas d'indisponibilité Anthropic, on peut basculer sur Mistral, Gemini, ou un modèle local. Tous les agents utilisent l'abstraction `LLMProvider`.

### 9.2 Modèles locaux pour les tâches simples (V2+)

Certaines tâches simples (classification, extraction structurée) peuvent à terme être déléguées à des **modèles locaux** (Mistral 7B, Llama 3 8B) pour réduire les coûts et la latence. Architecture compatible.

---

## 10. Synthèse — checklist d'implémentation

### 10.1 Pour chaque agent à implémenter

- [ ] Définir Pydantic input/output
- [ ] Rédiger le prompt système versionné dans `prompts/`
- [ ] Implémenter la classe Python avec `_base_agent.py`
- [ ] Définir les outils (tools) si applicable
- [ ] Tests unitaires (mocks)
- [ ] Tests d'intégration (LLM réel)
- [ ] Golden file (si rédacteur)
- [ ] Documentation `.md` à côté du code
- [ ] Métriques de coût (logs)
- [ ] Validation manuelle sur cas réels

### 10.2 Ordre d'implémentation recommandé

Voir `07-planning-detaille.md` pour la planification précise. Ordre de priorité :

1. **`AgentRecherche_Corpus`** (RAG) : prérequis de tout
2. **`AgentExtracteurPTAB`** : permet le M01 PPM
3. **`AgentValidateur_PPM`** + **`AgentJuriste_Conformite`** : conformité M02
4. **`AgentRedacteur_DAO_Travaux`** : référence T (sprint majeur)
5. **`AgentRedacteur_DAO_Services`** + **`AgentRedacteur_DAO_Fournitures`** (parallèle)
6. **`AgentRedacteur_DRP_Travaux`** + **`AgentRedacteur_DRP_FS`** (héritages rapides)
7. **`AgentRedacteur_DC_Travaux`** + **`AgentRedacteur_DC_FS`** (très rapides)
8. **`AgentRedacteur_DP_PI`** : référence PI (sprint majeur)
9. **`AgentRedacteur_DRP_PI`** (héritage rapide)
10. **`AgentEvaluateur_TFS`** + **`AgentEvaluateur_PI`** : valeur IA maximale
11. **`AgentAssistant_Conversationnel`** : copilote final
12. Reste des agents transversaux

---

*Fin du document Architecture des Agents IA. Suite : `07-planning-detaille.md` pour le planning sprint par sprint.*
