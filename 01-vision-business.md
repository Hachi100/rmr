# 01 — Vision Business PRMPpro

> **Le POURQUOI du projet** : marché, douleur, solution, modèle économique.

---

## 1. Vision en une phrase

> *PRMPpro est le copilote IA de la PRMP béninoise : un SaaS qui automatise, sécurise et fluidifie le cycle complet de la commande publique, du PTAB au contrat exécuté.*

---

## 2. Le problème : la commande publique au Bénin aujourd'hui

### 2.1 Cadre réglementaire post-2020

Le Bénin a profondément réformé sa commande publique avec la **loi n°2020-26 du 29 septembre 2020** et ses décrets d'application (n°2020-600/602/605). Ce cadre :

- Renforce les exigences de **transparence et traçabilité**
- Multiplie les **contrôles a priori** (CCMP, DDCMP, DNCMP selon seuils)
- Impose des **délais procéduraux stricts** (publication UEMOA 12j, recours 5/3/2j, pièces 3j, etc.)
- Introduit **14 documents-types ARMP officiels** complexes
- Définit **20 procédures distinctes** (T/F/S + PI) avec règles spécifiques

### 2.2 La douleur de la PRMP — observations terrain

La **Personne Responsable des Marchés Publics** est le pivot opérationnel de chaque AC. Au quotidien :

| Douleur | Manifestation concrète |
|---|---|
| **Surcharge documentaire** | 1 marché = 5 à 50 documents à produire selon procédure |
| **Risque juridique permanent** | Annulation/recours = retard projet + responsabilité personnelle PRMP |
| **Complexité procédurale** | Seuils, délais, conditions d'éligibilité, calculs de garanties... |
| **Outils inexistants ou inadaptés** | Templates Word génériques, calculs manuels Excel, archivage chaotique |
| **Connaissance dispersée** | Loi 2020-26 + décrets + manuels ARMP + circulaires + jurisprudence |
| **Pas de mémoire institutionnelle** | Chaque marché redémarre de zéro |
| **Solitude métier** | Une PRMP, peu de pairs, peu de formation continue |

### 2.3 Conséquences chiffrables

- **Délais effectifs 2-3x plus longs** que les délais réglementaires théoriques
- **30-40 % de marchés annulés** ou suspendus par recours selon ARMP (sources ARMP 2024)
- **Coûts cachés énormes** pour l'État : retards d'exécution, surcoûts contentieux, prestations non délivrées
- **Frustration croissante** des PRMP, démissions et turnover

### 2.4 La PRMP est mûre pour l'IA

Trois facteurs convergent :

1. **Adoption massive de Claude/ChatGPT** chez les cadres ouest-africains depuis 2024
2. **Maturité de la régulation** : les règles sont **codifiées et stables** depuis 2023 → l'IA peut être entraînée dessus avec haute fiabilité
3. **SIGMaP en place** : la plateforme étatique existe → données structurées disponibles

