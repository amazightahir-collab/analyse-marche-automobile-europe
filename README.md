# Marché automobile européen 2019-2025 : la transition des motorisations

> **En une phrase :** à partir des données publiques Eurostat, j'analyse en Python puis je visualise dans un tableau de bord Excel l'évolution des ventes de voitures neuves par motorisation dans les 8 grands marchés de l'UE, et ce que ça implique pour un équipementier automobile.

**Pourquoi ce projet ?** C'est le type d'analyse de marché que je faisais en alternance chez **OPmobility** (équipementier automobile) : suivre le mix des motorisations par pays pour anticiper la demande. Ici, je le refais avec des **données publiques** (Eurostat) : aucune donnée OPmobility n'est utilisée.

**Outils :** Python (pandas, matplotlib) pour le nettoyage et l'analyse · Excel pour le tableau de bord interactif (SUMIFS, liste déroulante, graphiques) · un export prêt pour Tableau.

📓 [Voir le notebook complet](https://nbviewer.org/github/amazightahir-collab/analyse-marche-automobile-europe/blob/main/analyse_marche_auto.ipynb) · 📊 [Télécharger le tableau de bord Excel](Dashboard_marche_auto_europe.xlsx)

## 1. Les données
- **Source :** Eurostat, jeu `road_eqr_carpda`, qui donne le nombre de voitures particulières neuves immatriculées par motorisation. Extraction le 8 décembre 2026.
- **Périmètre :** Allemagne, France, Italie, Espagne, Pologne, Belgique, Pays-Bas et Suède, soit environ **83 % des immatriculations de l'UE**. **Période :** 2019-2025.
- **Contrôles de cohérence :** j'ai vérifié que la somme des motorisations est égale au total publié. Cela m'a conduit à :
  - écarter l'agrégat UE, dont le détail n'est complet qu'à partir de 2023 ;
  - démarrer en 2019, car l'Allemagne et les Pays-Bas ne publient pas le détail avant ;
  - signaler les ruptures de déclaration (voir les limites en fin de page).

## 2. Résultats

### Le diesel s'effondre, les hybrides prennent le relais
![Mix des motorisations 2019-2025](images/mix_motorisations.png)

| Sur les 8 marchés | 2019 | 2025 |
|---|---:|---:|
| Voitures neuves | 11,0 M | 9,1 M (**-18 %**) |
| Essence pure | 57,8 % | 26,2 % |
| Diesel pur | 32,5 % | **9,8 %** |
| Hybrides (rechargeables ou non) | 5,7 % | **43,8 %** |
| Électrique | 2,0 % | 16,9 % |
| **Avec un réservoir de carburant** | 98,0 % | **83,1 %** |

### L'électrique progresse, mais à des vitesses très différentes
![Mix 2025 par pays](images/mix_pays_2025.png)

- **Nord de l'Europe :** l'électrique atteint 40 % des ventes aux Pays-Bas, 36 % en Suède et 34 % en Belgique.
- **Sud et Est :** il reste entre 6 et 9 % en Italie, en Pologne et en Espagne, où les hybrides et l'essence dominent.
- **France et Allemagne :** environ 19 %. En Allemagne, la fin du bonus fin 2023 se lit dans la courbe (de 18 % à 13 % en 2024).

![Part de l'électrique par pays](images/part_electrique_pays.png)

## 3. Ce que ça implique pour un équipementier
1. **Le thermique pur recule vite, mais pas le réservoir :** plus de 8 voitures neuves sur 10 en ont encore un en 2025, car les hybrides en gardent un. Les systèmes à carburant restent un marché important à moyen terme, avec une demande qui se déplace vers des pièces adaptées aux hybrides.
2. **Le risque est géographique :** la baisse est concentrée en Europe du Nord. L'Europe du Sud et la Pologne restent des marchés thermiques et hybrides.
3. **Le diesel ne pèse plus que 10 % :** les gammes liées au diesel sont à revoir en priorité.
4. **L'hydrogène reste marginal en voiture particulière** (quelques centaines d'unités par an) : c'est un pari de long terme, plutôt côté véhicules utilitaires et poids lourds.
5. **Le volume n'est pas revenu à son niveau de 2019** (-18 %) : la croissance d'un fournisseur passe par des gains de part de marché, pas par le marché.

## 4. Le tableau de bord Excel
![Aperçu du tableau de bord Excel](images/apercu_dashboard_excel.png)

- **Pays au choix :** une liste déroulante permet de choisir « 8 pays (total) » ou un pays. Les indicateurs, les tableaux et le graphique de mix se recalculent avec des formules `SUMIFS` sur l'onglet *Données*.
- **Onglets :**
  - *Tableau de bord* : indicateurs clés, volumes et parts par motorisation ;
  - *Comparaison pays* : part de l'électrique par pays et mix 2025 ;
  - *Données* ;
  - *Méthode*.
- **Export pour Tableau :** `exports/tableau_immatriculations_motorisations.csv` (pays, année, motorisation, immatriculations, avec ou sans réservoir).

## 5. Limites
- **Hybrides rechargeables :** ils ne sont pas isolés en Belgique (avant 2022), en Italie (avant 2021) et aux Pays-Bas (2024-2025), où ils sont comptés avec les hybrides non rechargeables.
- **GPL en France :** il apparaît dans les déclarations françaises en 2025 (environ 60 000 véhicules). C'est une rupture de déclaration plutôt qu'un changement de marché.
- **Ce que les données ne disent pas :** ce sont des immatriculations, donc la demande, pas la production. Une analyse d'équipementier croiserait avec les volumes de production par constructeur et par usine.

## Structure du dépôt
```
├── data/eurostat_immatriculations.csv       # extraction Eurostat (format long)
├── analyse_marche_auto.ipynb                # nettoyage, contrôles, analyse, graphiques
├── Dashboard_marche_auto_europe.xlsx        # tableau de bord Excel interactif
├── exports/tableau_immatriculations_motorisations.csv   # données prêtes pour Tableau
├── images/
└── README.md
```

---
Amazigh TAHIR · [Portfolio](https://amazightahir-collab.github.io) · [LinkedIn](https://www.linkedin.com/in/amazigh-tahir)
