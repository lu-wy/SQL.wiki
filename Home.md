CREATE PROCEDURE IsJobSuccessfulAtTime
    @CheckTime TIME -- Parametr przyjmujący czas w formacie 'hh:mm:ss'
AS
BEGIN
    -- Logika sprawdzająca status joba na podstawie @CheckTime
    -- Przykład:
    IF EXISTS (
        SELECT 1
        FROM msdb.dbo.sysjobhistory
        WHERE 
            -- Konwersja run_time (przechowywanego jako INT w formacie HHMMSS) na TIME
            CONVERT(TIME, STUFF(STUFF(RIGHT('000000' + CAST(run_time AS VARCHAR(6)), 6), 5, 0, ':'), 3, 0, ':')) = @CheckTime
            AND run_status = 1 -- Status 1 oznacza sukces
    )
    BEGIN
        PRINT 'Job zakończył się sukcesem o podanej godzinie.';
    END
    ELSE
    BEGIN
        PRINT 'Job nie zakończył się sukcesem o podanej godzinie lub nie został znaleziony.';
    END
END