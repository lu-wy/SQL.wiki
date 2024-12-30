DECLARE @sql_create_table NVARCHAR(MAX);
DECLARE @sql_insert_data NVARCHAR(MAX);
DECLARE @columns NVARCHAR(MAX);

-- Krok 1: Pobierz unikalne wartości z kolumny key
SELECT @columns = STRING_AGG(QUOTENAME([key]), ', ') 
FROM (SELECT DISTINCT [key] FROM X) AS distinct_keys;

-- Krok 2: Tworzenie dynamicznej tabeli Z1
SET @sql_create_table = N'CREATE TABLE Z1 (' + @columns + ' NVARCHAR(MAX))';

-- Wykonaj zapytanie do tworzenia tabeli
EXEC sp_executesql @sql_create_table;

-- Krok 3: Przygotowanie dynamicznego zapytania do wstawiania danych
SET @sql_insert_data = N'INSERT INTO Z1 (' + @columns + ') 
SELECT ' + STRING_AGG('MAX(CASE WHEN [key] = ''' + [key] + ''' THEN [value] END)', ', ') 
            OVER () 
FROM X
GROUP BY [key]';

-- Wykonaj zapytanie do wstawienia danych
EXEC sp_executesql @sql_insert_data;
