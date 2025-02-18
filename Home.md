WITH OverlappingGroups AS (
    SELECT
        timeStart,
        timeEnd,
        byteCount,
        -- Tworzymy grupy nakładających się raportów
        SUM(CASE WHEN timeStart < LAG(timeEnd) OVER (ORDER BY timeStart) THEN 0 ELSE 1 END) 
            OVER (ORDER BY timeStart) AS GroupID
    FROM
        YourTable
)
SELECT
    MIN(timeStart) AS GroupStart,  -- Początek grupy
    MAX(timeEnd) AS GroupEnd,      -- Koniec grupy
    SUM(byteCount) AS TotalByteCount  -- Suma byteCount dla grupy
FROM
    OverlappingGroups
GROUP BY
    GroupID
ORDER BY
    GroupStart;