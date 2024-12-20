USE msdb;
GO

DECLARE @jobName NVARCHAR(128) = 'abc';  

SELECT 
    j.name AS JobName,
    ja.start_execution_date AS StartDate,
    ja.stop_execution_date AS StopDate
FROM 
    msdb.dbo.sysjobs j
INNER JOIN 
    msdb.dbo.sysjobactivity ja ON j.job_id = ja.job_id
WHERE 
    j.name = @jobName
    AND ja.start_execution_date IS NOT NULL  
    AND ja.stop_execution_date IS NULL;  
