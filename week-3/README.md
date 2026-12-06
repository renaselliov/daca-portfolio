--OSTE MITTESOORITANUD KLIENDID

--Kontroll, et ridu on õige arv.

SELECT COUNT(*) AS sales_ridu FROM sales;           -- ~10 118

SELECT COUNT(DISTINCT city) AS linnu FROM customers; 


-- LEFT JOIN: kõik kliendid, ka need kellel pole oste   

--Nimekiri ostudeta klientidest

SELECT

        c.first_name,
        
        c.last_name,
        
        c.email, 
        
        c.city,  
        
        c.registration_date, 
        
        s.sale_id    
        
FROM customers c   

LEFT JOIN sales s ON c.customer_id = s.customer_id  

  WHERE s.sale_id IS NULL;    
  
  -- Kadunud klientide arv:
  
SELECT COUNT(*) AS kadunud_kliente  

  FROM customers c    
  
LEFT JOIN sales s ON c.customer_id = s.customer_id  

WHERE s.sale_id IS NULL;      

--Ostudeta kliente linnade lõikes

SELECT        c.city,        

COUNT(*) AS kadunud_kliente  

FROM customers c    

LEFT JOIN sales s ON c.customer_id = s.customer_id   

WHERE s.sale_id IS NULL    

GROUP BY c.city    

ORDER BY kadunud_kliente DESC;    

--Ostudeta kliente lojaalsusprogrammi tasemete lõikes:

SELECT        c.loyalty_tier,        

COUNT(*) AS kadunud_kliente

FROM customers c    

LEFT JOIN sales s ON c.customer_id = s.customer_id  

WHERE s.sale_id IS NULL    

GROUP BY c.loyalty_tier   

ORDER BY kadunud_kliente DESC;    


--Linnade lõikes oste sooritanud klientide arv, oste mittesooritanud klientide arv ja nende osakaal

SELECT c.city,

       COUNT(DISTINCT c.customer_id) FILTER (WHERE s.sale_id IS NOT NULL) AS ostnud_kliente,
       
       COUNT(DISTINCT c.customer_id) FILTER (WHERE s.sale_id IS NULL)     AS kadunud_kliente,
       
       ROUND(100.0 * COUNT(DISTINCT c.customer_id) FILTER (WHERE s.sale_id IS NULL)
       
                   / COUNT(DISTINCT c.customer_id), 1)                    AS kadunud_pct
                   
FROM customers c

LEFT JOIN sales s ON c.customer_id = s.customer_id

GROUP BY c.city

ORDER BY kadunud_kliente DESC;


--Lojaalsusprogrammi tasemete lõikes oste sooritanud klientide arv, oste mittesooritanud klientide arv ja nende osakaal

SELECT c.loyalty_tier AS lojaalsusprogramm,

       COUNT(DISTINCT c.customer_id) FILTER (WHERE s.sale_id IS NOT NULL) AS ostnud_kliente,
       
       COUNT(DISTINCT c.customer_id) FILTER (WHERE s.sale_id IS NULL)     AS ostudeta_kliente,
       
       ROUND(100.0 * COUNT(DISTINCT c.customer_id) FILTER (WHERE s.sale_id IS NULL)
       
                   / COUNT(DISTINCT c.customer_id), 1)                    AS ostudeta_pct
                   
FROM customers c

LEFT JOIN sales s ON c.customer_id = s.customer_id

GROUP BY c.loyalty_tier

ORDER BY ostudeta_kliente DESC;


-- Millal kadunud kliendid registreerusid?    

SELECT    

      c.first_name || ' ' || c.last_name AS klient,    
      
      c.registration_date,    
      
      c.city,    
      
      c.loyalty_tier   
      
FROM customers c   

LEFT JOIN sales s ON c.customer_id = s.customer_id   

WHERE s.sale_id IS NULL    

ORDER BY c.registration_date DESC; 

--Kadunud ja aktiivsete klientide arvu võrdlus:

SELECT       

 CASE  
 
WHEN s.sale_id IS NULL 

 THEN 'Kadunud (pole ostnud)'       
 
 ELSE 'Aktiivne (on ostnud)'  
 
END AS staatus,    

COUNT(DISTINCT c.customer_id) AS kliente   

  FROM customers c    
  
LEFT JOIN sales s ON c.customer_id = s.customer_id   

GROUP BY       

CASE      

 WHEN s.sale_id IS NULL THEN 'Kadunud (pole ostnud)' 
 
   ELSE 'Aktiivne (on ostnud)'   
   
 END;    


--EDASIJÕUDNUD:

--Kuude lõikes

SELECT       

  DATE_TRUNC('month', c.registration_date) AS registreerimis_kuu,    
  
  COUNT(*) AS kadunud_kliente   
  
FROM customers c   

LEFT JOIN sales s ON c.customer_id = s.customer_id  

WHERE s.sale_id IS NULL   

GROUP BY DATE_TRUNC('month', c.registration_date)   

ORDER BY registreerimis_kuu;   

--Kuude lõikes kõigi klientide arv, oste mittesooritanud klientide arv ja osakaal kõigist klientidest

SELECT

  TO_CHAR(c.registration_date, 'YYYY-MM')                            AS registreerimis_kuu,
  
  COUNT(DISTINCT c.customer_id)                                      AS kliente_kokku,
  
  COUNT(DISTINCT c.customer_id) FILTER (WHERE s.sale_id IS NULL)     AS kadunud_kliente,
  
  ROUND(100.0 * COUNT(DISTINCT c.customer_id) FILTER (WHERE s.sale_id IS NULL)
  
              / COUNT(DISTINCT c.customer_id), 1)                    AS kadunud_pct
              
FROM customers c

LEFT JOIN sales s ON c.customer_id = s.customer_id

GROUP BY TO_CHAR(c.registration_date, 'YYYY-MM')

ORDER BY registreerimis_kuu;



--TULEMUS
--Joonised on tehtud Excelis.

<img width="948" height="527" alt="image" src="https://github.com/user-attachments/assets/689a63d1-dd28-4305-a578-d4ff37a4dcdf" />





