using (var conn = new OleDbConnection(connString))
        {
            conn.Open();

            // 🗂️ Pobierz modele (bazy danych)
            using (var dbCmd = new OleDbCommand("SELECT * FROM $SYSTEM.DBSCHEMA_CATALOGS", conn))
            using (var dbReader = dbCmd.ExecuteReader())
            {
                while (dbReader.Read())
                {
                    string catalogName = dbReader["CATALOG_NAME"].ToString();
                    Console.WriteLine($"\n=== Model: {catalogName} ===");

                    // Przełącz do bazy
                    conn.ChangeDatabase(catalogName);

                    // 📄 Mapuj tabele
                    var tableMap = new Dictionary<int, string>();
                    using (var tableCmd = new OleDbCommand("SELECT * FROM $SYSTEM.TMSCHEMA_TABLES", conn))
                    using (var tableReader = tableCmd.ExecuteReader())
                    {
                        while (tableReader.Read())
                        {
                            int tableId = Convert.ToInt32(tableReader["ID"]);
                            string tableName = tableReader["Name"].ToString();
                            tableMap[tableId] = tableName;
                            Console.WriteLine($"Table: {tableName}");
                        }
                    }

                    // 🔤 Pobierz kolumny
                    var columnsByTable = new Dictionary<string, List<string>>();
                    using (var colCmd = new OleDbCommand("SELECT * FROM $SYSTEM.TMSCHEMA_COLUMNS", conn))
                    using (var colReader = colCmd.ExecuteReader())
                    {
                        while (colReader.Read())
                        {
                            int tableId = Convert.ToInt32(colReader["TableID"]);
                            string tableName = tableMap.ContainsKey(tableId) ? tableMap[tableId] : "Unknown";

                            string colName = colReader["ExplicitName"]?.ToString() ?? colReader["Name"]?.ToString() ?? "Unknown";

                            if (!columnsByTable.ContainsKey(tableName))
                                columnsByTable[tableName] = new List<string>();

                            columnsByTable[tableName].Add(colName);
                            Console.WriteLine($"  Column: {colName}");
                        }
                    }

                    // 📏 Pobierz miary
                    var measuresByTable = new Dictionary<string, List<(string Name, string Expression)>>();
                    using (var measureCmd = new OleDbCommand("SELECT * FROM $SYSTEM.TMSCHEMA_MEASURES", conn))
                    using (var measureReader = measureCmd.ExecuteReader())
                    {
                        while (measureReader.Read())
                        {
                            int tableId = Convert.ToInt32(measureReader["TableID"]);
                            string tableName = tableMap.ContainsKey(tableId) ? tableMap[tableId] : "Unknown";

                            string measureName = measureReader["Name"].ToString();
                            string expression = measureReader["Expression"].ToString();

                            if (!measuresByTable.ContainsKey(tableName))
                                measuresByTable[tableName] = new List<(string, string)>();

                            measuresByTable[tableName].Add((measureName, expression));
                            Console.WriteLine($"  Measure: {measureName}");
                        }
                    }

                    // 🚀 Generuj SUMMARIZECOLUMNS dla każdej tabeli
                    foreach (var table in tableMap.Values)
                    {
                        Console.WriteLine($"\n--- DAX QUERY for Table: {table} ---");

                        var columns = columnsByTable.ContainsKey(table) ? columnsByTable[table] : new List<string>();
                        var measures = measuresByTable.ContainsKey(table) ? measuresByTable[table] : new List<(string, string)>();

                        if (columns.Count == 0 && measures.Count == 0)
                        {
                            Console.WriteLine("// No columns or measures");
                            continue;
                        }

                        Console.WriteLine("EVALUATE");
                        Console.Write("SUMMARIZECOLUMNS(\n");

                        // 🏷️ Kolumny
                        for (int i = 0; i < columns.Count; i++)
                        {
                            Console.Write($"    '{table}'[{columns[i]}]");
                            if (i < columns.Count - 1 || measures.Count > 0) Console.Write(",\n");
                        }

                        // 📊 Miary
                        for (int i = 0; i < measures.Count; i++)
                        {
                            Console.Write($"    \"{measures[i].Name}\", [{measures[i].Name}]");
                            if (i < measures.Count - 1) Console.Write(",\n");
                        }

                        Console.Write("\n)\n");
                    }
                }
            }
        }