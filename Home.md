USE DATABASE_NAME
DECLARE @SearchStr nvarchar(100) = 'SEARCH_TEXT'
DECLARE @StartTable int = 17 -- Numer tabeli, od której zaczynamy
DECLARE @NumTables int = 5    -- Liczba tabel do przetworzenia
DECLARE @Results TABLE (ColumnName nvarchar(370), ColumnValue nvarchar(3630))

SET NOCOUNT ON

DECLARE @TableName nvarchar(256), @ColumnName nvarchar(128), @SearchStr2 nvarchar(110), @CurrentTable int = 0
SET @SearchStr2 = QUOTENAME('%' + @SearchStr + '%','''')

DECLARE @TableList TABLE (RowNumber int, FullTableName nvarchar(256))

-- Pobierz listę tabel
INSERT INTO @TableList
SELECT ROW_NUMBER() OVER (ORDER BY QUOTENAME(TABLE_SCHEMA) + '.' + QUOTENAME(TABLE_NAME)) AS RowNumber,
       QUOTENAME(TABLE_SCHEMA) + '.' + QUOTENAME(TABLE_NAME) AS FullTableName
FROM INFORMATION_SCHEMA.TABLES
WHERE TABLE_TYPE = 'BASE TABLE'
  AND OBJECTPROPERTY(OBJECT_ID(QUOTENAME(TABLE_SCHEMA) + '.' + QUOTENAME(TABLE_NAME)), 'IsMSShipped') = 0

-- Ustaw zmienną @TableName na pierwszą tabelę do przetworzenia
SELECT @TableName = FullTableName
FROM @TableList
WHERE RowNumber = @StartTable

-- Przetwarzaj tabele od @StartTable do (@StartTable + @NumTables - 1)
WHILE @CurrentTable < @NumTables AND @TableName IS NOT NULL
BEGIN
    SET @ColumnName = ''
    WHILE (@ColumnName IS NOT NULL)
    BEGIN
        SET @ColumnName =
        (
            SELECT MIN(QUOTENAME(COLUMN_NAME))
            FROM INFORMATION_SCHEMA.COLUMNS
            WHERE TABLE_SCHEMA = PARSENAME(@TableName, 2)
              AND TABLE_NAME = PARSENAME(@TableName, 1)
              AND DATA_TYPE IN ('char', 'varchar', 'nchar', 'nvarchar', 'int', 'decimal')
              AND QUOTENAME(COLUMN_NAME) > @ColumnName
        )

        IF @ColumnName IS NOT NULL
        BEGIN
            INSERT INTO @Results
            EXEC
            (
                'SELECT ''' + @TableName + '.' + @ColumnName + ''', LEFT(' + @ColumnName + ', 3630) 
                 FROM ' + @TableName + ' (NOLOCK) ' +
                ' WHERE ' + @ColumnName + ' LIKE ' + @SearchStr2
            )
        END
    END

    SET @CurrentTable = @CurrentTable + 1

    -- Ustaw zmienną @TableName na następną tabelę do przetworzenia
    SELECT @TableName = FullTableName
    FROM @TableList
    WHERE RowNumber = @StartTable + @CurrentTable
END

SELECT ColumnName, ColumnValue FROM @Results
