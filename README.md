# -gestion-stock-vetements-sql
-- =========================================================
-- CONFIGURATION
-- =========================================================

SET search_path TO cours_sql;

-- =========================================================
-- Q7 : LISTE DE TOUS LES PRODUITS AVEC LEUR CATEGORIE
-- =========================================================

SELECT 
    p.libelle,
    p.prix_vente,
    p.taille,
    p.couleur,
    c.libelle_categorie
FROM produit p
INNER JOIN categorie c
ON p.id_categorie = c.id_categorie
ORDER BY c.libelle_categorie, p.libelle;

-- =========================================================
-- Q8 : PRODUITS DONT LE STOCK EST SOUS LE SEUIL MINIMUM
-- =========================================================

SELECT 
    p.reference,
    p.libelle,
    s.quantite_disponible,
    s.seuil_minimum,
    s.emplacement_rayon
FROM produit p
INNER JOIN stock s
ON p.id_produit = s.id_produit
WHERE s.quantite_disponible < s.seuil_minimum;

-- =========================================================
-- Q9 : COMMANDES FOURNISSEUR AVEC NOM DU FOURNISSEUR
-- =========================================================

SELECT 
    f.nom AS nom_fournisseur,
    c.date_commande,
    c.statut,
    c.montant_total,
    c.date_livraison_prev
FROM commande_fournisseur c
INNER JOIN fournisseur f
ON c.id_fournisseur = f.id_fournisseur
ORDER BY c.date_commande DESC;

-- =========================================================
-- Q10 : NOMBRE DE PRODUITS PAR CATEGORIE
-- =========================================================

SELECT 
    c.libelle_categorie,
    COUNT(p.id_produit) AS nb_produits
FROM categorie c
INNER JOIN produit p
ON c.id_categorie = p.id_categorie
GROUP BY c.libelle_categorie
ORDER BY nb_produits DESC;

-- =========================================================
-- Q11 : VALEUR TOTALE DU STOCK PAR CATEGORIE
-- =========================================================

SELECT 
    c.libelle_categorie,
    SUM(p.prix_vente * s.quantite_disponible) AS valeur_stock
FROM categorie c
INNER JOIN produit p
ON c.id_categorie = p.id_categorie
INNER JOIN stock s
ON p.id_produit = s.id_produit
GROUP BY c.libelle_categorie
ORDER BY valeur_stock DESC;

-- =========================================================
-- Q12 : FOURNISSEURS AYANT RECU PLUS D'UNE COMMANDE
-- =========================================================

SELECT 
    f.nom,
    COUNT(c.id_commande) AS nb_commandes
FROM fournisseur f
INNER JOIN commande_fournisseur c
ON f.id_fournisseur = c.id_fournisseur
GROUP BY f.nom
HAVING COUNT(c.id_commande) > 1;

-- =========================================================
-- Q13 : MONTANT TOTAL COMMANDE PAR FOURNISSEUR
-- =========================================================

SELECT 
    f.nom,
    COALESCE(SUM(c.montant_total), 0) AS total_commandes
FROM fournisseur f
LEFT JOIN commande_fournisseur c
ON f.id_fournisseur = c.id_fournisseur
GROUP BY f.nom
ORDER BY total_commandes DESC;

-- =========================================================
-- Q14 : LIVRAISONS PARTIELLES
-- =========================================================

SELECT 
    f.nom AS nom_fournisseur,
    p.libelle,
    lc.quantite_commandee AS qte_commandee,
    lc.quantite_recue AS qte_recue,
    (lc.quantite_commandee - lc.quantite_recue) AS qte_restante
FROM ligne_commande lc
INNER JOIN produit p
ON lc.id_produit = p.id_produit
INNER JOIN commande_fournisseur c
ON lc.id_commande = c.id_commande
INNER JOIN fournisseur f
ON c.id_fournisseur = f.id_fournisseur
WHERE lc.quantite_recue < lc.quantite_commandee;

