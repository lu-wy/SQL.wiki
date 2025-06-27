using System;
using System.Data;
using System.Data.OleDb;
using System.Collections.Generic;

public class AnalysisServicesOleDbExplorer
{
    private readonly string _serverConnectionString;

    public AnalysisServicesOleDbExplorer(string serverName)
    {
        // Podstawowe połączenie (uwierzytelnianie Windows)
        _serverConnectionString = $"Provider=MSOLAP;Data Source={serverName};";
        
        // Alternatywa z uwierzytelnianiem SQL:
        // _serverConnectionString = $"Provider=MSOLAP;Data Source={serverName};User ID=login;Password=haslo;";
    }

    // Pobiera listę dostępnych modeli (baz danych)
    public List<DatabaseInfo> GetDatabases()
    {
        var databases = new List<DatabaseInfo>();

        using (var conn = new OleDbConnection(_serverConnectionString))
        {
            conn.Open();
            
            // Pobranie schematu katalogów (baz danych)
            var restrictions = new object[] { null, null, null, "DATABASE" };
            var schemaTable = conn.GetOleDbSchemaTable(OleDbSchemaGuid.Catalogs, restrictions);
            
            foreach (DataRow row in schemaTable.Rows)
            {
                databases.Add(new DatabaseInfo
                {
                    Name = row["CATALOG_NAME"].ToString(),
                    Description = row["DESCRIPTION"]?.ToString(),
                    CreatedDate = row["DATE_CREATED"] as DateTime?,
                    LastUpdated = row["LAST_UPDATE"] as DateTime?
                });
            }
        }

        return databases;
    }

    // Pobiera listę miar dla konkretnego modelu
    public List<MeasureInfo> GetMeasures(string databaseName)
    {
        var measures = new List<MeasureInfo>();

        using (var conn = new OleDbConnection($"{_serverConnectionString}Initial Catalog={databaseName}"))
        {
            conn.Open();
            
            // Pobranie schematu miar
            var restrictions = new object[6] { null, null, null, null, null, "MEASURE" };
            var schemaTable = conn.GetOleDbSchemaTable(OleDbSchemaGuid.Procedures, restrictions);
            
            foreach (DataRow row in schemaTable.Rows)
            {
                // Przykładowa nazwa procedury: "[TableName].[MeasureName]"
                var fullName = row["PROCEDURE_NAME"].ToString();
                var parts = fullName.Split('.');
                
                if (parts.Length >= 2)
                {
                    measures.Add(new MeasureInfo
                    {
                        TableName = parts[0].Trim('[', ']'),
                        MeasureName = parts[1].Trim('[', ']'),
                        Expression = row["PROCEDURE_DEFINITION"]?.ToString()
                    });
                }
            }
        }

        return measures;
    }

    // Pobiera szczegółowe informacje o tabelach i kolumnach
    public List<TableInfo> GetTablesWithColumns(string databaseName)
    {
        var tables = new List<TableInfo>();

        using (var conn = new OleDbConnection($"{_serverConnectionString}Initial Catalog={databaseName}"))
        {
            conn.Open();
            
            // Pobranie tabel
            var tablesSchema = conn.GetOleDbSchemaTable(OleDbSchemaGuid.Tables, null);
            
            foreach (DataRow tableRow in tablesSchema.Rows)
            {
                var tableName = tableRow["TABLE_NAME"].ToString();
                var table = new TableInfo
                {
                    Name = tableName,
                    Columns = new List<ColumnInfo>()
                };
                
                // Pobranie kolumn dla tabeli
                var columnsRestrictions = new object[] { null, null, tableName, null };
                var columnsSchema = conn.GetOleDbSchemaTable(OleDbSchemaGuid.Columns, columnsRestrictions);
                
                foreach (DataRow columnRow in columnsSchema.Rows)
                {
                    table.Columns.Add(new ColumnInfo
                    {
                        Name = columnRow["COLUMN_NAME"].ToString(),
                        DataType = columnRow["DATA_TYPE"].ToString(),
                        IsKey = columnRow["COLUMN_FLAGS"]?.ToString()?.Contains("IS_KEY") == true
                    });
                }
                
                tables.Add(table);
            }
        }

        return tables;
    }
}

// Klasy DTO
public class DatabaseInfo
{
    public string Name { get; set; }
    public string Description { get; set; }
    public DateTime? CreatedDate { get; set; }
    public DateTime? LastUpdated { get; set; }
}

public class MeasureInfo
{
    public string TableName { get; set; }
    public string MeasureName { get; set; }
    public string Expression { get; set; }
}

public class TableInfo
{
    public string Name { get; set; }
    public List<ColumnInfo> Columns { get; set; }
}

public class ColumnInfo
{
    public string Name { get; set; }
    public string DataType { get; set; }
    public bool IsKey { get; set; }
}