# NovaCode Studio — Poste de Développement Standardisé

**Équipe :** Bug Smashers (Eren ASLAN, Dymitro DUDAR, Maxime ROPARS)  
**Client :** Claire Vasseur (Office Manager — NovaCode Studio)  
**Tableau Kanban :** [GitHub Projects — Bug Smashers](https://github.com/users/loppocalypse/projects/3/views/1)

## 1. Contexte et objectif
NovaCode Studio souhaite réduire le temps d'intégration des nouveaux développeurs juniors (actuellement 2 à 3 jours) grâce à un environnement de développement Python et de test Linux (Rocky Linux 9) **gratuit (0 €), standardisé, isolé et reproductible** sous Windows et macOS (Apple Silicon).

Le projet comprend également une **notice pas-à-pas illustrée** destinée à une personne non-informaticienne ainsi qu'un **script Python de vérification automatisée**.

## 2. Stack technique retenue
* **Système d'exploitation cible (VM) :** Rocky Linux 9 (famille Red Hat)
* **Hyperviseurs :** Oracle VirtualBox (Windows / Mac Intel) et UTM (Mac Apple Silicon ARM64)
* **Langage & environnement :** Python 3 avec isolation par environnement virtuel (`venv`)
* **Éditeur de code :** Visual Studio Code (alternative gratuite : PyCharm Community Edition)
* **Gestion de versions :** Git & GitHub

## 3. Organisation du dépôt
```text
├── docs/
│   ├── S2_Note_de_cadrage_Complet.docx            # Cadrage, périmètre, rôles et jalons
│   ├── 2.1.pdf                                    # Fiche d'expression du besoin
│   ├── 2.2.docx                                   # Tableau de veille comparative
│   ├── S2_Planning_projet_BugSmashers_Complet.xlsx # WBS, Gantt, Jalons, RACI et Risques
│   └── Notice_Installation_NovaCode.docx          # Procédure illustrée pour Claire Vasseur
├── scripts/
│   ├── check_poste.py                             # Script de vérification automatique du poste
│   └── Verifier_Poste.bat                         # Lanceur rapide en un clic sous Windows
└── captures/
    ├── Les Dossiers Installées.png
    ├── Python Installée.png
    ├── Rocky Linux Installée.png
    └── Les Outils Installées.png
