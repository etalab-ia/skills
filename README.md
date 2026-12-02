# Skills État

Skills pour les assistants de code IA (Claude Code, OpenCode, Mistral Vibe) intégrant les standards du développement dans l'État français.

> **Deux niveaux de skills** :
> - [`skills/`](skills/) — skills **officielles**, portées par le département IAE de la DINUM, adossées à des standards de l'État (DSFR, RGAA, ANSSI, data.gouv.fr, La Suite).
> - [`skills/.experimental/`](skills/.experimental/) ⚠️ — skills **expérimentales**, non portées par la DINUM, consommant des outils tiers non audités. À utiliser avec précaution. Voir l'[avertissement](skills/.experimental/README.md).

## Skills officielles

| Skill | Description |
|-------|-------------|
| [**dsfr**](skills/dsfr/) | [Design System de l'État](https://www.systeme-de-design.gouv.fr/) en HTML et CSS (classes `fr-*`) : 51 composants, fondamentaux, modèles de pages et de formulaires, vérificateur — synchronisée depuis [numerique-gouv/dsfr-skill](https://github.com/numerique-gouv/dsfr-skill). ⚠️ Usage réservé aux sites de l'État |
| [**react-dsfr**](skills/react-dsfr/) | Interfaces React conformes au [Design System de l'État](https://www.systeme-de-design.gouv.fr/) avec `@codegouvfr/react-dsfr` |
| [**rgaa**](skills/rgaa/) | Auto-évaluation [RGAA 4.1.2](https://accessibilite.numerique.gouv.fr/) assistée par IA — 106 critères d’accessibilité numérique |
| [**lasuite-ui-kit**](skills/lasuite-ui-kit/) | Interfaces React pour [LaSuite](https://lasuite.numerique.gouv.fr/) avec `@gouvfr-lasuite/ui-kit` et `@gouvfr-lasuite/cunningham-react` |
| [**securite-developpement**](skills/securite-developpement/) | 14 domaines de sécurité + 3 modules conditionnels (C, Rust, CMS), générés par la DINUM en s'appuyant sur [13 guides de l'ANSSI](skills/securite-developpement/references/sources.md) |
| [**anssi-guides**](skills/anssi-guides/) | Trouver et consulter le bon guide dans le catalogue ANSSI (128 guides français + 1 publication anglaise sans équivalent au 29 septembre 2026), alimenté par l'API MesServicesCyber — aiguillage et citation, complémentaire de `securite-developpement` |
| [**usage-ia-agents-etat**](skills/usage-ia-agents-etat/) | Cadre d'usage de l'IA générative pour les agents publics, d'après le [Guide d'usage de l'IA](https://ia.numerique.gouv.fr/ressources/guide-dusage-de-lia/) de la DINUM — 5 principes + conseil proactif |
| [**datagouv-apis**](skills/datagouv-apis/) | 3 APIs de [data.gouv.fr](https://www.data.gouv.fr/) — synchronisées depuis [datagouv/datagouv-skill](https://github.com/datagouv/datagouv-skill) |
| [**albert-api**](skills/albert-api/) | [Albert API](https://albert.api.etalab.gouv.fr) — API d'inférence IA de l'État (chat, embeddings, RAG souverain, audio, OCR), compatible OpenAI |
| [**albert-chat**](skills/albert-chat/) | Guide FDE pour adapter, configurer, déployer et intégrer [`etalab-ia/albert-chat`](https://github.com/etalab-ia/albert-chat) sur un corpus métier |
| [**scaleway-poc-deploy**](skills/scaleway-poc-deploy/) | Guide FDE pour conteneuriser, provisionner (`scw` + `gh`), déployer en CI/CD, diagnostiquer et démonter un POC HTTP sans état sur Scaleway Serverless Containers |

## Skills expérimentales ⚠️

Non portées par la DINUM, dépendances tierces non auditées, pas de garantie de maintenance. [Lire l'avertissement complet](skills/.experimental/README.md) avant adoption.

| Skill | Description |
|-------|-------------|
| [**rag-parse**](skills/.experimental/rag-parse/) ⚠️ | Convertir PDF/DOCX/PPTX/XLSX/images en markdown ou JSON avec [LiteParse](https://github.com/run-llama/liteparse) |
| [**rag-index**](skills/.experimental/rag-index/) ⚠️ | Indexer un corpus de documents pour la recherche sémantique avec [qmd](https://github.com/tobi/qmd) |
| [**rag-search**](skills/.experimental/rag-search/) ⚠️ | Rechercher dans une base de connaissances indexée avec [qmd](https://github.com/tobi/qmd) |

Chaque skill a son propre README avec des exemples d'utilisation et des liens utiles.

> **DSFR : usage réservé à l'État.** Les [modalités d'utilisation du DSFR](https://github.com/GouvernementFR/dsfr/blob/main/doc/legal/cgu.md) le réservent aux sites en .gouv.fr et aux applications mobiles des services de l'État. `dsfr` et `react-dsfr` ne doivent pas servir à un site privé, associatif ou de collectivité, ni à imiter un service public (article 433-13 du code pénal).

## Templates d'instructions

Fichiers `INSTRUCTIONS.md` prêts à l'emploi pour configurer un assistant de code IA sur un projet de l'État. Copier le fichier correspondant à la racine de votre projet sous le nom `INSTRUCTIONS.md` ou `CLAUDE.md`.

| Template | Écosystème | Design System | Package manager |
|----------|-----------|---------------|-----------------|
| [`beta.gouv.md`](templates/instructions/beta.gouv.md) | [beta.gouv.fr](https://beta.gouv.fr/) | DSFR (`@codegouvfr/react-dsfr`) | pnpm |
| [`LaSuite.md`](templates/instructions/LaSuite.md) | [La Suite numérique](https://lasuite.numerique.gouv.fr/) | UI Kit + Cunningham | yarn |

Chaque template inclut : conventions de langue, design system, accessibilité RGAA, sécurité ANSSI, RGPD, stack recommandée, tests, conventions Git, pre-commit gitleaks (détection de secrets) et références vers les skills pertinentes de ce repo.

Le template `beta.gouv.md` inclut également : Definition of Done (boucle tests → vérification navigateur → correction), CI GitHub Actions, pre-commit Husky (`gitleaks` + `pnpm validate`), contrainte sur les dépendances, section Expected Behavior (Plan Mode, gestion des tâches, self-improvement loop), section Architecture et guides de personnalisation.

## Installation

### Vercel Skills CLI (recommandé)

```bash
# Installer toutes les skills (officielles + expérimentales)
npx skills add etalab-ia/skills

# Installer une skill spécifique
npx skills add etalab-ia/skills --skill react-dsfr
npx skills add etalab-ia/skills --skill rgaa
```

> Le sous-dossier `skills/.experimental/` est une convention reconnue par la CLI : les skills expérimentales sont installables au même titre que les skills officielles. Vérifier leur statut avant adoption (cf. [avertissement](skills/.experimental/README.md)).

### Claude Code

```bash
npx skills add etalab-ia/skills -a claude-code
```

### OpenCode

```bash
npx skills add etalab-ia/skills -a opencode
```

OpenCode peut aussi charger les skills via la config `skills.urls`, qui pointe vers un index consommable par OpenCode (`index.json`) servi par GitHub raw :

```json
{
  "skills": {
    "urls": ["https://raw.githubusercontent.com/etalab-ia/skills/main/skills/"]
  }
}
```

Pour les skills expérimentales, ajouter l'URL `https://raw.githubusercontent.com/etalab-ia/skills/main/skills/.experimental/`. Pour figer une version, remplacer `main` par un SHA de commit dans l'URL ; chaque skill fournit sa propre `version` dans `index.json`, ce qui déclenche son retéléchargement quand elle change. La skill `dsfr` compte 347 fichiers, téléchargés un par un.

### Mistral Vibe

Copier les fichiers `SKILL.md` et `references/` dans le dossier de votre projet comme fichiers de référence dans `INSTRUCTIONS.md`.

## Structure

```
skills/
├── dsfr/                   # synchronisée depuis numerique-gouv/dsfr-skill
│   ├── README.md
│   ├── SKILL.md
│   ├── demarrage.md
│   ├── audit.md
│   ├── composants/         # 51 composants : doc, accessibilité, exemples HTML
│   ├── fondamentaux/
│   ├── modeles/
│   ├── reference/          # classes, icônes, pictogrammes
│   └── scripts/
│       └── verifier.mjs
├── react-dsfr/
│   ├── README.md
│   ├── SKILL.md
│   └── references/
│       ├── setup.md
│       └── components.md
├── lasuite-ui-kit/
│   ├── README.md
│   ├── SKILL.md
│   └── references/
│       ├── components.md
│       ├── cunningham.md
│       └── setup.md
├── rgaa/
│   ├── README.md
│   ├── SKILL.md
│   ├── scripts/                  # contrôles des références, chacun avec son test test-*.sh
│   │   ├── check-classement.py   # complétude du classement des 106 critères
│   │   ├── check-dsfr-classes.py # classes fr-* des exemples contre le CSS DSFR publié
│   │   ├── check-form-names.py   # champs des exemples HTML et ERB sans name
│   │   └── officiel.py           # génère et contrôle les blocs « Texte officiel »
│   ├── sources/                  # JSON officiels DINUM (critères, glossaire), non distribués
│   └── references/
│       ├── criteres-formulaires.md
│       ├── criteres-images-cadres-couleurs.md
│       ├── criteres-multimedia-tableaux-liens-scripts.md
│       ├── criteres-navigation-consultation.md
│       ├── criteres-structure-presentation.md
│       ├── classement/           # mode d’évaluation de chaque critère
│       ├── corrections/          # corrections React / JSX et Rails / ERB, mêmes noms de fichiers
│       ├── glossaire.md          # glossaire officiel, généré
│       └── impacts.md            # impacts des défauts par mécanisme de blocage
├── securite-developpement/
│   ├── README.md
│   ├── SKILL.md
│   └── references/
│       ├── checklist.md          # les 14 domaines du socle
│       ├── valeurs-anssi.md      # valeurs chiffrées (crypto, TLS, mots de passe, journaux)
│       ├── sources.md            # les 13 guides ANSSI et leur traçabilité
│       ├── rapport.md
│       ├── findings-schema.json
│       └── modules/              # chargés seulement si le projet est concerné
│           ├── langage-c.md
│           ├── langage-rust.md
│           └── cms.md
├── anssi-guides/
│   ├── README.md
│   ├── SKILL.md
│   ├── scripts/
│   │   ├── generate-catalogue.sh # génération et validation depuis l'API MesServicesCyber
│   │   ├── included-english-guide-ids.json
│   │   ├── test-generate-catalogue.sh
│   │   └── tracked-guide-ids.json
│   └── references/
│       └── catalogue.md          # 128 guides français + 1 publication anglaise sans équivalent
├── datagouv-apis/
│   ├── README.md
│   └── SKILL.md
├── albert-api/
│   ├── README.md
│   ├── SKILL.md
│   ├── openapi.snapshot.json
│   └── bin/
│       └── check_drift.py
├── albert-chat/
│   ├── README.md
│   ├── SKILL.md
│   └── references/
│       ├── contrat-corpus.md
│       └── integration-et-deploiement.md
├── scaleway-poc-deploy/
│   ├── README.md
│   ├── SKILL.md
│   ├── assets/
│   │   └── ci-cd-scaleway.yml
│   └── references/
│       ├── conteneur-et-stacks.md
│       ├── pieges-et-depannage.md
│       └── provisionnement-et-teardown.md
└── .experimental/          # ⚠️ skills non portées par la DINUM, dépendances tierces non auditées
    ├── README.md
    ├── rag-parse/
    │   ├── README.md
    │   └── SKILL.md
    ├── rag-index/
    │   ├── README.md
    │   └── SKILL.md
    └── rag-search/
        ├── README.md
        └── SKILL.md

templates/
└── instructions/
    ├── beta.gouv.md
    └── LaSuite.md
```

## Licence

MIT, sauf la skill [`dsfr`](skills/dsfr/), sous [Licence Ouverte 2.0](skills/dsfr/LICENSE.md) comme son repo upstream.
