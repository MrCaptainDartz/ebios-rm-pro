# 🛡️ EBIOS RM Pro v7.2

**Application web 100 % client-side d'analyse de risques EBIOS Risk Manager (ANSSI) — IT / OT-ICS / Air-Gap**

![Version](https://img.shields.io/badge/version-7.2-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Client-side](https://img.shields.io/badge/100%25%20client--side-brightgreen)
![Offline](https://img.shields.io/badge/offline--ready-orange)

## 📋 Présentation

EBIOS RM Pro permet de mener une analyse de risques **EBIOS Risk Manager** complète dans le navigateur, sans serveur et même hors connexion. Elle couvre les environnements **IT**, **OT / ICS**, **Air-Gap & Physique** ainsi que les actions métier personnalisées, et génère automatiquement les graphes d'attaque et les rapports **Word (`.docx`)** et **PDF**.

## 🚀 Utilisation

1. Téléchargez `EBIOS-RM-Pro.html` et le dossier `libs/` (à placer au même niveau).
2. Ouvrez `EBIOS-RM-Pro.html` dans votre navigateur.
3. Optionnel : importez `EBIOS_Exemple_PME_Industrielle_2026-01-01.json` depuis l'écran d'accueil pour tester un exemple complet IT/OT & Air-Gap.

> Sans le dossier `libs/`, l'application utilise automatiquement les CDN de repli (connexion internet requise).

> Compatible avec les navigateurs récents : Chrome, Edge, Firefox et Safari.

## 📚 Les Ateliers

| Vue | Contenu |
|-----|---------|
| **1. Cadrage** | Métadonnées projet, périmètre, missions, valeurs métier & biens supports, événements redoutés (`G1–G4`, critères **DICP**), socle de sécurité |
| **2. Sources de Risque** | Sources de risque et objectifs visés (base ANSSI ou personnalisés), couples stricts **1 SR ↔ 1 OV** (`M × R → pertinence` sur 4 niveaux + justification), matrice de liaison **ER ↔ Couples** |
| **3. Scénarios Stratégiques** | Parties prenantes (`Menace = D×P / M×C`), mesures écosystème, réévaluation résiduelle et radar **Initial / Résiduel** ; scénarios stratégiques (directs, via PP ou mixtes, gravité = max des ER liés) et graphe stratégique |
| **4a. Briques Opérationnelles** | Bibliothèque de sous-scénarios réutilisables en 3 couches (**Entrée**, **Exploitation**, **Exfiltration / Impact**), vraisemblance élémentaire `V1–V4`, actions issues de **MITRE ATT&CK ICS**, **Air-Gap & Physique**, **MITRE ATT&CK Enterprise** ou **libres**, bien support par action |
| **4b. Scénarios Opérationnels** | Assemblage de briques 4a liées à un SS, choix des vecteurs d'accès (`Direct` / `PP`) par Entrée, génération combinatoire des chemins, exclusions en 1 clic, vraisemblance calculée (`min` en série, `max` en parallèle) avec ajustement manuel et justification optionnelle |
| **5. Traitement** | Matrices **Avant / Après** côte à côte (matrice officielle **EBIOS RM ANSSI** `G×V` à 3 niveaux : Faible / Moyen / Élevé), plan PACS trié et filtrable par jalon (`J1–J4`) et statut avec origine (`Scénario`, `Socle`, `Écosystème`), risques résiduels multi-jalons avec rappel des mesures PACS associées, statut `Prévisionnel` / `Constaté` et décision de traitement (`Réduit`, `Accepté`, `Transféré`, `Évité`) |
| **Dashboard** | Synthèse projet, indicateurs de couverture & traçabilité, contrôle de cohérence (avec nettoyage des orphelins), 4 graphiques Chart.js et matrices avant/après |

## ✨ Points forts

- **Graphes d'attaque orthogonaux (Mermaid + ELK)** : vue synthétique par défaut et bascule vers la vue détaillée (actions internes & biens supports), factorisation exacte sans faux chemins.
- **Exports Word (`.docx`) & PDF (A4)** : rapports structurés avec en-têtes/pieds de page numérotés, titres hiérarchisés, radar écosystème, matrices avant/après côte à côte et graphes Mermaid haute définition (synthétiques par défaut, ou détaillés via `⚙️ Paramètres`).
- **Ressources embarquées** : base de connaissances ANSSI et référentiels d'actions IT / OT-ICS / Air-Gap consultables à tout moment.

## 💾 Données & Sécurité

- **100 % local** : sauvegarde automatique dans le `localStorage` du navigateur, aucune donnée envoyée à un serveur.
- **Import / Export JSON** : partage et archivage avec validation de schéma, limite de taille (5 Mo) et filtrage des injections XSS.
- **Usage interne** : outil d'aide à l'analyse conçu pour un usage local / poste de travail.

## 📁 Structure & Dépendances

```
ebios-rm-pro/
├── EBIOS-RM-Pro.html                                  # Application complète (single-file SPA)
├── libs/                                              # Dépendances locales hors-ligne
│   ├── tailwindcss.js                                 # CSS
│   ├── docx.umd.min.js                                # Export Word (.docx)
│   ├── FileSaver.min.js                               # Téléchargement fichiers
│   ├── chart.js                                       # Graphiques Dashboard
│   └── mermaid.min.js                                 # Graphes d'attaque (ELK)
├── EBIOS_Exemple_PME_Industrielle_2026-01-01.json     # Exemple IT/OT & Air-Gap
└── README.md
```

## 📄 Licence & Crédits

- **MIT License** — libre d'utilisation, modification et distribution.
- Méthodologie **EBIOS Risk Manager** ([ANSSI](https://www.ssi.gouv.fr/)) et référentiels **MITRE ATT&CK** Enterprise & ICS ([MITRE](https://attack.mitre.org/)).
- Fork largement refondu de [`Cyber-Autopsie/ebios-rm-pro`](https://github.com/Cyber-Autopsie/ebios-rm-pro) (v5).
