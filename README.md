# Analyse de la satisfaction client en e-commerce

Solution décisionnelle qui croise les **ventes** et les **enquêtes de satisfaction** d’une boutique en ligne de produits informatiques.

**Stack :** SQL Server (SSMS) · SSIS (Visual Studio) · MDX et Power BI *(à venir)*

## Architecture

```mermaid
flowchart LR
    OLTP[(Satisfaction_OLTP)] -->|SSIS| ODS[(Satisfaction_ODS)]
    CSV[/Enquêtes CSV/] -->|SSIS : contrôles| ODS
    ODS -->|données rejetées| REJ[(ODS_REJETS)]
    ODS -->|SSIS| DWH[(Satisfaction_DWH)]
    DWH -.-> BI[MDX / Power BI]
```

## Ce que nous avons fait

- Base OLTP : clients, produits, commandes, lignes de commande et enquêtes.
- Entrepôt en **constellation** (méthode de Kimball).
- ETL avec contrôle des références, des doublons, des dates et des notes (de 1 à 5).

| Table de faits | Grain | Dimensions |
|---|---|---|
| `FACT_VENTE` | un produit dans une commande | Client, Date, Produit |
| `FACT_SATISFACTION` | une enquête valide | Client, Date, Catégorie de commentaire |

## Exécution

Créer les trois bases et leurs tables, alimenter l’OLTP, adapter les connexions et le chemin du CSV, puis lancer dans cet ordre :

1. `Pkg_01_OLTP_ODS`
2. `Pkg_03_CSV_ODS`
3. `Pkg_02_ODS_DWH`
4. `Pkg_03_ODS_DWH_Satisfaction`

`DIM_CATEGORIE_COMMENTAIRE` doit être remplie avant l’étape 4.

**Données :** janvier à juin 2026.

## Équipe

AISSAT Ines · CHAAL Anais · CHERIFI Radhia · IDIR Yasmine

4ᵉ année ingénieur IA, module Business Intelligence, Université Mouloud Mammeri de Tizi-Ouzou (2026/2027).
