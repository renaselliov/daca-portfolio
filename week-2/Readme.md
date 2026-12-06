
--DUPLIKAATSETE RIDADE EEMALDAMINE:

--
CREATE TABLE sales_test AS SELECT * FROM sales;

-- Taga unikaalne rea-tunnus dedup'i jaoks (lisab `id` AINULT siis, kui see puudub).
-- NB: `CREATE TABLE ... AS SELECT` ei pärandata alati `id`-d — see rida teeb Sammu 3 töökindlaks.

ALTER TABLE sales_test ADD COLUMN IF NOT EXISTS id SERIAL;

-- Kontrolli ridade arvu

SELECT COUNT(*) AS ridade_arv FROM sales_test;

-- Leia duplikaadid — millised tellimused (arved) korduvad?

SELECT invoice_id, COUNT(*) AS koopiate_arv

FROM sales_test

GROUP BY invoice_id

HAVING COUNT(*) > 1

ORDER BY koopiate_arv DESC;

--duplikaatsete ridade arv:

SELECT COUNT(*) AS duplikaat_read

FROM sales_test

WHERE id NOT IN (

    SELECT MIN(id)
    
    FROM sales_test
    
    GROUP BY invoice_id
    
);

-- Duplikaatide mõju müüginumbritele

WITH moju_alus AS (

    SELECT
    
        total_price,
        
        sale_id,
        
        ROW_NUMBER() OVER (PARTITION BY sale_id ORDER BY id) AS rn
        
    FROM sales
    
)

--- Unikaalsed, duplikaadid ja duplikaatide mõju 

SELECT

    COUNT(*)                                   AS ridu_kokku,
    
    COUNT(*) FILTER (WHERE rn = 1)            AS unikaalseid,
    
    COUNT(*) FILTER (WHERE rn > 1)            AS duplikaate,
    
    SUM(total_price)                           AS summa_duplikaatidega,
    
    SUM(total_price) FILTER (WHERE rn = 1)    AS summa_ilma_duplikaatideta,
    
    SUM(total_price) FILTER (WHERE rn > 1)    AS duplikaatide_moju
    
FROM moju_alus;


--Leia NULL väärtused kriitilistes väljades:

SELECT

    COUNT(*) FILTER (WHERE customer_id IS NULL) AS null_customer_id,
    
    COUNT(*) FILTER (WHERE sale_date IS NULL) AS null_sale_date,
    
    COUNT(*) FILTER (WHERE total_price IS NULL) AS null_total_price,
    
    COUNT(*) FILTER (WHERE unit_price IS NULL) AS null_unit_price,
    
    COUNT(*) FILTER (WHERE product_id IS NULL) AS null_product_id,
    
    COUNT(*) FILTER (WHERE quantity IS NULL) AS null_quantity
    
FROM sales;

--Ainult customer_id-des oli NULL väärtuseid.

--Kontrolli kuupäevade formaati — kas on tuleviku kuupäevi?

SELECT COUNT(*) AS tuleviku_kuupaevad

FROM sales_test

WHERE sale_date > CURRENT_DATE

   OR sale_date < DATE '2020-01-01';   -- UrbanStyle.ltd asutati 2020
   

--Kontrolli kuupäevade formaati — kas on kuupäevi pärast andmete lõppu?

SELECT COUNT(*) AS tuleviku_kuupaevad

FROM sales_test

WHERE sale_date > DATE '2025-02-28' 

   OR sale_date < DATE '2020-01-01' ;   
   

--32 kuupäeva on pärast 28.02.2025.

SELECT *

FROM sales_test

WHERE sale_date > DATE '2025-02-28' ;



-- Edasijõudnud osa

-- Kustuta duplikaadid (jäta alles ainult esimene rida iga invoice_id kohta)

DELETE FROM sales_test

WHERE id NOT IN (

    SELECT MIN(id)
    
    FROM sales_test
    
    GROUP BY invoice_id
    
);

-- Kontroll: ridade arv peaks nüüd olema unikaalsete invoice_id arv (10 118)

SELECT COUNT(*) AS pärast FROM sales_test;


-- Dokumenteeri NULL customer_id (need on külalisostud — kehtiv äriloogika!)

-- NB: NULL tähendab siin "tundmatu klient / külalisost", MITTE andmeviga.

-- Vaata, kui palju neid on:

SELECT COUNT(*) AS külalisostud FROM sales_test WHERE customer_id IS NULL;

-- Analüüsis kasuta COALESCE, et anda neile ajutine silt:

SELECT COALESCE(customer_id, -1) AS customer_id_puhas FROM sales_test;

-- Kuupäevi EI parandata: vigased (pärast andmete lõppu) märgi ja jäta analüüsist välja

SELECT COUNT(*) AS vigased_kuupaevad

FROM sales_test WHERE sale_date > DATE '2025-02-28';

-- Analüüsis: WHERE sale_date <= DATE '2025-02-28'

-- Kontrolli tulemust

SELECT COUNT(*) AS ridu_parast FROM sales_test;


KOOND OLULISEMATEST TULEMUSTEST:

<img width="908" height="470" alt="image" src="https://github.com/user-attachments/assets/f7243d65-0952-4a5c-a3bd-ecc809dd1f6d" />




Link grupitööle:
https://docs.google.com/presentation/d/1nwOZvYoL2MlLyW2YYGzrYVch5tu4wHjVCqv2zt5QD44/edit?slide=id.h4f5d7cc5693f4756_0_91#slide=id.h4f5d7cc5693f4756_0_91
