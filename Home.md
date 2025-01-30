WITH LastTwoRows AS (
    SELECT 
        my_val, 
        run_date, 
        run_time,
        ROW_NUMBER() OVER (ORDER BY run_date DESC, run_time DESC) AS rn
    FROM 
        TwojaTabela
)
SELECT 
    run_date,
    CASE 
        WHEN COUNT(DISTINCT my_val) = 2 AND COUNT(DISTINCT run_date) = 1 THEN 'OK'
        ELSE 'Niedopuszczalne'
    END AS status
FROM 
    LastTwoRows
WHERE 
    rn <= 2
GROUP BY 
    run_date
HAVING 
    COUNT(*) = 2;