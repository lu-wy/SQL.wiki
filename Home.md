USE msdb;
GO

DECLARE @jobName NVARCHAR(128) = 'abc';  -- Nazwa joba, który chcesz sprawdzić

-- Sprawdzenie, czy job jest aktualnie uruchomiony
SELECT 
    j.name AS JobName,
    ja.start_execution_date AS StartDate,
    ja.stop_execution_date AS StopDate,
    ja.running_status AS Status
FROM 
    msdb.dbo.sysjobs j
INNER JOIN 
    msdb.dbo.sysjobactivity ja ON j.job_id = ja.job_id
WHERE 
    j.name = @jobName
    AND ja.start_execution_date IS NOT NULL  -- Tylko joby, które mają rozpoczęte wykonanie
    AND ja.stop_execution_date IS NULL;      -- Tylko joby, które nie zostały jeszcze zakończone