**Le moment est propice.** Pas trop tôt (pas de cadre stable avant 2023), pas trop tard (la concurrence n'est pas encore là).

---

## 3. Le marché

### 3.1 Cible primaire : les 274+ Autorités Contractantes du Bénin

D'après les données ARMP et SIGMaP :

| Segment | Nombre estimé | Volume marchés/an | Budget moyen marchés |
|---|---|---|---|
| **Ministères et services centraux** | ~30 | 50-200 marchés | 5-50 milliards FCFA |
| **Établissements publics et offices** | ~80 | 20-80 marchés | 500M-5 milliards FCFA |
| **Collectivités territoriales (mairies)** | ~77 | 10-50 marchés | 100M-1 milliard FCFA |
| **Hôpitaux et structures sanitaires** | ~40 | 30-100 marchés | 200M-2 milliards FCFA |
| **Sociétés et offices d'État** | ~50 | 20-100 marchés | 500M-10 milliards FCFA |
| **Total AC actives** | **~277** | **~10 000 marchés/an** | **~500 milliards FCFA/an** |

### 3.2 Marché adressable (TAM/SAM/SOM)

```
TAM (Total Addressable Market)
└── 277 AC Bénin × 12 mois × 250 000 FCFA (Premium) = 831 M FCFA/an (~1,3 M€/an)
    └── + UEMOA (8 pays similaires) si expansion = ~6,7 milliards FCFA/an

SAM (Serviceable Addressable Market) — sur 5 ans
└── 60 % d'AC adressables réellement (numérisation, langue, accès) 
    × 130 000 FCFA prix moyen pondéré 
    × 277 AC = 21,6 M FCFA/mois = 259 M FCFA/an (~395 k€/an)

SOM (Serviceable Obtainable Market) — Year 1, Year 3
└── Year 1 : 10 AC pilotes × 95 000 FCFA × 12 = 11,4 M FCFA (~17 k€)
└── Year 3 : 80 AC × 130 000 FCFA × 12 = 124,8 M FCFA (~190 k€)
```

### 3.3 Cible secondaire : les cabinets de conseil et bureaux d'études

Acteurs **indirectement bénéficiaires** :

- **Cabinets PRMP externalisés** (BBET, GBC Consulting, etc.) : 30-50 entités
- **Cabinets d'audit ARMP-agréés** : 15-20 entités  
- **Bureaux d'études** soumissionnant aux marchés : 200+ entités

Pour ces acteurs, PRMPpro peut devenir un **outil de productivité** quand ils accompagnent les AC.

### 3.4 Cible tertiaire : les bailleurs de fonds (PTF)

- Banque Mondiale, BAD, AFD, UE, ONUDI, BID, BOAD
- Ils financent ~40 % des marchés publics du Bénin
- Intérêt fort pour la **traçabilité et le reporting**

**Opportunité** : signer des partenariats institutionnels (1-2 PTF) pour qu'ils financent l'usage par leurs AC bénéficiaires. Levier x10 sur la diffusion.

---

## 4. La concurrence

### 4.1 Étude concurrence menée en mars 2026 — résumé

#### Concurrents directs (SaaS marchés publics Bénin/UEMOA)

**ZÉRO concurrent IA-natif local identifié** au Bénin en avril 2026.

#### Concurrents adjacents

| Acteur | Type | Force | Faiblesse |
|---|---|---|---|
| **SIGMaP** (étatique) | Portail obligatoire | Centralisation, gratuité | Pas d'IA, pas d'assistance, complexité |
| **Excel + Word + Drive** | Outils génériques | Familiers, gratuits | Pas de logique métier, erreurs fréquentes |
| **Cabinets PRMP externalisés** | Service humain | Expertise, accompagnement | Coûteux, dépendance, capacité limitée |
| **SaaS internationaux** (Maximo, Coupa) | Logiciels génériques | Maturité fonctionnelle | Pas adaptés au cadre béninois, prix prohibitifs |
| **Solutions ad-hoc internes** | Développements maison | Sur-mesure | Coût exorbitant, maintenance impossible |

#### Concurrents indirects sur le segment IA

- **Claude.ai / ChatGPT** : utilisés à la marge par certaines PRMP techniques
  - **Force** : intelligence générale
  - **Faiblesse** : pas de connaissance ciblée, pas de templates, pas d'archivage, pas de workflow

### 4.2 Avantages compétitifs durables (moats) de PRMPpro

| Moat | Description | Renforcement |
|---|---|---|
| **Corpus métier complet** | 20 fiches procédure + 13 spécifications documents-types + 27 règles juridiques | Investissement déjà fait (avril 2026) — réutilisable |
| **Bibliothèque de footnotes** | 580+ règles métier cristallisées et classées | Difficile à reproduire pour un concurrent |
| **Architecture polymorphique** | DocumentPolymorphicEngine + 31 agents IA | Investissement R&D conséquent |
| **Connaissance terrain Bénin** | Compréhension des subtilités locales (CCMP, DDCMP, MPME 2020-03) | Touré est béninois, présent sur place |
| **Effet réseau** | Plus d'AC utilisatrices = + de feedback = + de précision = + d'attractivité | À construire à partir de Year 1 |
| **Lock-in archivage** | Une fois le passé archivé dans PRMPpro, difficile de partir | À construire avec module archivage |

### 4.3 Risque concurrentiel

**Probabilité élevée à 18-24 mois** : un acteur installé (SIGMaP, cabinet PRMP, éditeur français) lance une offre concurrente IA. **D'où l'urgence du time-to-market** : les **12 mois prévus** sont une fenêtre stratégique.

---

## 5. La proposition de valeur

### 5.1 Pour la PRMP (utilisatrice principale)

> *« Avec PRMPpro, je passe 80 % moins de temps à produire mes documents, je dors mieux car je sais que tout est conforme, et j'ai un copilote disponible 24/7. »*

| Bénéfice | Quantification |
|---|---|
| **Gain de temps** | 70-90 % de réduction sur la rédaction documentaire |
| **Sécurité juridique** | -90 % de risque de non-conformité grâce aux 580+ règles encodées |
| **Mémoire institutionnelle** | Archivage permanent, recherche instantanée |
| **Confiance et autonomie** | Assistant IA répond aux questions techniques 24/7 |
| **Tableau de bord** | Visibilité instantanée sur tous les marchés en cours |

### 5.2 Pour l'Autorité Contractante (cliente)

| Bénéfice | Impact |
|---|---|
| **Réduction des recours** | -50 % de recours grâce aux contrôles automatiques (estimation) |
| **Délais respectés** | Workflows automatisés rappellent les échéances |
| **Coût total réduit** | Moins de prestations externes (cabinets PRMP) |
| **Conformité audit** | Référentiel d'audit ARMP intégré, AC prête pour les contrôles |

### 5.3 Pour l'État du Bénin (impact sociétal)

| Bénéfice | Mécanisme |
|---|---|
| **Marchés publics plus efficaces** | Moins de délais → projets exécutés plus vite |
| **Anti-corruption** | Traçabilité complète → décisions auditables |
| **Renforcement institutionnel** | Compétence PRMP standardisée à l'échelle nationale |
| **Visibilité internationale** | Bénin pionnier UEMOA en e-procurement IA |

### 5.4 Pour les bailleurs de fonds

- **Reporting facilité** sur les marchés financés
- **Transparence renforcée** (lutte contre la corruption)
- **Standards internationaux** appliqués localement

---

## 6. Le modèle économique

### 6.1 Tarification — 3 tiers

#### Tier Starter — 35 000 FCFA HT/mois

**Cible** : petites AC (< 10 marchés/an), mairies de petites communes, petits offices

**Inclus** :
- 5 utilisateurs max
- Génération DAO/DRP/DC + PV
- 50 marchés/an max
- Archivage 2 ans
- Assistant IA basique
- Support email (48h)

#### Tier Standard — 95 000 FCFA HT/mois

**Cible** : AC moyennes (10-50 marchés/an), mairies grandes villes, ministères techniques, hôpitaux

**Inclus** :
- 15 utilisateurs max
- Tout Starter +
- Pack PI complet (Présélection, DP, DRP-PI)
- Rapports d'évaluation T/F/S + PI
- 200 marchés/an max
- Archivage 5 ans
- Assistant IA avancé (mémoire conversationnelle)
- Support prioritaire (24h)
- Formations utilisateurs (2/an)

#### Tier Premium — 250 000 FCFA HT/mois

**Cible** : grands ministères, sociétés d'État, projets PTF importants

**Inclus** :
- Utilisateurs illimités
- Tout Standard +
- Multi-AC (groupes, holdings publics)
- API d'intégration (SIGMaP, comptabilité, ERP)
- Marchés illimités
- Archivage 10 ans + export annuel
- SLA 99,5 % avec compensation
- Support dédié (4h)
- Formations sur site (4/an)
- White-labeling possible (logo AC)

#### Add-ons

- **Module SIGMaP+** : intégration bidirectionnelle = +30 % sur Premium
- **Audit IA assisté** : préparation contrôle ARMP = 500 k FCFA/audit
- **Migration corpus historique** : import des 5 dernières années = 1 M FCFA forfait

### 6.2 Projection financière 5 ans

| Année | AC actives | ARR mensuel moyen | ARR annuel | Coûts | Marge |
|---|---|---|---|---|---|
| **Year 1** (Apr 26 - Mar 27) | 10 | 95 000 FCFA | 11,4 M FCFA | 5 M FCFA | 6,4 M FCFA |
| **Year 2** | 35 | 110 000 FCFA | 46,2 M FCFA | 18 M FCFA | 28,2 M FCFA |
| **Year 3** | 80 | 130 000 FCFA | 124,8 M FCFA | 45 M FCFA | 79,8 M FCFA |
| **Year 4** | 150 | 145 000 FCFA | 261 M FCFA | 95 M FCFA | 166 M FCFA |
| **Year 5** | 220 | 160 000 FCFA | 422,4 M FCFA | 160 M FCFA | 262 M FCFA |

**Year 5 : 422 M FCFA ARR (~640 k€/an)** — base solide pour expansion UEMOA.

### 6.3 Hypothèses — base business plan mars 2026

- **Conversion essai → payant** : 25 % (très conservateur, marché captif)
- **Churn annuel** : 8 % (hors changement de PRMP)
- **Upsell Starter→Standard** : 15 %/an
- **Upsell Standard→Premium** : 8 %/an
- **CAC (Customer Acquisition Cost)** : 250 000 FCFA → LTV/CAC = ~10x (excellent)
- **NRR (Net Revenue Retention)** : 110-115 %

### 6.4 Coûts opérationnels prévisionnels (Year 1)

| Poste | Mensuel | Annuel |
|---|---|---|
| Fondateur (Touré, salaire minimal) | 250 000 FCFA | 3 M FCFA |
| Hébergement (Supabase + Vercel) | 50 000 FCFA | 600 k FCFA |
| API Anthropic (Claude Sonnet 4) | 100 000 FCFA | 1,2 M FCFA |
| Outils (GitHub, Linear, Sentry, etc.) | 30 000 FCFA | 360 k FCFA |
| Marketing (digital, événementiel) | 50 000 FCFA | 600 k FCFA |
| Comptabilité, juridique, divers | 20 000 FCFA | 240 k FCFA |
| **Total Year 1** | **500 k FCFA** | **6 M FCFA** |

### 6.5 Plan de financement initial

| Source | Montant | Modalité |
|---|---|---|
| Bootstrap fondateur | 5 M FCFA | Apport personnel |
| **À solliciter** | | |
| Subvention innovation (ABE, FNDA) | 10-20 M FCFA | Dossier Q3 2026 |
| Pré-vente AC pilotes | 5-10 M FCFA | Contrats annuels payés d'avance |
| Concours startup (Orange, MTN, Africa50) | 5-15 M FCFA | Si lauréat |
| Investisseurs anges UEMOA | 30-50 M FCFA | Year 2 si traction |

**Stratégie privilégiée Year 1** : bootstrap + pré-ventes + 1 subvention. Pas de levée prématurée.

---

## 7. Stratégie go-to-market

### 7.1 Phase 1 : Pilotes (Mois 1-12)

**Objectif** : 10 AC payantes en fin Year 1 — valider product-market fit.

**Tactiques** :
- **2 AC pilotes "amies"** identifiées dès Mois 1-2 (réseau personnel Touré) — gratuit pendant 6 mois, contrat à 50% à partir M7
- **Démos institutionnelles** : ARMP, AB-PRMP (Association des PRMP du Bénin), DGML
- **Contenu de référence** : blog technique sur la commande publique au Bénin (SEO long-terme)
- **Évènements** : Salon de l'Administration, Journées ARMP

### 7.2 Phase 2 : Croissance (Year 2-3)

**Objectif** : 80 AC, début expansion UEMOA.

**Tactiques** :
- **Programme "PRMP Champions"** : ambassadeurs récompensés
- **Partenariat ARMP** : recommandation officielle, intégration SIGMaP
- **Premier hire commercial** mi-Year 2
- **Démarrage UEMOA** : 1-2 pays (Côte d'Ivoire, Sénégal) avec adaptations légales

### 7.3 Phase 3 : Domination (Year 4-5)

**Objectif** : 220 AC, leader UEMOA, levée Series A.

**Tactiques** :
- **Couverture totale Bénin** (220+ AC sur 277)
- **5 pays UEMOA** actifs
- **Partenariats PTF** : Banque Mondiale, BAD intègrent PRMPpro dans les conditions de financement
- **Levée Series A** : 500-800 M FCFA pour M&A et accélération

---

## 8. Risques et mitigations

### 8.1 Risques produit

| Risque | Probabilité | Impact | Mitigation |
|---|---|---|---|
| Hallucinations IA sur règles métier | Moyenne | Critique | RAG strict + 27 règles validées + tests automatisés |
| Régulation change | Faible (cadre stable) | Élevé | Architecture modulaire, mise à jour rapide |
| Bugs de génération DOCX | Élevée (initial) | Élevé | Tests E2E sur 14 documents, golden files |
| Performance IA (latence) | Moyenne | Moyen | Cache intelligent, prompt engineering, modèles lourds en async |

### 8.2 Risques marché

| Risque | Probabilité | Impact | Mitigation |
|---|---|---|---|
| Adoption lente PRMP (résistance change) | **Élevée** | **Critique** | Pilotes "amis", gratuité 6 mois, onboarding lourd |
| Concurrence locale émerge | Moyenne | Élevé | Time-to-market rapide, moats (corpus, archivage) |
| SIGMaP devient concurrent | Faible | Critique | Partenariat avant que le risque émerge |
| Crise politique/économique Bénin | Faible-moyenne | Moyen | Diversification UEMOA dès Year 2 |

### 8.3 Risques techniques

| Risque | Probabilité | Impact | Mitigation |
|---|---|---|---|
| Fondateur burnout (solo 12 mois) | **Élevée** | **Critique** | Sprints courts, paliers de livraison, support psychologique pré-prévu |
| Dette technique cumulée | Élevée | Moyen | Tests dès Day 1, revues régulières, refacto continue |
| Dépendance Anthropic API | Moyenne | Moyen | Architecture abstraite (pourrait basculer Mistral, Gemini si besoin) |
| Sécurité (données AC sensibles) | Moyenne | **Critique** | Audit sécurité Q3, certifications (ISO 27001 Year 2) |

### 8.4 Risques organisationnels

| Risque | Probabilité | Impact | Mitigation |
|---|---|---|---|
| Solo dev → bus factor = 1 | **Très élevée** | **Critique** | Documentation exhaustive (ce package!), recrutement Year 2 |
| Pas de cofondateur business | Élevée | Moyen | Conseiller stratégique Year 1, cofondateur Year 2 |
| Trésorerie short Year 1 | Moyenne | Élevé | Pré-ventes + subvention obligatoires |

---

## 9. Indicateurs de succès (North Star Metrics)

### 9.1 Year 1 — Validation

- **NSM** : Nombre de marchés terminés via PRMPpro (cible : 100 fin Year 1)
- **Satisfaction PRMP** : NPS > 50
- **MRR** : 950 000 FCFA en M12

### 9.2 Year 3 — Croissance

- **NSM** : 5 000 marchés cumulés sur la plateforme
- **Couverture** : 30 % des AC actives du Bénin
- **MRR** : 10 M FCFA/mois

### 9.3 Year 5 — Domination

- **NSM** : 50 000 marchés cumulés
- **Couverture** : 80 % Bénin + présence UEMOA
- **ARR** : 422 M FCFA

---

## 10. Vision à 10 ans

### 10.1 PRMPpro devient le **système nerveux digital** de la commande publique en UEMOA

- **8 pays UEMOA** + Tchad, Madagascar, RDC = 13 pays actifs
- **5 000+ AC** clientes
- **300 000 marchés/an** transitent par la plateforme
- **2 milliards FCFA ARR** (~3 M€/an)

### 10.2 Extensions produit

- **Marketplace soumissionnaires** : annuaire vérifié, qualifications certifiées par PRMPpro
- **Indices et benchmarks** : open data anonymisé sur prix de marché par catégorie
- **Cabinet PRMP virtuel** : services humains augmentés IA pour AC sans PRMP
- **PRMPpro Government Edition** : pour ministères des finances UEMOA — dashboard national

### 10.3 Sortie possible

- **Acquisition stratégique** par un éditeur ERP africain (Sage, Octopus, Onepay) ou international
- **IPO BRVM** (Bourse Régionale UEMOA)
- **Maintien indépendant** avec dividendes stables

---

## 11. Pourquoi maintenant, pourquoi nous

### 11.1 Pourquoi maintenant

✅ Cadre réglementaire stabilisé (2020-2023)  
✅ Adoption IA mainstream (2024-2025)  
✅ Pas de concurrent IA-natif (avril 2026)  
✅ Maturité technique (Claude Sonnet 4 + RAG matures)  
✅ Capital humain disponible (devs Claude Code performants)  

### 11.2 Pourquoi PRMPpro / Touré

✅ **Connaissance domaine** : 6+ mois d'analyse documentaire, 20 fiches procédure, 13 spécifications documents-types  
✅ **Connaissance technique** : maîtrise Claude Code, Next.js, FastAPI  
✅ **Implantation locale** : Touré au Bénin, réseau PRMP, AC pilotes accessibles  
✅ **Vision long terme** : pas une opportunité, une mission  
✅ **Bootstrap discipliné** : pas de levée prématurée, ARR-first  

### 11.3 Le mantra

> *"Une PRMP en 2030 ne pourra plus imaginer travailler sans PRMPpro,*
> *comme un médecin ne peut plus imaginer travailler sans dossier médical numérique."*

---

*Fin du document Vision Business. Suite : `02-cahier-des-charges-fonctionnel.md` pour le QUOI fonctionnel détaillé.*
