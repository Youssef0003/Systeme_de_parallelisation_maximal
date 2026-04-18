# 🔀 Système de Parallélisation Maximal (Smax)

Projet universitaire réalisé en binôme — implémentation d'un système de parallélisation maximale de tâches basé sur les **conditions de Bernstein**.

---

## 📌 Description

Ce projet implémente un système capable d'analyser un ensemble de tâches avec leurs dépendances, de vérifier leur **déterminisme** via les conditions de Bernstein, puis de générer automatiquement le **système Smax** — le graphe de précédences le plus parallèle possible tout en garantissant la correction du résultat.

---

## 🏗️ Structure du projet

```
.
├── maxpar.py        # Classes principales : Task et TaskSystem
└── main.py         # Exemple d'utilisation et tests
```

---

## ⚙️ Fonctionnalités

| Fonctionnalité | Description |
|---|---|
| `getDependancies(task_name)` | Retourne les dépendances d'une tâche |
| `runSeq()` | Exécute les tâches séquentiellement |
| `run()` | Exécute le système Smax (parallélisation maximale) |
| `is_determinated_system()` | Vérifie le déterminisme via Bernstein |
| `generate_system_max()` | Génère le graphe Smax |
| `draw(filename)` | Génère un graphe visuel PNG via Graphviz |
| `parCost()` | Compare les temps d'exécution séquentiel vs parallèle |
| `check_input()` | Valide les entrées du système |

---

## 📐 Conditions de Bernstein

Deux tâches T1 et T2 sont **indépendantes** (peuvent être parallélisées) si et seulement si :

1. `Write(T1) ∩ Read(T2) = ∅`
2. `Write(T1) ∩ Write(T2) = ∅`
3. `Write(T2) ∩ Read(T1) = ∅`

---

## 🚀 Installation

```bash
# Cloner le dépôt
git clone https://github.com/Youssef0003/Systeme-de-parallelisation-maximal.git
cd Systeme-de-parallelisation-maximal

# Installer les dépendances
pip install graphviz
```

> Assurez-vous également d'avoir [Graphviz](https://graphviz.org/download/) installé sur votre système.

---

## 🧪 Exemple d'utilisation

```python
from maxpar import Task, TaskSystem

memory = {"X": 0, "Y": 0, "Z": 0}

t1 = Task("T1", reads=["X"], writes=[],    run=lambda: memory.update({"X": 10}))
t2 = Task("T2", reads=[],    writes=["Y"], run=lambda: memory.update({"Y": 20}))
t3 = Task("T3", reads=["X"], writes=["Z"], run=lambda: memory.update({"Z": memory["X"] + memory["Y"]}))
t4 = Task("T4", reads=["X"], writes=[],    run=lambda: memory.update({"X": memory["X"] + 5}))

sys = TaskSystem(
    tasks=[t1, t2, t3, t4],
    precedences_map={"T3": ["T1", "T2"]}
)

# Vérifier le déterminisme
sys.is_determinated_system()

# Générer et afficher le graphe Smax
sys.draw("smax_graph")

# Exécuter avec parallélisation maximale
sys.run()
```

---

## 📊 Analyse des performances

```python
sys.parCost()
```

Affiche une comparaison entre :
- ⏱️ Temps d'exécution **séquentiel**
- ⚡ Temps d'exécution **parallèle (Smax)**
- 📉 Gain de temps obtenu

---

## 👥 Auteurs

Projet réalisé en binôme dans le cadre d'un cours de **systèmes parallèles et concurrents**.

---

## 📄 Licence

Ce projet est à usage éducatif.
