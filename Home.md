DECLARE @IdList AS IntList;
DECLARE @RowsAffected INT;

-- Wstawiamy wartości
INSERT INTO @IdList (Id) VALUES (1), (2), (3), (4), (5);

-- Wywołujemy procedurę z parametrem OUTPUT
EXEC UpdateStatusByIdsTVP 
    @Status = 2, 
    @Ids = @IdList,
    @RowsAffected = @RowsAffected OUTPUT;

-- Wyświetlamy wynik
SELECT @RowsAffected AS 'Liczba zaktualizowanych wierszy';