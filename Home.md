using Microsoft.AnalysisServices;
using System;

class Program
{
    static void Main()
    {
        // Connection string do serwera Analysis Services
        string serverName = "YOUR_SERVER_NAME";
        string databaseName = "YOUR_DATABASE_NAME";
        string tableName = "YOUR_TABLE_NAME";
        string existingDimensionName = "EXISTING_DIMENSION_NAME";

        // Tworzenie połączenia z serwerem Analysis Services
        Server server = new Server();
        server.Connect("Provider=MSOLAP;Data Source=" + serverName);

        // Wybór bazy danych
        Database database = server.Databases.FindByName(databaseName);
        if (database == null)
        {
            Console.WriteLine("Baza danych '" + databaseName + "' nie istnieje.");
            return;
        }

        // Wybór tabeli
        Table table = database.Model.Tables.Find(tableName);
        if (table == null)
        {
            Console.WriteLine("Tabela '" + tableName + "' nie istnieje w bazie danych '" + databaseName + "'.");
            return;
        }

        // Wybór istniejącego wymiaru
        Dimension existingDimension = database.Model.Dimensions.Find(existingDimensionName);
        if (existingDimension == null)
        {
            Console.WriteLine("Wymiar '" + existingDimensionName + "' nie istnieje w bazie danych '" + databaseName + "'.");
            return;
        }

        // Tworzenie relacji wymiarów
        TableDimension tableDimension = new TableDimension(table);
        tableDimension.DimensionID = existingDimension.ID;

        // Dodawanie relacji do tabeli
        table.Dimensions.Add(tableDimension);

        // Zapisywanie zmian
        database.Update(Microsoft.AnalysisServices.UpdateOptions.ExpandFull);

        Console.WriteLine("Istniejący wymiar '" + existingDimensionName + "' został podpięty do tabeli '" + tableName + "'.");

        // Rozłączanie z serwerem
        server.Disconnect();
    }
}
