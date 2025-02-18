WITH OverlappingReports AS (
    SELECT
        r1.timeStart AS Report1_Start,
        r1.timeEnd AS Report1_End,
        r1.byteCount AS Report1_ByteCount,
        r2.timeStart AS Report2_Start,
        r2.timeEnd AS Report2_End,
        r2.byteCount AS Report2_ByteCount
    FROM
        YourTable r1
    INNER JOIN
        YourTable r2
    ON
        r1.timeStart < r2.timeEnd  -- Warunek nakładania się przedziałów
        AND r1.timeEnd > r2.timeStart
        AND r1.timeStart <> r2.timeStart  -- Unikaj porównywania tego samego raportu
),
GroupedReports AS (
    SELECT
        Report1_Start,
        Report1_End,
        Report1_ByteCount,
        Report2_Start,
        Report2_End,
        Report2_ByteCount,
        ROW_NUMBER() OVER (PARTITION BY Report1_Start ORDER BY Report2_Start) AS rn
    FROM
        OverlappingReports
)
SELECT 
    Report1_Start,
    Report1_End,
    Report2_Start,
    Report2_End,
    SUM(Report1_ByteCount + Report2_ByteCount) OVER (PARTITION BY Report1_Start ORDER BY Report2_Start ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS TotalByteCount
FROM 
    GroupedReports
ORDER BY 
    Report1_Start, Report2_Start;
