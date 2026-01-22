WITH all_dates AS (
    -- Generujemy wszystkie dni od pierwszej do ostatniej daty w tabeli
    SELECT DISTINCT 
        abcId,
        DATEADD(DAY, n.number, DATEADD(DAY, DATEDIFF(DAY, 0, MIN(StartDate) OVER ()), 0)) AS date_day
    FROM X
    CROSS JOIN (
        SELECT ROW_NUMBER() OVER (ORDER BY (SELECT NULL)) - 1 AS number
        FROM master.dbo.spt_values -- Można użyć innej tabeli liczb
    ) n
    WHERE DATEADD(DAY, n.number, DATEADD(DAY, DATEDIFF(DAY, 0, MIN(StartDate) OVER ()), 0)) 
          <= DATEADD(DAY, DATEDIFF(DAY, 0, MAX(StartDate) OVER ()), 0)
),
daily_counts AS (
    -- Zliczamy wpisy dla każdego dnia i każdego abcId
    SELECT 
        x.abcId,
        CAST(x.StartDate AS DATE) AS date_day,
        COUNT(*) AS daily_count
    FROM X x
    GROUP BY x.abcId, CAST(x.StartDate AS DATE)
),
filled_daily AS (
    -- Łączymy wszystkie dni z faktycznymi wpisami (dni bez wpisów będą miały 0)
    SELECT 
        ad.abcId,
        ad.date_day,
        ISNULL(dc.daily_count, 0) AS daily_count
    FROM all_dates ad
    LEFT JOIN daily_counts dc 
        ON ad.abcId = dc.abcId 
        AND ad.date_day = dc.date_day
),
weekly_stats AS (
    -- Statystyki tygodniowe (tydzień zaczyna się od niedzieli w SQL Server)
    SELECT 
        abcId,
        DATEADD(WEEK, DATEDIFF(WEEK, 0, date_day), 0) AS week_start,
        SUM(daily_count) AS weekly_count
    FROM filled_daily
    GROUP BY abcId, DATEADD(WEEK, DATEDIFF(WEEK, 0, date_day), 0)
),
monthly_stats AS (
    -- Statystyki miesięczne
    SELECT 
        abcId,
        DATEADD(MONTH, DATEDIFF(MONTH, 0, date_day), 0) AS month_start,
        SUM(daily_count) AS monthly_count
    FROM filled_daily
    GROUP BY abcId, DATEADD(MONTH, DATEDIFF(MONTH, 0, date_day), 0)
),
date_ranges AS (
    -- Zakres dat dla każdego abcId
    SELECT 
        abcId,
        MIN(date_day) AS first_day,
        MAX(date_day) AS last_day
    FROM filled_daily
    WHERE daily_count > 0  -- Tylko dni z wpisami dla zakresu
    GROUP BY abcId
)
SELECT 
    fd.abcId,
    -- Średnie
    ROUND(AVG(CAST(fd.daily_count AS DECIMAL(10,2))), 2) AS avgDay,
    ROUND(AVG(CAST(ws.weekly_count AS DECIMAL(10,2))), 2) AS avgWeek,
    ROUND(AVG(CAST(ms.monthly_count AS DECIMAL(10,2))), 2) AS avgMonth,
    -- Maksima
    MAX(fd.daily_count) AS maxDay,
    MAX(ws.weekly_count) AS maxWeek,
    MAX(ms.monthly_count) AS maxMonth,
    -- Informacje pomocnicze
    COUNT(DISTINCT fd.date_day) AS total_days_in_range,
    COUNT(DISTINCT CASE WHEN fd.daily_count > 0 THEN fd.date_day END) AS days_with_entries,
    dr.first_day,
    dr.last_day
FROM filled_daily fd
INNER JOIN weekly_stats ws 
    ON fd.abcId = ws.abcId
INNER JOIN monthly_stats ms 
    ON fd.abcId = ms.abcId
INNER JOIN date_ranges dr 
    ON fd.abcId = dr.abcId
GROUP BY fd.abcId, dr.first_day, dr.last_day
ORDER BY fd.abcId;