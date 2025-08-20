-- Najpierw tworzymy typ tabelaryczny
CREATE TYPE IntList AS TABLE (Id INT);
GO

-- Następnie procedurę
CREATE PROCEDURE UpdateStatusByIdsTVP
    @Status INT,
    @Ids IntList READONLY
AS
BEGIN
    SET NOCOUNT ON;
    
    UPDATE TwojaTabela
    SET [Status] = @Status
    WHERE [id] IN (SELECT Id FROM @Ids);
    
    SELECT @@ROWCOUNT AS RowsAffected;
END
GO