-- =========================================================
-- Q15 : PRODUIT LE PLUS CHER ET LE MOINS CHER PAR CATEGORIE
-- =========================================================

SELECT 
    c.libelle_categorie,
    MIN(p.prix_vente) AS prix_min,
    MAX(p.prix_vente) AS prix_max,
    (MAX(p.prix_vente) - MIN(p.prix_vente)) AS ecart_prix
FROM categorie c
INNER JOIN produit p
ON c.id_categorie = p.id_categorie
GROUP BY c.libelle_categorie
ORDER BY ecart_prix DESC;

-- =========================================================
-- Q16 : ALERTE DE RUPTURE AVEC DERNIER FOURNISSEUR
-- =========================================================

SELECT 
    p.reference,
    p.libelle,
    s.quantite_disponible,
    s.seuil_minimum,
    f.nom AS dernier_fournisseur
FROM produit p
INNER JOIN stock s
ON p.id_produit = s.id_produit
INNER JOIN ligne_commande lc
ON p.id_produit = lc.id_produit
INNER JOIN commande_fournisseur c
ON lc.id_commande = c.id_commande
INNER JOIN fournisseur f
ON c.id_fournisseur = f.id_fournisseur
WHERE s.quantite_disponible < s.seuil_minimum
AND c.id_commande = (
    SELECT MAX(lc2.id_commande)
    FROM ligne_commande lc2
    WHERE lc2.id_produit = p.id_produit
);

-- =========================================================
-- Q17 : TAUX DE LIVRAISON PAR COMMANDE
-- =========================================================

SELECT 
    f.nom AS nom_fournisseur,
    c.date_commande,
    c.statut,
    ROUND(
        (
            SUM(lc.quantite_recue)::DECIMAL
            / SUM(lc.quantite_commandee)
        ) * 100,
        1
    ) AS taux_livraison
FROM fournisseur f
INNER JOIN commande_fournisseur c
ON f.id_fournisseur = c.id_fournisseur
INNER JOIN ligne_commande lc
ON c.id_commande = lc.id_commande
GROUP BY 
    f.nom,
    c.date_commande,
    c.statut,
    c.id_commande
ORDER BY c.date_commande DESC;

-- =========================================================
-- Q18 : CREATION DE LA VUE TABLEAU DE BORD
-- =========================================================

CREATE OR REPLACE VIEW v_tableau_bord_stock AS
SELECT 
    p.reference,
    p.libelle,
    p.couleur,
    p.taille,
    c.libelle_categorie,
    s.quantite_disponible,
    s.seuil_minimum,
    CASE
        WHEN s.quantite_disponible < s.seuil_minimum
        THEN 'OUI'
        ELSE 'NON'
    END AS alerte
FROM produit p
INNER JOIN stock s
ON p.id_produit = s.id_produit
INNER JOIN categorie c
ON p.id_categorie = c.id_categorie;

-- TEST DE LA VUE

SELECT * 
FROM v_tableau_bord_stock
WHERE alerte = 'OUI';

-- =========================================================
-- Q19 : MISE A JOUR DU STOCK APRES RECEPTION
-- =========================================================

-- A. Mise à jour du statut

UPDATE commande_fournisseur
SET statut = 'LIVREE'
WHERE id_commande = 203;

-- B. Mise à jour des quantités reçues

UPDATE ligne_commande
SET quantite_recue = quantite_commandee
WHERE id_commande = 203;

-- C. Mise à jour du stock

UPDATE stock s
SET quantite_disponible =
    s.quantite_disponible + lc.quantite_commandee
FROM ligne_commande lc
WHERE s.id_produit = lc.id_produit
AND lc.id_commande = 203;

-- =========================================================
-- VERIFICATION FINALE
-- =========================================================

SELECT 
    p.reference,
    p.libelle,
    s.quantite_disponible,
    s.seuil_minimum
FROM produit p
INNER JOIN stock s
ON p.id_produit = s.id_produit
WHERE p.id_produit IN (6,7,8);
